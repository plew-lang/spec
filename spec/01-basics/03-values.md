# 値・変数・所有権

## 値意味論（value semantics）

Plew の値の受け渡し ── 代入・引数渡し・構造体への埋め込み ── は**論理的なコピー**です。`val b = a` の後、`b` と `a` は独立で、片方を変更しても他方に影響しません。共同所有するidentityは[標準参照型](#ref--mutableref--weakref共有参照)や通信端点などのハンドルで明示します。`Ref` は共有読み取り identity、`MutableRef` は共有可変 identity で、可変な方だけが中身を書き換えられます。通常のクロージャは外側の `mut val` を参照キャプチャしてクロージャ環境の可変状態を共有できますが、これはレキシカルな閉包状態であり、`MutableRef` のように独立した共有可変オブジェクトを構築する機構ではありません（→ [関数 § 環境のキャプチャ](04-functions.md#環境のキャプチャ)）。

> **CoW（copy-on-write）**：論理コピーですが、コンパイラ／ランタイムは実コピーを**遅延**します。共有中は同じ内部バッファを指し、いずれかを**変更した瞬間**にだけ複製します。だから読み取り共有は無料で、`Array`／`String`／`Dictionary` のような大きい値も安価に渡せます（「全代入が即コピー＝遅い」は誤解）。観測意味論は常に「独立」で、CoW は観測できない最適化です。

ランタイムは **ARC（自動参照カウント）** でメモリを管理します。通常実行中に所有者を失った値は決定的に破棄されるので [`deinit`](#deinit) による資源解放が使えます。通常allocationの方式はAOT/JITの[RC方針](../04-execution/14-concurrency.md#参照カウント方式の静的選択)に従い、AOTの共有境界がない場合は非atomic、共有可能性がある場合は解析により生成時からatomicを使います。JITの通常管理allocationは原則atomicです。例外として、不変トップレベル/`assoc val` のストレージと、それが不変値として固定的に所有する backing はプロセス寿命の immortal allocation なので寿命管理の retain/release 自体が不要です（`MutableRef` の中へ後から格納される値など、可変な内部状態の allocation は含みません）。トップレベル/`assoc val` の所有根は、プロセス終了やホスト runtime teardown 時に user `deinit` を保証しません（→ [モジュールとトップレベル](../04-execution/15-modules.md#トップレベル初期化と実行順序)）。これらの違いはコンパイラ内部の実装方式で、型名や構文には現れません（→ [非同期処理とメモリ管理](../04-execution/14-concurrency.md#参照カウント方式の静的選択)）。循環参照だけは参照カウントで回収できないため [`WeakRef[R]`](#ref--mutableref--weakref共有参照) で断ち切ります。

## 再帰する値型（finite・間接化は隠れたコスト）

値型は**自分自身を含む**ように定義できます。連結リストや木がそのまま書けます。

```plew
enum List {
    Cons(head: I64, tail: List)   // ペイロードに自分自身を含む
    Nil
}
struct Node {
    pub val v: I64
    pub val next: Optional[Node]  // Optional 経由で自分自身を含む
}
```

これらは**有限サイズ**として定義できます。素朴に展開すれば無限サイズになりますが、コンパイラが循環を閉じるフィールドを**裏でヒープ間接化**して有限化します（Rust の `Box`・Swift の `indirect` のような**明示キーワードは書かせません**）。間接化は**隠れたコスト**であって意味ではありません（拠り所：唱えた通りに発現・仕組みは問わない）。観測上はあくまで値で、**値意味論はこの間接化を越えても保たれます**──`val b = a` のコピーは独立で、片方の（再帰）フィールドを書き換えても他方は影響を受けません。

- **再帰には終端（base case）が要ります**。終端は enum が与えます（`Nil`・`Optional.None` のような空バリアント）。`struct A { val a: A }` のように enum を経由しない構造体だけの循環は、終端が無く**値を構築できません**（有限型ですが住人がいません）。
- `Array[T]` を経由する再帰（`struct Tree { val kids: Array[Tree] }`）は、`Array` がもともと要素をヒープ（CoW バッファ）に持つので**そのまま有限**です（追加の間接化は不要）。

自動的に挟む間接セルにも通常の所有・破棄規則を適用します。再帰形であることを、通常の終了時破棄を省く理由にはしません。


## 変数宣言（val / mut val）

```plew
val x: I32 = 0               // 不変束縛（既定・初期化必須）
mut val y: String = "init"   // 可変束縛（再代入・可変メソッド可）
```

- **既定は不変 `val`**。可変にするには `mut val` と一語多く書く（「手を抜くと不変」）。`mut` は**記憶域の可変性**を表す語で、後述の[借用](#アクセスモードborrow--inout--move)とは別軸です。
- **宣言時に必ず初期化**します（未初期化宣言は持ちません）。分岐で初期値を決めたいときは式ブロック：`val x: I32 = if flag { give 1 } else { give 2 }`。
- **`val` 束縛の中身は変更できません（合成規則・Swift と同じ）**。フィールドを書き換える（`c.n += 1`・場所越しの代入）・`inout fn` を呼ぶには、**束縛が `mut val` で、かつそのフィールド自身が `mut val`** の両方が要ります。値型は束縛単位で凍結されるので、`val c = <Counter n=0 />` の `c.n += 1` は**フィールドが `mut val` でも**エラーです（束縛 `c` が `val`）。逆に `mut val c` でもフィールドが `val n` なら `c.n` は変更できません（`c` 全体の再代入は可）。`MutableRef` はこの合成の例外で、`val` 束縛越しでも referent を変更できます（[Ref / MutableRef / WeakRef](#ref--mutableref--weakref共有参照) 参照）。読み取り専用の `Ref` は例外ではなく、referent を変更できません。

## アクセスモード（borrow / inout / move）

関数引数・メソッドの `self`・呼び出しは、値を**どう扱うか**を 3 つのモードで表します。**呼び出し側にもモードが現れる**ので、各変数の運命が呼び出し位置だけで読めます。

| モード | 意味 | 引数宣言 | self | 呼び出し側 |
| --- | --- | --- | --- | --- |
| **borrow** | 読み借用（変更しない） | `x: borrow T` | `fn` | `f(x: borrow a)` |
| **inout** | 可変借用（書き戻し・排他） | `x: inout T` | `inout fn` | `f(x: inout a)` |
| **move** | 消費（所有を移す） | `x: move T` | `move fn` | `f(x: move a)` |

- **`unique` でない型（コピー可能型）は既定で by-value**：`x: T`（モード語なし）＝コピー渡し・呼び出しも `f(x: a)`。コピー独立なので「読むだけ」相当です。
- **コピー可能型に `borrow` / `move` を書くのはコンパイルエラー**です。`borrow` は観測挙動が by-value と完全に同一（読むだけ・元は無傷・コピーは CoW で実質ゼロコスト、しかもコンパイラがコピー省略を自動で行う）で**何も意味を足さない冗長な指定**であり、`move` はコピーで済むのに「以後使えない」制約だけを課す（`f(x: move a)` 後に `a` が使えなくなる）footgun だからです。コピー可能型で意味を持つモードは **`inout` だけ**。これらが要るのは `unique` 型（コピー不可）のときです。
- **`inout` はコピー可能型でも `unique` 型でも書けます**：書き戻し（呼び出し側の値が後で変わる）という観測可能な意味を持ち、コピー可能性とは独立だからです。
- **対称性**：コピー可能型は「コピーできるので `borrow`/`move` は不要＝エラー」、`unique` 型は「コピーできないので by-value（モード無し）が不可＝モード必須」。`inout` だけが両方にまたがります。これで各変数の運命が呼び出し位置で一意に読めます。
- genericの所有モードは宣言能力に従います。通常の[T]は値渡しとinout、unique/allowuniqueは[borrow／moveと具体化時の適応](../02-type-system/06-generics.md#所有モードとコピー可能な具体化)も使えます。
- **`inout` は旧 `&mut` の CoW 版**（Swift の `inout` と同じ位置づけ）。「変更する」行為ではなく「変更可能に借りる関係」を表すので、`modify` のような行為語ではなくこの語を使います。
- 呼び出しの読み分け：`f(x: a)`＝x は無傷／`f(x: inout a)`＝x はこの後変わり得る／`f(x: move a)`＝x は以後使えない。
- **`inout` の排他は Swift の memory exclusivity と同じ意味論**です。`inout` 引数／`inout fn` の self は、呼び出しの間その place への長期 write access を持ちます。この access は、同じ呼び出しの by-value 引数・デフォルト引数・レシーバ/添字の部分式など **by-value の引数式をすべて評価した後**に始まり、呼び出しと必要な書き戻しが終わるまで続きます。したがって `f(x: inout a, y: a)` の `y` は呼び出し前に作られた snapshot であり、`x` の `inout` と衝突しません。

```plew
inout fn deposit(amount: I32) { self.balance = self.balance + amount }  // self を可変借用
fn balance() -> I32 { return self.balance }                            // self を読み借用
```

## unique（コピー不可型）

```plew
unique struct File {
    val fd: I32
}

impl File {
    deinit { sysClose(fd: self.fd) }
}
```

`unique` を先頭に付けた型は**コピー不可・move 専用**です。唯一所有が要る型 ── 資源（ファイル・ソケット）、ハンドルなど ── に使います。**struct と enum の両方に付けられます**（Swift の noncopyable enum と同型）：

```plew
unique enum Handle {
    Open(file: File)     // unique なペイロードを合法に保持できる
    Closed
}
```


> **用語**：本書は `unique` を基準に書き、**「`unique` でない」＝コピー可能**（他言語でいう *Copyable*）と表します。*Copyable* はキーワードではありません。スレッド境界を安全に越えられる性質は [`sendable`](#sendable--nonsendableスレッド間の移送可能性)、越えられない性質は `nonsendable` と表します。

- **束縛は move のみ**：`val f2 = move f`（以後 `f` は使えない）。`val f2 = f`（コピー）は**エラー**です。
- **アクセスはモード明示必須**：コピー可能と違い bare 不可。`borrow`/`inout`/`move` のいずれかを書く。
- **uniqueを所有する型は所有方針を明示します**。常時uniqueなら`unique struct` / `unique enum`、型引数により変わるなら`autounique struct` / `autounique enum`と宣言します。無指定のstruct/enumへ暗黙にunique性を伝染させません。
- **無名レコードは `unique` を直接にも推移的にも含めない**。外側を `unique` と宣言する場所が無いため、v1 ではそのような無名レコードの形成自体をコンパイルエラーにする。名前付きの `unique struct` を使えばよい。
- **genericの受け入れ範囲は型引数宣言で明示する**。`[unique T]` / `[allowunique T]`はunique型を直接受け入れ、通常の`[T]`は受け入れません（[generic能力](../02-type-system/06-generics.md#型引数の能力マーカーunique--allowunique--sendable)）。条件付きでuniqueを所有する名目型は`autounique`を明示します。無名レコードのunique要素禁止は維持します。

### deinit

明示deinitは、型の定義モジュールのinherent implで、その全適用範囲のSelfがuniqueなstructにだけ定義できます。autounique structのuniqueな範囲にも条件付きimplを使えます。コピー可能なSelfやstruct本体への定義、enum自身の明示deinitは拒否します。enumのactive payloadは通常どおり破棄します。同じ具体化に複数のdeinitが適用され得る定義は、単純な能力条件で排他性を証明できなければ拒否します。

```plew
impl File {
    deinit { sysClose(fd: self.fd) }   // 最後の所有者が消えるとき一度だけ
}
```

- 引数・戻り値なし、失敗不可。通常実行中に最後の所有者が所有者として到達不能になるとき（または最後の[共有セルの強所有者](#ref--mutableref--weakref共有参照)を失うとき）に**ちょうど一度**走る。
- **決定的契約は通常実行中の正常路のみ**：`deinit` が決定的に走るのはスコープ離脱・`return`・`try`/`Result` 伝播・再代入など、言語が所有者喪失 edge を実行する経路に限る。`panic` や [`Process.exit(code:)`](../04-execution/15-modules.md#実行エントリmain) は non-unwinding termination なので `deinit` を走らせない。プロセス終了やホスト runtime teardown は、トップレベル/`assoc val` 所有根を到達不能にする言語上の edge ではないため、その根とそこから最後まで到達可能な値にも user `deinit` を保証しない。「リークした循環」（`Ref` で意図せず作った循環）も契約外で、将来サイクルコレクタがメモリを回収する際も deinit を走らせず loud に報告する（→ [非同期 § メモリ管理](../04-execution/14-concurrency.md#メモリ管理arc)）。`deinit` の有無で循環の扱いを変えない（「`deinit` を足したらリークし始める」を防ぐ）。
- deinitはstruct本体やtrait準拠・外部拡張には書けず、型の定義モジュールのinherent impl内だけに定義します。そのimplの全適用範囲でSelfがuniqueと証明できることが必要です。autounique structのuniqueな具体化だけに適用するimplも使えます。enum自身の明示deinitは認めません。独自deinitの有無にかかわらず、通常のフィールド破棄は行います。
- **式が渡す所有権**：関数結果・構築結果と `move value` は、受け手へ所有権を渡す値です。前者は新しい結果、後者は既存placeからの移譲という出どころだけが異なります。束縛・消費引数・消費enum matchへ移譲済みの一時値を元の場所から再び破棄しません。以下の一時値の寿命規則は、その値を所有したままの場合に適用します。
- **一時値の保持は評価の境界で終わる**：関数・メソッド・factory・クロージャ呼び出しのために評価した一時引数・一時レシーバは、対象の呼び出しが正常に完了した時点（`inout` の書き戻しと借用の終了後、外側の式の評価を再開する前）で保持を終える。明示引数・既定引数、直接・generic・`any Trait`・`via`で同じ規則を使う。`outer(inner(make()))` では `inner` のための一時値は `outer` に入る前に保持を終える。戻り値や保存先へ所有権が移った値、別の所有者が保持する共有値は、その所有者の規則に従って生存する。引数としての保持終了は、実体の無条件な破棄を意味しない。名前付き変数自身の寿命は変更せず、借用だけを残して所有者を失うことは認めない。
- **呼び出しへ渡されない一時値**は、それを生んだ文（完全式）の終端で保持を終える。条件付きに評価された部分式（短絡 `&&`/`||` の右辺・`?.` の腕）の一時値は、その経路が実行されたときだけ生成され、部分式の評価終端（合流前）までに保持を終える。呼び出し完了など、内側の境界で既に保持を終えた値を再度破棄しない。
- **制御文の条件式はそれ自身が完全式**：`if`/`while` の条件式の一時値は**条件の評価が終わった時点（分岐の前）**に破棄される（Swift/C++ の full-expression と同時点）。`while` では条件は反復ごとに評価されるので、その一時値も**反復ごとに**生成・破棄される。条件の一時値が then/ループ本体を跨いで生きることはない ── 本体でも使いたければ名前を付ける。`match` **文**の scrutinee は条件ではなく**束縛の出どころ**なので、match 文全体の終端まで生きる。**値位置の `match`（式として大きい文に埋め込まれた match）** の scrutinee は、条件付き部分式（`?.` の腕）と同じ規則で **その match 式自身の評価終端（値の確定直後・囲む文の続きより前）** に破棄される ── 腕の値は独立コピーとして合流するので、scrutinee を文末まで延命する理由が無い。
- **名前付き `unique` 値の破棄時点＝accessibility cliff**：名前付き `unique` place は、所有している束縛から今後参照できなくなる CFG edge で破棄される。たとえばスコープ離脱、条件付き `move` の合流、同じスコープでの再宣言が該当する。内側の同名宣言による一時的な不可視化は寿命に影響しない。例：`if c { consume(file: move f) }; print("done")` では、`c == false` の経路で残った `f` も `print` より前の合流 edge で `deinit` され、合流後のコードは `f` を所有していない前提で一様に読む。
- **drop edge は借用衝突点**：accessibility cliff / scope exit / 同一スコープでの再宣言 など、外側の制御フローが place を破棄する edge は、その place への破棄アクセスである。そこを越えて生きる `borrow` / `inout` があればコンパイルエラーにする。借用は drop 点を後ろへ延ばさない。
- **同じ評価境界で保持を終える複数の一時値は生成の逆順で破棄**：後に作られた値が先に消える＝後の値が前の値に依存し得る向きと整合。
- **破棄の順序（決定的）**：まず**型自身の `deinit` 本体**が走り（このとき全フィールドはまだ有効で本体から使える）、続いて**各フィールドの `deinit` が宣言順（上から下）**に走る。フィールドが入れ子の unique 型なら再帰的に同じ規則。`deinit` 本体は全フィールドが有効な値を前提に読むため、v1 では [`unique struct` の field partial move](../03-expressions/11-control-flow.md#パターンマッチング) を reject する。「上から下」で一貫させる ── Plew はフィールド既定値が[他フィールドを参照できない](04-functions.md#デフォルト引数)ため**フィールド間の構築依存が存在せず**、C++ の「構築の逆順で破棄」にする動機が無いので、最も単純な宣言順を採る。外部的な解放順序の制約が要る稀なケースは構造（ネスト）で表現する。
- **同じ drop edge 上の named locals は宣言の逆順**（C++/Rust/Swift と同じスタック規律）：後の束縛は先行する束縛を参照して構築でき（`val b = f(a)`）、依存される側が後に消えるのが安全な向き。通常のスコープ離脱では、そのスコープ内でまだ所有されている locals がこの順に破棄される。フィールドの「宣言順」と非対称なのは意図的 ── フィールドには構築依存が存在しない（前項）が、locals にはあるため。
- **`return` では文の一時値が frame の locals より先に破棄される**：一時値は最も内側の寿命（生成の逆順規律の帰結＝最後に生まれたものが最初に消える）。順序は「return 値の計算・move → その文の一時値 → named locals（宣言の逆順）」。

## sendable / nonsendable（スレッド間の移送可能性）

`sendable`は、値を別workerへコピーまたはmoveし、そのworkerで使用・破棄してもPlew管理メモリの安全性を保てる性質です。`nonsendable`はその否定です。コピー可否とは独立であり、uniqueなsendable値も、コピー可能なnonsendable値もあります。

- 通常のstruct・enum・無名レコードは、保持するすべてのフィールド・全variantのpayloadから構造的に判定します。nonsendableが一つでもあれば外側もnonsendableです。現在のvariant、空の配列、現在の別名数によって変えません。generic型も実際に保持する構成要素から導き、phantom型引数だけでは伝播させません。
- workerに束縛される資源などは、フィールドが数値だけでも`nonsendable struct` / `nonsendable enum`と宣言できます。型修飾の順序は可視性、所有権（unique / autounique）、sendability、宣言種別です。逆向きの`sendable struct`宣言はありません。
- 通常のRefとMutableRefはTにかかわらずnonsendableです。FrozenRef[T]とMutexRef[T]はTのsendabilityに従います。WeakRef[R]は昇格先Rのsendabilityに従います。参照先を保持するこれらの標準型では、単なる物理フィールドの形ではなく各型の保持契約を使います。
- nonsendableをFrozenRefやMutexRefで包んでもsendableにはなりません。公開のsyncable能力や、利用状況からnonsendableを越境させる例外は設けません。
- [newtype](../02-type-system/10-newtype.md#unique-と-sendability-の継承)はunderlyingの性質を継承します。[存在型](../02-type-system/08-traits.md#存在型の-sendability)と[関数値](04-functions.md#sendable-クロージャ)は明示的に保存したsendable保証を使い、消去後の実体から保証を推測して復活させません。

保証にはメソッド、operator、暗黙コピー・フィールド破棄、deinit、外部資源の解放も含めます。deinitがglobalのmut valにアクセスするなど、別workerで安全に使用・破棄できない型は送信できません。thread-affineな外部資源はnonsendableで表します。FFI raw pointer / opaque handleは外部値としてsendableが既定ですが、外部の別名・寿命・同期は[FFI利用者の責任](../04-execution/15-modules.md#ffiの安全性と借用の責任)です。

**sendabilityとRC方式は別軸です。** atomic RCは共有allocationの寿命だけを保護し、共有payloadの無同期な読み書きを安全にはしません。型の送信可否と、[allocation方式の選択](../04-execution/14-concurrency.md#参照カウント方式の静的選択)は別に検査します。

## Ref / MutableRef / WeakRef（共有参照）

通常の値意味論とは別に共同所有するidentityが必要な場合、標準参照型を使います。Ref / MutableRef / FrozenRef / MutexRefは`[allowunique T]`を受け入れ、本体Tがuniqueでもハンドル自身はコピー可能です。MutexGuard[T]は常にuniqueかつnonsendableです。通常Ref系とWeakRef / Weakableは`@Std/Core`、MutexRef / MutexGuardは`@Std/Sync`から明示useします。

| 型 | 参照先への権限 | sendability |
|---|---|---|
| Ref[T] | 読み取り。同じセルのMutableRefの変更を観測し得る | 常にnonsendable |
| MutableRef[T] | 同じセルの読み取り・変更 | 常にnonsendable |
| FrozenRef[T] | 格納したT自体の直接変更禁止 | Tに従う |
| MutexRef[T] | 共同所有。参照先へは取得したGuardを通してアクセス | Tに従う |
| MutexGuard[T] | 取得中のセルへの読み取り・変更と解除責任 | 常にnonsendable |

### 構築と参照変換

新しいセルは`factory(value: …)`で構築します。コピー可能なTでは`factory(value: T)`、uniqueなTでは`factory(value: move T)`という排他的な契約を提供します。通常値は論理コピー、unique値は所有権移送で格納し、未初期化セルやゼロ引数factoryは公開しません。コピー可能な値に明示moveを付ける必要はありません。

```plew
val state = <MutableRef value=<Counter count=0I64 /> />
val reader = state.asRef()
val frozen = <FrozenRef value=move file />
```

MutableRef.asRefとFrozenRef.asRefは、同じセルへの新しいRef[T]を返す非消費メソッドです。本体のコピー・新セル構築は行いません。RefからMutableRef/FrozenRef、MutableRefからFrozenRefへの同一セル変換は提供しません。コピー可能な中身を別セルへ保存したい場合は、`<FrozenRef value=state.* />`と明示します。これは元セルの凍結ではありません。

FrozenRefは深い凍結を要求しません。TがMutableRef等を含んでも格納できますが、そのFrozenRefもnonsendableになります。uniqueな本体はmoveで直接格納でき、共同所有するためだけのコピーは不要です。ハンドルの通常のコピーは同じセルを共有し、factoryの呼び直しとは区別します。

### 参照外しとアクセスの範囲

**後置`.*`が参照先のplaceを作ります。** `ref.*.field` / `ref.*.method()`と書き、`.`による暗黙の参照外し、参照先アクセスの`->`、特殊なpointeeプロパティや共通get/set traitは提供しません。戻り型の`->`とは別の構文です。

```plew
inspect(file: borrow ref.*)
update(file: inout guard.*)
guard.* += 1I64
holder.*.guard.*.count += 1I64
```

参照式は一度だけ評価します。`.*`は所有値を返すgetterではなく、読み取り・借用・inout・書き戻しを同じplace規則へ接続します。読み取り文脈でコピー可能な値を取得すれば通常の論理コピーです。uniqueな本体のmove-out、参照越しのmove self呼び出し、セルを未初期化にする取り出しは認めません。

Ref/FrozenRefは読み取りのみ、MutableRef/MutexGuardは間接placeの変更も許します。`val`なハンドルからも許可された変更はでき、ハンドル束縛自体の再代入権限とは区別します。これを通常の不変値フィールドの変更許可へ一般化しません。MutexRefそのものとWeakRefは`.*`できません。

placeの形成から最終利用・書き戻しまで、途中の所有根と権限を維持します。Guardに依存するアクセス中は元のGuardのmove/dropを既存のborrow／排他規則で禁止し、セルretainだけで代用しません。共有本体への別名アクセスと再入も通常のアクセス検査に従います。独立した所有コピーが完成すれば元placeへの依存はそこで終わります。

組み込み参照型は標準宣言identityで識別し、同じ名前のユーザー型へ権限を与えません。ユーザー定義の射影、借用placeを返すメソッド、owner依存の参照の保存・返却・捕捉、一般の公開ライフタイムは提供しません。カスタム型は組み込み参照を保持して通常のメソッドへ委譲できますが、独自の`.*`は定義できません。

### MutexRefとGuard

MutexRefのfactoryは有効なTと未取得のロックを同じ安定した共有本体へ格納します。`lock() -> MutexGuard[T]`は現在のworkerのスレッドを取得まで待機させ、`tryLock() -> Optional[MutexGuard[T]]`は取得できなければNoneを返します。poisoningによるResultは導入せず、panicは通常のnon-unwinding終了です。Guardに公開factoryはありません。

Guardは同じセルを強参照するので、元のMutexRefが失われても本体は生存します。Guardの通常破棄で先にunlockし、その後にセルの強参照を解放します。専用unlockや解除済みGuard状態、withLock/withValue APIは提供しません。明示的な解除には下記の汎用dropを使います。

Guardの所有をawait越しに保持することは許しますが、中身へのactiveなborrow/inoutをawait越しに保持する制限は解除しません。Guardは別workerへ送れません。保持中の同じロックは、同じスレッドからでも再取得できません。デッドロック回避は利用者の責任で、完全検知は保証しません。低工数で通常の実行性能へ影響しない範囲のbest-effort診断は補助機能であり、ロック契約の代わりではありません。待ち時間が長いだけでデッドロックと判定して終了させず、常時監視や重い待機グラフ管理を必須にしません。

### WeakRefとWeakable

WeakRef[R]自体は、本体がuniqueでもコピー可能な弱参照ハンドルです。Rは**昇格先の強参照ハンドル型**です。Rは通常のコピー可能な型引数で、参照型限定の追加制約を設けません。WeakRef[I64]等も型としては合法ですが、任意の値を作る公開factoryはありません。私有の構築経路が正しいセルとRの復元情報を保証します。

| 作成元 | weak() | upgrade() |
|---|---|---|
| Ref[T] | WeakRef[Ref[T]] | Optional[Ref[T]] |
| MutableRef[T] | WeakRef[MutableRef[T]] | Optional[MutableRef[T]] |
| FrozenRef[T] | WeakRef[FrozenRef[T]] | Optional[FrozenRef[T]] |
| MutexRef[T] | WeakRef[MutexRef[T]] | Optional[MutexRef[T]] |

weak / upgradeは非消費です。WeakRefは対象を生存させず、対象が生存中にだけ同じRの新しい強参照へ昇格します。最後の強所有を失い破棄が始まった対象を復活させず、残るweakの検査用制御情報は維持します。WeakRefから直接参照外しはできません。読み取りweakから可変権限を得る変換、Guardのweak化、参照種別ごとの別Weak型は提供しません。

```plew
pub trait Weakable {
    fn weak() -> WeakRef[Self]
}
```

通常のコピー可能Self用traitとして、四つの強参照型へ提供します。Weakable準拠自体は私有factoryや生のRC操作への権限ではありません。正しいWeakRef[Self]を返せる通常の実装が必要です。genericな`upgrade`は任意のコピー可能Rで検査でき、後段でRが組み込み参照型でないことを理由に拒否しません。

共同所有の本体は、最後の所有者を失ったworkerで一度だけ通常破棄します。作成workerへ送り返したり、そのworkerを破棄のために延命したりしません。sendableの保証にはこの破棄経路も含みます。プロセス終了や共有循環の扱いは[deinit](#deinit)と[ARC](../04-execution/14-concurrency.md#メモリ管理arc)の保証範囲に従います。再帰的な値型の有限な木には、共有identityを表すRefを要求しません。

### 汎用dropとreplace

`@Std/Core`は次の通常関数を公開します。

```plew
fn drop[unique T](value~: move T)
fn replace[allowunique T](target: inout T, value: move T) -> T
```

dropは所有引数の通常破棄で呼び出し完了までに解放します。`drop(move guard)`ならロックを解除します。コピー可能型へのdropは意味のないmoveを許す逃げ道にせず、拒否します。

replaceは新値をtargetへ格納し、旧値の所有権を返します。コピー可能なTの新値は通常の値引数へ適応します。評価は既存の引数順で一度だけ行い、新値が完成する前に旧値を取り出しません。交換中の未初期化状態を観測させず、交換途中にユーザーdeinitを呼びません。返された旧値の破棄はその新しい所有者に従います。通常の可変localとMutableRef/Guardの間接placeで同じinoutを使い、Ref/FrozenRefには適用できません。replace自体にロック取得・atomic更新は追加せず、元placeの所有根保護と排他契約を維持します。

## 再宣言（shadowing）

同名の `val`/`mut val` を**再宣言できます**（Rust と同じ・無制限）。再宣言は代入ではなく**新しい束縛**で、型も可変性も変えてよく、それ以降 `name` は**レキシカルに直近の宣言**を指します。外側スコープの名前を内側で覆う（shadowing）こともできます。

```plew
use @Std/Core only { panic }

val config = load()                 // Optional[Config]
guard Optional.Some(value: val config) = config { panic("missing") }
// 以降 config は Config（元の Optional は退役）

val raw = read()                    // Bytes
val raw = parse(data: raw)          // ParsedData（同名で変換・型が変わる）
```

- **代入 `x = e` とは別物**：代入は既存の `mut val` 束縛を同じ型で書き換える。再宣言 `val x = e` は新しい束縛を作る（`mut` 不要・型変更可）。
- **RHS は旧束縛が見える環境で評価**します。`val raw = parse(data: raw)` の RHS の `raw` は旧束縛を指します。RHS 評価とその一時値の破棄が終わってから、新束縛を commit します。
- **同じスコープの再宣言**では、新しい束縛の確定時に、旧束縛がまだ所有している `unique` 値を破棄します。旧値を初期化式で move 済みなら、旧束縛からの破棄はありません。旧値の借用がこの破棄点を越えて使われる場合はコンパイルエラーです。
- **内側のスコープの同名宣言**は外側の束縛を一時的に隠します。外側の値の所有状態と借用の寿命は、同名宣言自体では変わりません。内側を抜けると外側の束縛が再び見えます。その束縛から実際に move した場合には、通常の所有権規則が適用されます。
- **覆われたコピー可能束縛の寿命は変わらない**：コピー可能な旧束縛は通常のローカル束縛と同じくスコープ離脱まで生存し、破棄はスコープ離脱時に束縛の逆順（新しい束縛が先）。名前で参照できなくなるだけで、寿命は普通のローカル束縛と同じです。
- パターン束縛も、導入先のスコープで同じ規則を適用します。`if`／`while` の条件節や `match` アームは内側の束縛を作り、成功した `guard` の束縛は後続の現在スコープに入ります。[条件チェーンと guard](../03-expressions/11-control-flow.md)を参照してください。
- 再宣言で覆って一度も読まれない前の束縛は、未使用束縛として診断（lint）で拾える（Rust 同様）。

## 代入と構造化代入

代入 `x = e` は既存の `mut val` 束縛を書き換えます。分解では各要素を **`val name`（新しい束縛）** か **bare `name`（既存へ代入・要 `mut val`）** で書き分け、混在もできます（`val`＝新規・bare＝既存は[再宣言](#再宣言shadowing)と同じ区別）。

```plew
// 基本代入（既存の mut val 束縛）
variable = expression
variable += expression          // -=, *=, /= も同様

// ラベル付きタプルの分解（フィールド名で対応）
(val x, val y) = point          // x, y を新規宣言
(x, val y) = point              // x は既存へ代入（要 mut val）・y は新規

// 構造体の分解（先頭に型名 → ブロックと曖昧にならない）
SomeStruct { val field1, val field2 } = someStruct       // punning（同名束縛）
SomeStruct { field1: val a, field2: val b } = someStruct // 別名

// 入れ子（不要フィールドは _ で破棄。全フィールドの明示が要る）
(name: val n, info: Person { name: _, val age }) = record
```

- 分解は**フィールド名で対応**します（位置ではない）。`(val x, val y)` は record の `x`/`y` を束縛し、書く順序は問いません。
- 文頭の `(` はラベル付きタプルの分解、型名始まりは構造体の分解、`{` 始まりは[ブロック](../03-expressions/11-control-flow.md)で、互いに曖昧になりません。
- **全フィールドを明示**します（束縛するか `_` で破棄）。未記載フィールドの暗黙無視も、残りを捨てる `..` もありません＝フィールド追加時に既存の分解がエラーになり取りこぼしを防ぎます。`_` は値を捨てる破棄パターンで `val` 不要、パターン位置ならどこでも書けます（詳細は → [パターンマッチング](../03-expressions/11-control-flow.md)）。

## 場所（place）越しの変更

代入の左辺・`inout` のレシーバ／引数になれるのは、書き込み権限を持つ**場所（place）**です。通常の値では`mut val`束縛を根に、フィールドアクセスと添字を連ねたパスです（`x`・`x.field`・`arr[i]`・`a.b[i].c`等）。`val`束縛・関数の戻り値・一時値である通常の値は変更先にできません。組み込み参照の`.*`は別の、参照先への間接placeです。MutableRef / MutexGuardはハンドルの束縛が`val`でも参照先への書き込み権限を持ち、Ref / FrozenRefは読み取りだけです。間接placeの形成時から、参照先と途中の所有根の寿命・権限を[標準参照の規則](#ref--mutableref--weakref共有参照)で保護します。

### get-modify-set 脱糖

場所の中身を変更して書き戻す操作 ── 複合代入 `place OP= e`、`inout` メソッド呼び出し `place.inoutMethod(...)`、`inout` 引数 `f(x: inout place)`、および `arr[i].field = e` のように添字で得た要素の内部を変更する代入 ── は **read-modify-write** に脱糖します。場所の部分式（添字のキー・レシーバ）は**1 回だけ評価**し、添字の段は [`Index`](../03-expressions/12-operators.md#添字アクセス)（読み）と [`IndexSet`](../03-expressions/12-operators.md#添字代入indexset)（書き）、フィールドの段は load/store で、**内側から外へ書き戻し**ます。

```plew
mut val arr: Array[Counter] = [...]
arr[i].increment()                    // inout fn increment()
// ≈
val k = i
mut val tmp = arr.index(key: k)       // 読み（Index）
tmp.increment()                       // ローカルへの inout
arr.indexSet(key: k, value: tmp)     // 書き戻し（IndexSet）
```

`arr[i].field = x`・`arr[i].field += x`・ネスト `a.b[i].c = x` も同様に、添字段は `Index`/`IndexSet`、フィールド段は load/store で内側から組みます。これは [複合代入](../03-expressions/12-operators.md#複合代入演算子) の「場所は 1 回評価・`Index`→演算→`IndexSet`」を、一般の場所パスと `inout` レシーバ／引数へ広げたものです。

一方、添字で指した要素**全体**への単純代入 `collection[key] = value` は read-modify-write ではありません。この形では旧要素の値をユーザー可視に読む必要がないため、[`Index`](../03-expressions/12-operators.md#添字アクセス) は呼ばず、[`IndexSet`](../03-expressions/12-operators.md#添字代入indexset) だけを呼びます。`IndexSet` 実装が置換される旧 slot を release / drop することはありますが、それはコレクション内部の破棄処理であり、添字読み取り `collection[key]` とは別です。

- **`IndexSet` を持たない添字（読み取り専用コレクション）越しには変更できません**（`Index` だけの型は読みのみ）。
- **値意味論ゆえメモリ安全**：触るのは切り離したコピーで、書き戻しは*その時点の*コンテナに対して行うので、変更中に内部で再確保が起きても dangling しません（C++ のイテレータ無効化が原理的に起きない）。

### in-place は観測不能な最適化

get-modify-set が**意味モデル**です。コンパイラは、評価順序、境界検査、選択された `Index`・`IndexSet` の副作用、失敗時の状態などの観測挙動を保てると静的に証明できる場合に、コピーを介さず実メモリを直接変更してよいです。

直接変更には、対象バッファの一意所有、対象となる場所の非重複、変更中に再入などで一意性や格納場所が無効にならないことが必要です。バッファの一意所有は、実行時に検査しても構いません。その場合、検査が成功した経路でのみ直接変更でき、検査から変更完了まで条件が維持されることを静的に証明する必要があります。検査が不成立、または静的な証明が得られない場合は get-modify-set を使います。下記の `inout` 排他を満たすための実行時検査は、この最適化の一意性検査とは別に適用されます。

### 重なる inout は禁止（排他）

`inout` は[排他](#アクセスモードborrow--inout--move)です。1 つの呼び出しの複数の `inout` 位置（レシーバ／引数）が**重なる場所**を指すことは**プログラムエラー**で、**必ず検出されます**——重なったまま実行されることはなく、未定義動作は存在しません（値世界の重なりはコンパイルエラー、共有世界は下記の静的拒否と実行時検査）。意味論は Swift の Law of Exclusivity を踏襲しますが、実装粒度は Plew の値意味論・`MutableRef`・CoW に合わせて定めます。place の世界で二分します：

**値世界（共有参照の deref を経由しない place）＝静的検査（コンパイルエラー）。**

- **同じ変数を root とする 2 つの `inout` place は、別フィールドへの分岐で互いに素と分かる場合を除きコンパイルエラー**：
  - 構文的に同一（`f(a: inout x, b: inout x)`）・包含（`a.merge(inout a.field)` の `a` と `a.field`・`xs` と `xs[i]`）→ エラー。
  - **同じ変数への添字を含むペアは、添字が異なって見えてもエラー**（`f(a: inout xs[i], b: inout xs[j])` は i・j の値によらず拒否）。添字の distinct 証明は行いません（Swift と同じ**変数粒度**）。要素対の操作はコレクション側のメソッドで提供します。
  - 同じ struct の**別フィールド**（`s.a` と `s.b`）→ OK（互いに素）。
- **異なる変数を root とする place 同士 → OK**（値意味論ではエイリアスし得ない・検査なし）。

**共有世界（MutableRef / MutexGuardの`.*`を跨ぐplace）＝静的拒否・ランタイム検査（panic）・セル pin。**

- **同じ参照 place の重複は静的に拒否**します。同じ呼び出しで、2つの `inout` 位置（`inout` レシーバを含む）が、同じ束縛から同じ参照 place を経由して重なる領域に届く場合はコンパイルエラーです。参照先が途中の引数評価で付け替わる可能性は考慮しません。例えば `f(a: inout current.*.n, marker: rebind(), b: inout current.*.n)` は、`rebind()` が `current` を別セルに付け替えても拒否します。同じセル内の互いに素なフィールドや、同じ束縛に属していても別々の参照フィールドを経由する place には、この制限を適用しません。 コンテナ粒度は参照先の重なりに適用します。`refs[i]` と `refs[j]` が同じ参照を取り出すか分からない場合は、評価済みのセルを実行時に比較します。
- 静的拒否の対象でない共有 place は、**呼び出し直前に評価済みのセルと領域を比較**し、重なれば **panic**。たとえば異なる束縛 `r1` と `r2` は、実行時には同じセルを指し得ます。
  - 同一セルの**同一フィールド**（`r1.*.n` と `r2.*.n`）→ panic。**別フィールド**（`r1.*.n` と `r2.*.m`）→ OK。
  - **コンテナ粒度**：同一セルのコンテナ値とその要素（`r1.*.xs` と `r2.*.xs[k]`）・同一コンテナの要素同士（`r1.*.xs[i]` と `r2.*.xs[j]`）は、添字を見ずに panic（Swift の配列プロパティと同粒度）。
  - 検査は place を求める際に**評価済みの値だけ**で行い、引数の部分式を再評価しません（副作用を二重に発火させない）。
- **セル pin**：deref を跨ぐ place を `inout` で貸すとき、コンパイラは**呼び出しの間そのセルを保持（retain）**します。呼び出し中にセルへの最後の参照が消えても（`MutableRef` 変数の付け替え等）セルは呼び出し終了まで生き、**pointee の `deinit`・解放は呼び出しの後**に起きます（Swift が class の base を retain するのと同じ機構）。この保証により **`MutableRef` 変数とその pointee の place は同時に貸せます**——`f(r: inout r1, x: inout r1.*.n)` は合法で、`x` は**呼び出し時点で `r1` が指していたセル**の `n` に束縛され（place は 1 回評価）、`r` の付け替えと独立に書き込みはそのセルへ届きます。読み取り専用の `Ref` からは `inout` place を作れません。

### 呼び出し中の同時アクセス防止

`inout` の長期 write access は、呼び出し先の本体から同じ storage を別名で読む／書く場合にも適用します。これは Swift と同じく単一スレッド内の memory exclusivity であり、並行性やデータ競合とは別の規則です。

この節で扱うのは `inout` の write access と読み借用・ambient read/write の衝突です。直接所有する `unique` 値の `borrow` は所有権・借用解析の対象であり、実行時検査へ委ねません。`borrow` 中に同じ直接所有の storage を `move` / `inout` / drop できないことは、[unique](#uniqueコピー不可型) の静的な借用規則として検査します。

一方、`Ref[T]` / `MutableRef[T]` の共有セル越しのアクセスは、`T` が `unique` でも共有セルの規則に従います。`unique` は値自体のコピーを禁じる性質であり、その値を保持する共有セルの別名参照を禁じません。読み借用と `inout` が同じセルの重なる場所に届くときは衝突です。評価済みのセル同一性と射影から静的に確定できればコンパイルエラー、実行時まで分からなければ必要な箇所で検査して panic にします。別セル・重ならないフィールド・読み借用同士は許可します。セルの寿命保持だけでは、内容へのアクセス競合を解消したことにはなりません。共有セルからの `move` は引き続き許可しません。

```plew
mut val stepSize = 1

fn increment(number: inout I64) {
    number += stepSize       // global read
}

increment(number: inout stepSize)   // コンパイルエラー: inout stepSize と global read が静的に重なる
```

同じ規則は、closure が参照キャプチャした `mut val` を読む／書く場合にも適用します。`inout` 中に同じ storage が capture 経由で触られるなら、重なったアクセスとして拒否または panic します。

一方、by-value 引数・by-value capture・通常の値読みは snapshot です。値は `inout` access が始まる前に独立コピーとして確定するため、呼び出し中に元の storage を読み続けるものではありません。

```plew
fn add(x: inout I64, y: I64) {
    x += y
}

mut val a = 1
add(x: inout a, y: a)    // OK: y は呼び出し前 snapshot
```

Plew の実装は Swift 風の全面的な `begin_access` / `end_access` 計装に限定しません。必要十分な条件は、active な `inout` place と、同じ storage に到達し得る ambient access の交差を漏らさないことです。直接所有する `unique` の借用衝突は所有権解析で静的に扱い、共有セル越しの借用は内容型のコピー可否によらずセルのアクセス検査に含めます。コンパイラは次の規則で同時アクセスを防ぎます。

- 静的に同じ storage と証明できるものはコンパイルエラー。
- `Ref` の同一セル・closure capture・動的 dispatch など、実行時まで同一性が分からないものは、実際の ambient access が起きる地点で active `inout` place と比較して panic。
- 明示した `extern(c)` 境界では、外部実装のeffectが不明という理由だけでactiveな `borrow` / `inout` との併用を拒否しません。外部コードによる別名アクセス・破棄・ポインタ保持がPlewの借用と寿命の規則を破らない責任は、FFI利用側が負います。詳細は[FFIの安全性と借用の責任](../04-execution/15-modules.md#ffiの安全性と借用の責任)を参照してください。Plew内の既知の衝突検査は維持し、FFI呼び出しを副作用なしとは扱いません。

copy-in/copy-out や get-modify-set の書き戻し自体は、その `inout` access の一部として順序づけられます。書き戻しを別の ambient write として扱って自己衝突させてはいけません。ただし、書き戻しのために実際に呼ばれる setter / `IndexSet` / `deinit` の本体が別の storage に read/write する場合、その effect は通常の呼び出しと同じく検査対象です。

Plew の実装方針は、全ての通常アクセスに計装を入れるのではなく、`inout` が active な呼び出しと、global / capture / `Ref` 経由など「別名で同じ storage に到達し得る ambient access」に限定して検査することです。これにより Swift と同じ exclusivity 意味論を保ちつつ、通常の local/by-value 読み書きには余計な runtime cost を持ち込みません。
