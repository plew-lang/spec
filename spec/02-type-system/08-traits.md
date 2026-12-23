# トレイト

トレイトは、型が満たすべき**要求**（メソッド・フィールド・関連値・関連型・factory）を束ねる抽象です。トレイト本体には**要求だけ**を書きます。要求の上に組む**提供メソッド**（`Iterator` の `map`/`filter` を `next` の上に作る類）は、トレイトと同じモジュールの `impl Trait { … }` に書きます（型の inherent `impl Type { }` と対称）。このうち **`pub impl Trait { … }` に置いた提供メソッドだけ**が外部 surface に載り、型への公開準拠 `pub impl Type as Trait` を通じてベア表面と境界 `where T: Trait` 越しに使えます。修飾なし `impl Trait { … }` はトレイト所有モジュール内の内部 helper で、外部 surface には載りません。準拠は `impl Type as Trait` で**明示的に宣言**し、各要求を `via`／本体で witness します（暗黙の準拠は起きません）。トレイトは[型引数](#トレイト名の-型引数と関連型束縛)（多重 conformance）と[関連型](#関連型associated-type)（出力）を持てます。

トレイトの宣言は型システムの[カスタム型](05-structs-enums.md)の一種で、`pub trait Shape { … }` のように書きます。本章では定義・関連型・継承・準拠の意味論、トレイトを値の型として使う**存在型**（`any`）、そして標準で提供されるトレイトのカタログをまとめます。

## Self・関連型・提供メソッドのコピー能力

Selfの許容範囲は`trait P`（コピー可能のみ）、`unique trait P`（uniqueのみ）、`allowunique trait P`（両方）で宣言します。関連型も`type Item`、`unique type Item`、`allowunique type Item`の三分類で、Selfとは独立です。uniqueな関連型を生成するコピー可能なSelfも、その逆も表現できます。宣言本体は許容範囲の共通能力だけで検査します。

```plew
allowunique trait Producer {
    allowunique type Item
    fn produce() -> Item
}
```

関連型要求が示す能力は型の契約であり、借用したself内のunique値をコピー・moveして返す許可ではありません。実装本体の所有権検査は通常どおり行います。フィールド要求も通常のstorageアクセスであり、uniqueフィールドの読み出しを所有値getterへ変換したり、借用戻り値を導入したりしません。

### 継承と能力範囲

子traitが宣言したSelfの全範囲を、すべての親traitが受け入れられなければなりません。親との交差で暗黙に範囲を狭めず、狭い宣言への修正を要求します。共通範囲が空でもエラーです。

```plew
allowunique trait A {}
trait B: A {}                 // OK
unique trait C: A {}          // OK
allowunique trait D: B {}     // Error: Bはコピー可能のみ
unique trait E: B {}          // Error: 共通範囲が空
allowunique trait F: C {}     // Error: Cはuniqueのみ
trait G: C {}                 // Error: 共通範囲が空
```

trait間準拠`impl B as A`もBの全準拠型でAの能力・関連型・要求を満たすことが必要です。現在の具体型の列挙や、対象の一部への暗黙限定では受理しません。条件付きtrait間準拠を別機能として導入しません。

継承した関連型は、同じ名前・同じ能力でも再宣言できません。既存の関連型への条件は、次の明示束縛で表します。

### 関連型束縛と提供範囲

```plew
fn processUnique[T, unique Item](source: T)
    where T: Producer[Item = Item] {}

impl[unique Item] allowunique Producer[Item = Item] {
    fn uniqueItemOnly() {}
}
```

左側Itemは選択済みの完全なtrait instanceの射影、右側Itemは導入した型引数です。呼び出し側が別の型を独立に選べるのではなく、その等式と能力条件を同じ適用検査で確認します。明示型引数でも一致検査は省略できず、関連型の出力だけから未選択のtrait instanceを推測しません。型引数にはSelf・trait instance・射影などの決定経路が必要です。

型引数の宣言範囲を関連型要求がすべて受け入れられる必要があります。通常の`type Item`へ`[allowunique Item]`を束ねると暗黙縮小、`[unique Item]`なら矛盾として拒否します。`unique type Item`には`[unique Item]`を使います。`allowunique type Item`には三分類のいずれでも明示的に対象を選べます。同じ能力を違う対象へ明示すること自体は禁止しません。

提供メソッドのSelf範囲は、無指定の`impl P`がコピー可能のみ、`impl unique P`がuniqueのみ、`impl allowunique P`が両方です。trait自身の能力を無指定implへ暗黙に引き継ぎません。宣言したSelf範囲全体をtraitが受け入れることを確認し、その後に明示した関連型条件等を適用します。コピー可能専用Pへのimpl allowunique P等を、交差だけ取って受理しません。

普通の型を主語とするimplではSelf修飾を使わず、型宣言・型引数条件・所有構造から能力を導きます。提供範囲の分割から準拠宣言の分割を自動的に許可しません。提供メソッドの衝突、pub、trait所有モジュール、所有モード一致は通常規則のままです。

## トレイトの定義（要求と提供メソッド）

トレイト本体には型が満たすべき**要求**だけを書きます（すべて本体なし）。フィールド要求・メソッド要求・関連値要求・関連型・**factory 要求**があり、各型は準拠時に `via`／本体で必ず witness します（後述「トレイト準拠と via」）。

factory 要求は、トレイトが「**この型を構築する手段**」を求めるものです（`From` の変換・`Chain` の再構築など）。本体なしの factory シグネチャ（[fallible factory](05-structs-enums.md#失敗し得るファクトリfallible-factory) も可）を書き、準拠側 impl が factory 本体を定義して witness します。生成が常に JSX `<Type.name … />`／factory で起きる原則を、トレイト要求でも保ちます。

```plew
trait Default {
    factory default()                 // factory 要求（全域）
}
impl Temperature as Default {
    factory default() { return <Temperature celsius=0.0 /> }  // 本体で witness
}
```

要求の上に組む**提供メソッド**（要求だけを使って組み立てる共有メソッド。`Iterator` の `map`/`filter` を `next` の上に作る類）は、**トレイトと同じモジュールの `impl Trait { … }`** に書きます。トレイト本体には要求（本体なし）、`impl Trait` には提供メソッド（本体あり）── 型の `struct`（フィールド宣言）と `impl Type`（メソッド本体）と同じ住み分けです。

`pub impl Trait { … }` に置いた提供メソッドは、トレイトの公開 surface です。公開準拠 `pub impl Type as Trait` を持つ型はその提供メソッドをベア表面に得て、`where T: Trait` 境界越しにも呼べます。修飾なし `impl Trait { … }` に置いた提供メソッドはトレイト所有モジュール内限定の helper です。公開提供メソッドの実装から呼ぶことはできますが、外部の準拠型のベア表面には載りません。

```plew
trait Stepper {
    fn step() -> I32                 // 要求：本体なし。各型が実装する
}

pub impl Stepper {                   // 公開提供メソッド（外部 surface に載る）
    fn doubleStep() -> I32 {         // self: Self: Stepper。要求 step() の上に組む
        return self.step() + self.step()
    }
}

struct Counter {
    mut val n: I32
}
impl Counter as Stepper {
    fn step() -> I32 { return self.n }   // 要求を witness するだけ
}
// counter.step() も counter.doubleStep() も呼べる。
// fn f[T](t: T) where T: Stepper の本体でも t.doubleStep() がベアで呼べる。
```

- **`impl Trait` の `self` は準拠型**（`Self: Trait`）。提供メソッドは `self` 経由で要求や同じ `impl Trait` 内の他メソッドを呼べる。本体はトレイトのインターフェースに対して**一度だけ**型検査される。
- **トレイト所有モジュールの `impl Trait` だけがベア提供メソッドを定義できる**（型の inherent `impl Type` と同じ「所有者のみ」コヒーレンス）。`pub impl Trait` は外部 surface、修飾なし `impl Trait` は所有モジュール内限定です。第三者がトレイトに提供メソッドを足す（`itertools` 的）のは**名前付き拡張** `extension X { impl Trait { … } }` で行い、使用箇所で `#X` を明示して opt-in する（→ [拡張](09-extensions.md)）。
- **トレイト間準拠 `impl B as A` も同じ**：`B` の全準拠型を別トレイト `A` へ準拠させる宣言は、**主語トレイト `B` を所有するモジュール内だけ**ベアに書ける（準拠は `B` 準拠型のベア表面に自動随伴）。`A` を所有するだけでは不可で、`A` owner が外部の `B` を `A` へ準拠させたい場合は `extension` 経由で `#Ext` opt-in する。型の項は trait instance ごとに高々一つの準拠を持ち、複数経路で同じトレイトに届く宣言は型の所有モジュールで宣言時エラー、trait-to-trait conformance の cycle は receiver や利用を待たない構造エラーとして reject する（→ [拡張：準拠は型の項ごとに一つ](09-extensions.md#準拠は型の項ごとに一つ経路の衝突は宣言時エラー)、[トレイト間準拠の循環](09-extensions.md#トレイト間準拠の循環は構造エラー)）。頭なし型変数 `impl[T] T as A where T: B` は禁止（錨が無く列挙不能）で、主語トレイト `B` を錨にした `impl B as A` で書く。
- **公開提供メソッドだけが準拠で自動随伴**：`impl A as Trait` を書けば A は `pub impl Trait` の提供メソッドをベア表面に得、`where T: Trait` 越しにも使える。修飾なし `impl Trait` の helper は外部に随伴しない。出どころは「明示した準拠／境界のトレイト」と「公開された提供メソッド」なので provenance は追える（ambient ではない）。
- **上書き不可**：準拠側 `impl Type as Trait`（`as` あり）が witness するのは**要求だけ**。提供メソッドに別の本体を与える（上書き）ことはできない。拡張でも定義し直せない。挙動を変えたい型は別の名前のメソッドを定義する（Swift の protocol extension に伴う静的／動的ディスパッチの食い違いを避けるため）。

### 提供メソッドの衝突（曖昧はエラー）

トレイト `P` と `Q` が同じ `foo()` を提供し、型 A が**両方に準拠**すると、A のベアに同名 `foo` が 2 つ載ります。**準拠の併存は許されます** ── ベアの `a.foo()` だけが**曖昧でエラー**になり、`a#P.foo()`／`a#Q.foo()` で源を選びます（[メソッド源の選択](09-extensions.md#メソッド源の選択ap)・generic の `where T: P + Q` と完全に同じ）。

```plew
trait P {}
pub impl P { fn foo() {} }
trait Q {}
pub impl Q { fn foo() {} }

struct A {}
impl A as P {}
impl A as Q {}        // OK：併存できる

a.foo()               // エラー：P.foo と Q.foo で曖昧
a#P.foo()             // P の foo
a#Q.foo()             // Q の foo
```

> 「同名同シグのベア宣言不可」は**同一の出どころで二重定義する**ことを禁じる規則で、別トレイト由来の 2 つが鉢合わせるのは*曖昧な呼び出し*の方をエラーにします（**曖昧はエラーを use site で適用**＝`any P` のメンバ診断と同じ）。要求（本体なし）が同名同シグなら衝突しません（1 witness で両方満たす＝define-once・後述）。

**ベアの `a.foo()` を使えるようにしたい（既定を 1 つ選ぶ）なら**、片方を privileged にします（いずれも任意・強制ではない）：

```plew
// (1) 片方の準拠を拡張に閉じる → もう片方がベア既定
impl A as P {}
extension AWithQ { impl A as Q {} }
// a.foo() → P・a#AWithQ#Q.foo() → Q（a#AWithQ.foo() は P・Q で曖昧）

// (2) inherent メソッドでベアを奪う
impl A { fn foo() { … } }
// a.foo() → inherent・a#P.foo()/a#Q.foo() で各トレイト版
```

### 関連型（associated type）

トレイトは**関連型**を要求できます。`type Name` で宣言し、シグネチャ中ではベア名で参照します。準拠側の impl が具体型に束ねます（`type Name = ConcreteType`）。

```plew
trait Iterator {
    type Item                       // 関連型の要求
    fn next() -> Optional[Item]     // シグネチャ中はベアで参照
}

impl Counter as Iterator {
    type Item = I32                 // impl が具体型に束ねる
    fn next() -> Optional[I32] { /* ... */ }
}
```

- **型引数（多重 conformance）と関連型（出力）の使い分け**: 入力＝呼ぶ側が選び 1 型に複数 conformance あり得るものは**型引数**にする（`Add[Rhs]`：`Vec` は `Add[Vec]` と `Add[F64]` の両方に準拠できる）。出力＝impl が一意に決めるものは**関連型**（`type Output`・`Iterator.Item`）。1 つのトレイトが両方を持ってよい（`Add[Rhs] { type Output }`）。複数 conformance のメソッドは引数型で区別される**オーバーロード**になる（→ [メソッドのオーバーロード](07-methods-impl.md)、[型変換と演算子](../03-expressions/12-operators.md)）。
- 関連型は**型の名前空間**に属し、メソッド・フィールドのオーバーロード集合とは別。関連型名がメソッド名と衝突することはない。`type Name = …` の充足に `via` は使わない（直接束ねる）。
- **制約を付けられる**: `type Item: Format` のように要求側で制約を課せる。impl はその制約を満たす型で束ねる。ベア `type Item` は制約なし。
- **トレイト間準拠を通した関連型も、generic 本体で還元する**: `impl P as R { type Item = I64 }` があれば、`where T: P` の本体で `T#R.Item` は `I64` である。拡張は準拠を差し替えないので（→ [拡張は準拠を足すだけ](09-extensions.md#拡張は準拠を足すだけ)）、型引数の型の項の `R` 準拠は、必ずその項の `P` 準拠に辺を当てたものになる（→ [ジェネリック本体の型検査](06-generics.md#ジェネリック本体の型検査宣言時abstract)）。core の `impl Iterator as Iterable` は `type Item = Self.Item` を束縛するので、`where T: Iterator[Item = I64]` の本体で `for x in it` の `x` は `I64` である。
- **外部からの射影の正規形は `T#Trait[Args].Item`**: 型変数経由で関連型を名指すときは、`#Trait` で関連型を探す起点のtrait instanceを明示し、trait が位置型引数を持つならその **全位置引数を必ず** `[...]` に書く。これは値メソッドの `a#P.foo()` と同じ「源の選択」であり、さらに trait instance を一意にする指定である。引数なし trait は `T#Iterator.Item` のように `[]` を省く。`T#Convert.Output` のように parameterized trait の引数を省く形は、たとえ現在の conformance が一つだけでも reject する（後から別 instance が加わって意味が変わるため）。関連型束縛 `Item = X` は出力を検査する制約であり、射影の instance 選択には書かない。`T.Item` は、`T` の制約集合を探索の起点として、関連型の宣言元とその完全なtrait instanceが一意に定まる場合の短縮形である。

#### 継承を含む関連型の一意性

`T.Item` と `T#Trait[Args].Item` は、探索の起点だけが異なり、同じ一意性規則を使います。前者はTの利用可能な制約集合、後者は明示した完全なtrait instanceを起点とし、そこから継承したtrait instanceも対象にします。子trait自身に関連型の宣言がなくても、一意に解決できれば子trait経由の射影を許可します。trait viewを作るための準拠・可視性の条件は通常どおり必要で、射影の表記から準拠を生成しません。

候補の同一性は、**関連型の宣言、宣言元traitのowner、およびその全位置型引数**で判定します。継承辺の型引数を置換してから比較し、同じ候補へ複数経路で到達しても一候補とします。異なる宣言またはtrait instanceは、同名でも、結果の具体型が等しくても別候補です。候補がなければエラー、複数なら曖昧さのエラーです。この重複除去は関連型名の解決に限り、準拠の根拠・経路の有効性や一意性を省略するものではありません。

```plew
trait Parent { type Output }
trait Child: Parent {}

fn example[T](value: T, output: T#Child.Output) where T: Child {
    // T.Output、T#Child.Output、T#Parent.Output は同じ関連型を指す。
}

trait First { type Output }
trait Second { type Output }
trait Both: First + Second {}

fn ambiguous[T](value: T) where T: Both {
    // T.Output と T#Both.Output は曖昧。
    // T#First.Output または T#Second.Output で範囲を指定する。
}
```

型引数付きの別の例として、`trait Parent[A] { type Output }` と `trait Child[B]: Parent[Array[B]] {}` を定義した場合、`T#Child[I64].Output` は `T#Parent[Array[I64]].Output` を候補とします。異なる位置型引数を持つ親instanceは、同じ関連型宣言へ到達しても別候補です。ダイヤモンド継承で同じ完全な親instance・同じ関連型宣言へ到達するだけなら曖昧にはなりません。

#### 合流した継承の関連型束縛は等しくなければならない

継承辺で親traitの関連型を束縛でき（`trait Sub: Parent[Item = Foo]`）、同じ完全な親instanceへ複数経路から到達すると、それらの束縛は一つの関連型を同時に制約します。**合流した束縛は互いに等しいと証明できなければならず、証明できない制約はそれを書いた位置でエラー**です。この規則は `any P[...]` と `where` 制約（複数の制約の組み合わせを含む）に共通で、型を書いた時点で判定します。宣言されたtrait自体は、型引数次第で合流しない使い方があるためエラーにしません。

```plew
trait Source[A] { type Item }
trait Pair[A, B]: Source[A, Item = I64] + Source[B, Item = String] {}
trait Pair2[A, B, C, D]: Source[A, Item = C] + Source[B, Item = D] {}
trait Same[A, B]: Source[A, Item = I64] + Source[B, Item = I64] {}

fn a(p: any Pair[I32, I32]) {}             // Error：Source[I32].Item が I64 と String の両方
fn b[T, U](p: any Pair2[T, T, T, U]) {}    // Error：Source[T].Item が T と U の両方（等しいと証明できない）
fn c[T](p: any Pair2[T, T, T, T]) {}       // OK：等しくしたい場合は同じ型引数で書く
fn d(p: any Same[I32, I32]) {}             // OK：束縛が一致
fn e[T, U](p: any Pair[T, U]) {}           // Error：T = U で Source[T] と Source[U] が合流しうる
fn g(p: any Pair[I32, I64]) {}             // OK：Source[I32] と Source[I64] は合流しない
fn f[P](p: P) where P: Pair[I32, I32] {}   // Error：where でも同じ
```

型引数を含む型では、型引数の選び方次第で別々の親instanceが同じinstanceになりうるかを、書いた位置で判定します。型引数はどの型にもなりうるものとして扱い、未確定の関連型の射影も、どの型とも等しくなりうるものとして扱います。合流しうる場合は、そうなる型引数の選び方のもとで束縛が等しいと証明できなければエラーです（`e`）。こうして型を書いた位置で決めておくので、具体化（`Box[I32]` と書く、ジェネリック関数を呼ぶ）の時点では改めて検査しません。具体化して初めて合流する型は、すでに書いた位置で拒否されています。

```plew
trait Mirror[A, B]: Source[A, Item = A] + Source[B, Item = B] {}

struct Box[T] { val v: any Pair[T, I32] }  // Error：T = I32 で合流し、Item が I64 と String
fn s[T, U](p: any Same[T, U]) {}           // OK：合流しても Item はともに I64
fn m[T, U](p: any Mirror[T, U]) {}         // OK：合流するのは T = U のときで、Item は T と U で等しい
```

具体化の時点で検査する案は採りません。エラーの位置が原因から離れ（ジェネリック関数の本体で書いた型の矛盾が、`any` を含まないシグネチャの呼び出し側で報告される）、具体化の経路すべてに同じ判定が要るためです。

```plew
fn first[T](it: T) -> Optional[T.Item] where T: Iterator {   // T.Item は T#Iterator.Item の短縮
    return it.next()
}

trait Parser { type Output }
trait Generator { type Output }

fn pair[T](x: T) -> (parsed: T#Parser.Output, generated: T#Generator.Output)
    where T: Parser + Generator
{
    // T.Output は Parser.Output と Generator.Output のどちらか一意でないためエラー。
}
```

```plew
trait Convert[From] { type Output }

fn decode[T](value: T) -> T#Convert[String].Output
    where T: Convert[String]
{ /* ... */ }

// `T#Convert.Output` はエラー: Convert の instance が未指定。
```

関連型の射影は、メソッド解決とは名前空間が別ですが、曖昧さの扱いは同じです。型自身の inherent メソッドがあればベアの `x.foo()` はそれを既定にでき、トレイト由来の同名メソッドは `x#P.foo()` で選べます。一方、関連型には inherent privileged に相当する実体メンバが無いので、同名関連型が複数あれば `T#Trait.Name` で探索範囲を絞ります。指定したtraitの継承範囲内でも複数候補が残る場合は、さらに宣言元などのtrait instanceを指定します。`via` で `fn bar() via foo` と束ねた場合は、要求名 `bar` もベアの呼び名として加わります（後述）。

#### トレイト名の `[...]`（型引数と関連型束縛）

トレイト名のあとの `[...]` には、**位置型引数**（`Add[Vec]`）と**関連型束縛**（`Iterator[Item = Foo]`）を書けます（Rust の `Trait<Arg, Assoc = T>` と同形で、記号だけ `[]`）。両者は混在可。supertrait や `where` 句のトレイト制約に加え、関連型射影の trait instance（`T#Add[Vec].Output`）でも使えます。射影では位置型引数だけが instance を選び、関連型束縛は書けません。

```plew
fn sum[T](it: T) -> I32 where T: Iterator[Item = I32] { /* ... */ }   // 関連型を束縛
fn g[T](x: T) where T: Add[Vec] { /* ... */ }                          // 位置型引数で右オペランドを指定
```

位置型引数を持つトレイトを**トレイト制約**（`where` 句・supertrait）に書くときは、その**全位置型引数を必ず** `[...]` に書きます。省いた制約は、その制約を書いた位置でコンパイルエラーです。

```plew
trait Convert[Input] { type Output }
fn f[T](x: T) where T: Convert {}          // Error：位置型引数 Input が未指定
fn f[T](x: T) where T: Convert[I64] {}     // OK
```

位置型引数には既定値も推論もなく、引数を省いた制約はどの trait instance を要求するのかを定めません。射影で全位置引数を要求する規則（`T#Convert.Output` の reject）と同じ理由であり、制約をいったん受理して、それを通す射影（`T.Output`）の時点で初めて拒否する形にはしません。関連型束縛は省略できます（`where T: Iterator` は `Item` を束縛しない制約）。

準拠を宣言する impl 見出し（`impl 型 as Trait[...]`）も同じです。準拠は一つの完全な trait instance に対して宣言するので、位置型引数を省いた `impl Vector as Add` は見出しの位置でコンパイルエラーで、`impl Vector as Add[Vector]` と書きます。

### トレイトの継承（supertrait）

`trait Sub: Super` は、`Sub` への準拠に `Super` への準拠を要求します（`where T: Trait` と同じく `:` は制約）。複数指定は **`+`** で連結します（`trait Sub: A + B`）。`where T: A + B` と同じく、`+` は**一つの主語（ここでは `Self`）に制約を重ねる**意味です。`where` ではカンマで述語を区切り、各述語に主語を書きます。関連型の束縛も同じ記法で書けます（`trait FooIterator: Iterator[Item = Foo] + Format {}`）。

```plew
trait BoundedStepper: Stepper {
    fn limit() -> I32                    // 要求
}

impl BoundedStepper {                    // 提供メソッド：親 Stepper の step() を使える
    fn cappedStep() -> I32 {
        val s = self.step()
        if s > self.limit() { return self.limit() }
        return s
    }
}
```

- **継承は制約であって自動実装ではない**: `impl Type as BoundedStepper` を書くには、別途 `impl Type as Stepper` も存在しなければならない（無ければエラー）。親準拠が暗黙に生成されることはない（暗黙準拠を持たない方針の一貫）。
- `Sub` の提供メソッド（`impl Sub`）は、`self` 経由で `Super` の要求を呼べる（継承で準拠が保証されるため）。
- ダイヤモンド継承で同名の**要求**が複数経路から来ても、同セレクタ・同シグネチャならオーバーロード集合の 1 つへ畳まれる（シグネチャ不一致はオーバーロードとして共存、または衝突ならエラー）。**公開提供メソッド**は準拠で随伴するので、別経路由来の同名・同シグネチャ公開提供メソッドが衝突するのは「型が両トレイトに準拠したとき」で、**呼び出し時に曖昧**になる（[提供メソッドの衝突](#提供メソッドの衝突曖昧はエラー)と同じく、`self#P.foo()` 等で源を選ぶ・ベア既定が要れば片方を拡張に閉じる）。トレイト定義そのものが衝突を強制することはない。

## 要求とデフォルト引数

trait本体のメソッド・factory要求にデフォルト引数を指定することはコンパイルエラーです。診断では、既定値を実装側に記述し、省略した形も要求する場合はその呼び出し形を別の要求として宣言するよう案内します。`impl Trait` の提供メソッド等、本体を持つ実装のデフォルト引数は禁止しません。

```plew
trait Build {
    factory()
    factory(count: I64)
}
```

要求への適合は宣言の引数個数の一致ではなく、要求する操作を呼び出せることに基づきます。上記の二つの要求は、準拠内の一つの実装 `factory(count: I64 = 5)` で満たせます。別のtraitがいずれか一方だけを要求する場合にも、同じ実体を明示的な準拠・`via`で使えます。暗黙の準拠は導入しません。

デフォルト引数によって増える呼び出し形の解決は通常呼び出しと共通です。generic境界でも具体型からでも、選択された実装の既定値を使います。省略引数の評価は[デフォルト引数](../01-basics/04-functions.md#デフォルト引数)のスコープ・評価順・寿命に従い、trait適合によって変更されません。

`via`も、要求の引数を用いた委譲先の呼び出しとして解決します。委譲先に追加の省略可能引数がある場合は、その実装の既定値を補完できます。候補選択・曖昧性は通常呼び出しの規則に従います。宣言種別、型制約、receiverと引数のpassing、戻り値と失敗型、async・diverge等の契約の一致は引き続き必要であり、結果の破棄等で不一致を隠しません。

## トレイト準拠と via

型のメソッド・フィールドはセレクタ（名前＋ラベル）ごとの**オーバーロード集合**を成します（→ [メソッドのオーバーロード](07-methods-impl.md)）。同一シグネチャで別物を作ることはできません。トレイトへの準拠は `impl Type as Trait` で**明示的に宣言**し、その中で各要求を **`via` で実体メンバに束ねる**か、メソッドならその場で本体を定義します。**準拠は暗黙には成立しません** — 名前が一致するだけのメソッドが勝手に witness になる「うっかり準拠」は起きません。

trait要求の宣言も通常関数等と同じ型オーバーロードの受理規則に従います。同一セレクタの各要求対に、型構造と確定済み等式から証明できる区別位置が必要で、要求ごとの型引数の個数・使用位置を揃える追加条件はありません。traitの`Self`・型引数は同じtrait instanceの共通環境、各要求自身の型引数は別々の宣言の環境として扱います。抽象的な型引数や未確定の関連型が、異なる表記だから一致しないとは仮定しません。要求が呼ばれなくても宣言時の検査は必要です。

```plew
trait Drawable {
    val width: I32         // フィールド要求
    fn draw() -> String    // メソッド要求
}

struct Sprite {
    val w: I32
}

impl Sprite {
    fn render() -> String { return "..." }  // 実体メソッド
}

impl Sprite as Drawable {
    val width: I32 via w               // 要求 width（型つき）を実体 w に束ねる
    fn draw() -> String via render     // 要求 draw（完全シグネチャ）を実体 render に束ねる
}
```

`via` の左辺は**常に要求の完全なシグネチャ**（メソッドは `diverge` の有無・receiver mode・引数ラベル・型・戻り型、フィールドは型）を書きます。本体定義形（`fn draw() -> String { … }`）と対称で、トレイトを見なくても各行が何を満たすか分かり、同名要求が複数あっても一意に特定できます。`diverge fn abort() via halt` は `diverge fn halt()` だけを束ねられ、通常の `fn halt()` は witness にできません。

実体に対応するメソッドが無い要求は、impl 内でそのまま本体を定義します（新しい実体メソッドになります）。

```plew
impl Sprite as Drawable {
    val width: I32 via w
    fn draw() -> String { return "drawn" }  // 実体が無いのでここで定義（via 形と対称）
}
```

同名の要求が複数ある（要求がオーバーロードされている）トレイトも、左辺のシグネチャで一意に witness できます。

一つの準拠要求のvia先を、コピー可能用／unique用の排他的な候補群で満たすこともできます。準拠宣言の全適用範囲で要求を一意に満たし、共通の呼び出し・所有モード・関連型契約が一致することが必要です。候補・条件・witnessの根拠を宣言時に確定し、具体化時の任意の再探索で補いません。同じ型・trait instanceの準拠宣言そのものを能力条件で分割する機能は提供しません。

### 準拠の可視性（`pub impl`）

準拠も他の `impl` と同じく**ブロック単位の可視性**を持ちます（→ [メンバの可視性](05-structs-enums.md#トレイト準拠の可視性)）。**`pub impl Type as Trait { … }` は公開準拠**で、`Type` が見える所どこでもその準拠が与えるメソッドを（トレイト名を書かずに）呼べます。修飾なし `impl Type as Trait { … }` は**内部準拠**で、準拠の事実はモジュール内で成立し `where T: Trait`／`any Trait` に使えますが、外部からメソッドを呼ぶと可視性エラーになります（内部用ヘルパトレイトへの準拠を閉じるのに使う）。Plew はトレイトメソッドをレシーバ型だけで解決し use を要さないため、Rust の「トレイトがスコープに無ければ呼べない」が自然には効かず、**隠す軸はこの `pub impl` か否か**になります。外部到達は「型の `pub`」＋「`pub impl`」で決まります（coherence の大域事実である準拠そのものは隠さず、隠すのはメソッドアクセス）。

```plew
trait Writer {
    fn write(data: Bytes) -> Result[I32, Error]    // 同名・別シグネチャの要求
    fn write(data: String) -> Result[I32, Error]
}

impl File as Writer {
    fn write(data: Bytes) -> Result[I32, Error] via writeBytes
    fn write(data: String) -> Result[I32, Error] via writeText
}
```

### ルール

- **全要求を明示的に束ねる**: フィールド・メソッドを問わず、各要求は `via` で実体メンバを指すか、メソッドなら impl 内で本体を定義する。**`via` 左辺は常に完全なシグネチャ**（名前一致でも `val width: I32 via width` のように書き、省略しない）。空の `impl Type as Trait {}` は準拠失敗。
- **define-once（出どころごとに一つ）**: 同じセレクタ・同じ引数型のメソッドの本体は、出どころ（型自身の inherent な `impl Type {}`、各トレイト）ごとに**一箇所だけ**定義できる。trait impl は要求に本体を与えられ、型自身に同じシグネチャの inherent メソッドがあっても併存する。ベアの呼び名は inherent のもので、トレイト版は `a#P.foo()` と generic なコードから使う（→ [同名のメンバは出どころで区別する](09-extensions.md#同名のメンバは出どころで区別する拡張は既存の呼び名を変えない)）。同じ本体を共有したいときは `via` で参照する。フィールドはストレージなので struct 宣言で定義し、trait impl からは `via` で束ねるだけ（trait impl はフィールドを新設しない）。
- **別名はベアでも呼べる**: `fn draw() -> String via render` のように要求名と実体名が違う場合、要求名（`draw`）も**ベアの呼び名として加わる**。`sprite.draw()` も `sprite.render()` も同じメソッドを指す（トレイト経由で呼べてベアで呼べないのは不自然、という方針）。別名はトレイト由来のメンバとして加わるので、型自身に同セレクタ・同シグネチャのメンバがあれば、ベアの呼び名は型自身のものになる（引数が違えばオーバーロードとして共存）。
- **呼び出し契約の一致**: `via` 先は要求の引数で呼び出せなければならない。実装側のデフォルト引数による補完を認めるが、補完後の呼び出しの型・所有権・結果等の契約は要求と一致しなければならない。`diverge` の有無も一致の一部であり、trait 継承で同じ要求を一つに畳めるのもこの完全シグネチャが一致するときだけである。合わなければエラー（改名するか、`via` を使わず trait impl に本体を書く）。dispatch は witness の `diverge` 契約を保つため、その呼び出し後の制御フローも到達不能となる。

関数型を含む引数・戻り値・関連型の適合では、その関数型内のdiverge契約も保持します。例えば`fn handler() -> diverge fn()`は関数値を正常に返す要求であり、要求自体が発散する`diverge fn handler()`とは異なります。通常関数型と発散関数型をUnit化や結果破棄で一致させません。
- **1 メンバで複数トレイトを witness 可**: 同じ実体メソッドを複数の trait impl から `via` で束ねてよい。シグネチャが噛み合う限り、1 つの `Foo.bar` が複数トレイトの要求を同時に満たせる。
- **同名・同シグネチャで別挙動が必要なら trait impl に本体を書く**: 型自身のメソッド同士は、**同じシグネチャ**で別実装を作れない（引数型が違えばオーバーロードとして同居できる）。トレイトの要求と型自身のメソッドで別の挙動が必要なら、trait impl に本体を書き、呼び出し側は `#P` で選ぶ。拡張が型に足すメソッドは、既存のどのメンバとも同じシグネチャにできない（[拡張](09-extensions.md#同名のメンバは出どころで区別する拡張は既存の呼び名を変えない)）。
- **準拠の impl の中の `self`**: `impl Type as P`（拡張の中のもの、トレイト間準拠 `impl B as P` を含む）の本体でも、`self` にトレイトのビュー `#P` は付かず、名前の解決は通常の規則（型自身のメンバが先）。同じシグネチャのメンバが型自身にあれば、`P` のものは `self#P.foo()` で呼ぶ。拡張の中の impl なら、`self` に付くのはその拡張のビューだけ（→ [拡張と準拠の impl の中の `self`](09-extensions.md#拡張と準拠の-impl-の中の-self)）。

## トレイトを値の型として使う（存在型 `any`）

トレイト名はそのままでは値の型になりません。**`any P` と書いたときだけ**、「P に準拠する*任意の*具体型」を型消去して持つ**存在型**になります。要素ごとに別の具体型を入れられる（**異種混在**）ので、「準拠さえしていれば何でも入る」コレクション（React 風のツリーなど）を素直に書けます。

```plew
trait Drawable {
    fn draw() -> String
}

// 別々の具体型を 1 つの配列に混在できる
val shapes: Array[any Drawable] = [circle, square, label]
for val s in shapes {
    print(s.draw())                 // 動的ディスパッチ
}
```

`any P` は**第一級の型**で、型を書ける場所すべて（変数・フィールド・引数・戻り値・ジェネリック引数 `Array[any P]`・関連型束縛）に置けます。戻り値にも使えるので、具体型を隠す opaque な戻り（Swift の `some`）は別に設けず、存在型 `any` に一本化します。

### コピー能力による二分類

| 存在型 | 注入できる具体Self | 存在型自身 |
|---|---|---|
| any P | コピー可能型のみ | コピー可能 |
| any unique P | unique型のみ | unique |

`any allowunique P`は認めません。二分類は別の型であり、両方向の暗黙変換と、その変換用の特別な明示変換を提供しません。コピー可能値を消費して渡すことを理由にany unique Pへ注入することもできません。trait自身のSelf範囲も満たす必要があるので、コピー可能専用Pに対するany unique P、unique専用Pに対するany Pは拒否します。allowunique traitに対しても、利用箇所ではどちらの存在型かを指定します。

関連型の能力と存在型Selfの能力は独立です。`any Producer[Item = Job]`はJobがuniqueでも、格納するSelfがコピー可能ならコピー可能です。返す新しいJobの所有権と、存在型自体のコピーを混同しません。sendabilityは同じ分類へ追加する独立の保証で、`any unique sendable P`も表現できます。保証消去は同じコピー能力分類の中だけで認め、unique指定からsendableは導きません。

提供メソッドはany Pからコピー可能Self用と共通版、any unique Pからunique Self用と共通版を使えます。関連型・公開性・下記のSelf入出力制限も満たす必要があります。uniqueのmove receiver／引数は箱を含めて一度だけ消費します。borrow/inoutは通常の呼び出し区間に従い、inoutの書き戻しでは開いた具体型を固定し、別の具体型へ入れ替える機能にはしません。

### generic呼び出しでの暗黙opening

存在型そのものをTへ束縛して宣言条件を満たせる場合、そのまま渡します。中の具体Selfに対するtrait準拠が必要な場合だけ、保持するwitnessを使ってそのSelfを開きます（Pからベアなトレイト間準拠で届く準拠は、そのwitnessから作ります）。存在型自身をtraitへ自動準拠させる規則ではありません。

```plew
fn equalToItself[T](value: T) -> Bool where T: Eq {
    return value == value
}
fn example(value: any Eq) {
    equalToItself(value)  // OK: 一つの隠れSelfをTとして扱う
}
```

無制約の`box[T](value: T) -> Box[T]`ならTはany Pのままで、結果もBox[any P]です。T: Pを要求するならopeningが必要です。明示型引数を勝手に置き換えず、能力だけで満たせる条件のためには中を開きません。関連型束縛・sendable保証・所有モード・評価順を保持し、opening失敗を理由に別overloadや別解釈へ後戻りしません。

独立した二つの存在型から同じ隠れTは保証できないため、同じTを要求する二引数関数へ渡しても拒否します。any Eq同士の直接比較も拒否し、同じ変数を二度書いたときだけ比較を許す例外や、実行時型一致による救済は追加しません。Container[any P]をContainer[T]へまとめて開くこともしません。

### 結果の再消去の範囲

メンバdispatchと暗黙openingの結果に同じ規則を使います。

- 直接のSelf／開いたTは、元のtrait instance・関連型束縛・copyable/unique分類・sendable保証を保つ存在型へ戻します。
- 完全に束縛済みの関連型と、隠れSelfに依存しない型は、決定済みの型のまま返します。
- ラベル付き無名レコードには要素ごとに同じ規則を適用します。ただしunique要素を含む無名レコードの禁止は維持します。
- Box[Self]、Optional[Self]、Array[Self]等の名目genericをBox[any P]等へ自動変換しません。隠れSelfが外へ出るその呼び出しを拒否します。
- 隠れSelfを含む関数型も、変換用closureを合成して救済しません。

結果を表現できなかったことを理由に、opening済みTを存在型自身の束縛へ変更したり、別overloadへ戻ったりしません。入力・結果を通じて、借用の返却や公開ライフタイムは追加しません。

### 存在型の sendability

無印の **`any P` / `any unique P` は常に nonsendable** です。実行時にたまたま sendable な具体値だけが入っていても、型消去時に sendability 保証を保持していないため、whole-program の流入集合から保証を暗黙に回復しません。別スレッドへ送れる存在型は、分類に応じて`any sendable P` / `any unique sendable P`と明示します。

```plew
val local: any Drawable = circle
val transferable: any sendable Drawable = circle // Circle が sendable なら OK

spawn { render(local) }        // Error：any Drawable は nonsendable
spawn { render(transferable) } // OK
```

`any sendable P` へ具体値を注入するとき、その具体型が sendable でなければコンパイルエラーです。保証の変換は [`sendable fn` と通常の `fn`](../01-basics/04-functions.md#sendable-クロージャ) と同じ向きに限定します。

- `any sendable P` → `any P`、`any unique sendable P` → `any unique P`は同じコピー能力分類の保証消去として暗黙変換できる。
- `any P` → `any sendable P`、`any unique P` → `any unique sendable P`は不可。中身が実際には sendable でも、消去済みの保証を後から回復しない。
- `any sendable P` は `[sendable T]` を満たすが、`any P` は満たさない。
- `any P` をフィールド/payloadに持つ外側は nonsendable。`any sendable P` は sendable な構成型として通常の構造的導出に参加する。

`any sendable P` が保証するのは、型消去された具体値と existential storage の**移送可能性**です。動的に選ばれる witness が可変／nonsendable なトップレベル状態へ到達しないかは別軸であり、[`spawn` の実行依存グラフ](../04-execution/14-concurrency.md#spawn-からのトップレベルアクセス)が候補 witness の effect summary まで推移検査します。`Self` を返すメンバを `any sendable P` 越しに呼んだ場合、結果も保証を保って `any sendable P` へ再消去されます。

### 存在型とジェネリックは別物

同じ「P に縛る」でも、ジェネリック境界と存在型は能力が違います（横着すると後者を書きがちですが、取り違えないこと）。

| | `fn f[T](x: T) where T: P` | `fn f(x: any P)` |
| --- | --- | --- |
| 要素の型 | 全部同じ具体型 `T`（**同種**） | 各値が別の具体型でよい（**異種**） |
| ディスパッチ | 静的（単相化） | 動的 |
| 使える要求 | **すべて**（`Eq`/`Ord`/`From` も） | 制限あり（下記） |

「1 種類で十分・最大限に操作したい」ならジェネリック、「異種を混ぜたい」なら `any` を選びます。

### 形成の条件：型引数・関連型をすべて束縛する

`any P` を作るには、P の**型引数と関連型をすべて指定**しなければなりません（未指定は禁止）。

指定が要る関連型には、P が**継承した親traitの関連型**も含みます。継承辺の束縛（`trait N: Source[I32, Item = I64]`）で確定していない親の関連型は、P の `[...]` に `名前 = 型` で書きます。継承辺で確定済みの関連型は書かなくてよく、書いた場合は継承辺の束縛と同じ合流規則に従います（等しいと証明できなければエラー）。名前だけでは一つの関連型に決まらない場合（別々の親instanceに同名の未確定の関連型がある場合）は、指定が曖昧なためエラーです。

```plew
trait Source[A] { type Item }
trait L: Source[I32] {}
trait N: Source[I32, Item = I64] {}
trait L2: Source[I32, Item = Out] { type Out }
trait M: L2 + Source[I32, Item = I64] {}

any L                  // Error：継承した Source[I32] の Item が未指定
any L[Item = I64]      // OK：親の関連型を L の [...] で指定
any N                  // OK：Item は継承辺で I64 に確定済み
any M[Out = I64]       // OK：書いた Out = I64 から、二経路の Item がともに I64 と導ける
```

```plew
any Iterator                        // Error：関連型 Item が未束縛
any Iterator[Item = I32]            // OK
fn f[T](i: any Iterator[Item = T])  // OK（T は呼び出しで具体化される）
any Add                             // Error：型引数 Rhs・関連型 Output が未指定
any Add[I32, Output = I32]          // OK
```

継承によって同じ親instanceへ合流する関連型の束縛は、等しいと証明できなければなりません（[合流した継承の関連型束縛](#合流した継承の関連型束縛は等しくなければならない)）。

この縛りにより、`any P` の中で**まだ消去されているのは `Self` だけ**になります（関連型は具体型に確定済み）。次の呼び出し規則がこの一点だけで決まります。

### 呼べるメンバ・呼べないメンバ（使用箇所で診断）

Selfのコピー能力と型引数・関連型の束縛条件を満たせば、メンバにSelf入力があることだけでは存在型の形成を禁止しません。代わりに**個々のメンバが呼べるかを使用箇所で判定**します。直感は「自分自身への操作・結果を返す操作は OK、自分と同じ未知の型の値を受け取る操作は NG」。

- **呼べる**：`self` を受け取り、`Self` が**出力位置にしか出ず、上記の再消去範囲で表現できる**メンバ。直接の `Self` はレシーバと同じ保証の存在型へ再消去される（`any P` 越しなら `any P`、`any sendable P` 越しなら `any sendable P`）。関連型は具体型に確定しているので入力に現れても問題ない（`any Add[I32, Output = I32]` で `add(lhs~: any, rhs~: I32)` は呼べる）。
- **呼べない**：
  - `Self` が**非レシーバの入力位置**に現れるメンバ（`Eq` の `eq(lhs~: Self, rhs~: Self)` の `rhs`）。2 つの `any Eq` の具体型が一致する保証がないため、**その呼び出し行で**エラー。
  - **関連関数・factory**（`self` を受けない＝witness を運ぶレシーバが無い。`From.from` など）。

```plew
fn f(a: any Eq, b: any Eq) {        // 型として持つ・配列に入れる・渡すのは自由
    a == b                          // Error：Self 入力。型ではなくこの行で弾く
}
```

直接呼べる要求がない`any Eq`等も、形成条件を満たせば型として保持・受け渡しできます。必要なgeneric呼び出しでは前述の暗黙openingを使えるため、直接dispatchできないことだけを根拠に無用途のlintを要求しません。

メソッドの`where`条件も使用箇所で満たす必要があります。隠れた`Self`について使えるのは、存在型のtrait自身・明示的な継承・関連型制約等が保持する保証と、そこからベアなトレイト間準拠で届く準拠です。束縛済みの関連型や呼出し側のgeneric前提は、それぞれ確定した型・前提として検査します。

**`any P`の隠れた型は、Pからベアなトレイト間準拠で届くtraitの準拠も使えます。** 存在型が保持するのは、Pのwitnessと、Pの継承・関連型制約が保証するものです。`impl P as Q`があれば、隠れた型のQ準拠は、その型のPのwitnessに`impl P as Q`を当てたものです。拡張は準拠を差し替えないので（[拡張は準拠を足すだけ](09-extensions.md#拡張は準拠を足すだけ)）、これは隠れた型の項が持つQ準拠そのものです。ベアな`impl P as Q`はPの所有モジュールにしか書けないので、Pから届く辺は`any P`を書いた位置から見えています。拡張の中の辺（`extension E { impl P as Q }`）は`any P`の型から見えないので使えません。実行時に別traitの準拠を探すことはしません（[ダウンキャストは無い](#ダウンキャストは無い)）。

```plew
trait Q {}
trait P { fn get() -> I64 where Self: Q }
impl P as Q {}

fn probe(value: any P) -> I64 {
    return value.get() // OK：隠れSelfはPから辺でQに届く
}
```

`trait P: Q`（Pに準拠する型が、それぞれQを自分で実装する）と`impl P as Q`（辺がPの全準拠型にQを与える）は、どちらも`any P`から使えます。呼べない条件付きメンバがあることだけで`any P`の形成を禁止するわけではありません。存在型の値に拡張を付けること（`p#E`）はできません（→ [拡張は具体的な項にだけ付ける](09-extensions.md#拡張は具体的な項にだけ付ける)）。

存在型のdispatchは、選択済みのwitnessと保持する保証に従います。実装の完成・未対応範囲は言語の形成規則とは区別します。

### ダウンキャストは無い

`any P` から元の具体型や別トレイトへ取り出す**ダウンキャストは提供しません**（Rust と同じ姿勢。Swift の `as?`・Go の type assertion に当たるものは無い）。`any P` は「P のインターフェースだけを使う」という意図を表す道具で、具体型を回収したくなったらその意図に反しています。**「どれか」を知りたい閉じた集合は[列挙型](05-structs-enums.md)＋網羅 `match`** が担い、`any P` は**開いた集合をインターフェース越しにだけ扱う**ために分けてあります。

設計上の理由：

- **開いた存在型は網羅できない**。任意の具体型が後から準拠し得るので、型での分岐は必ず `_` フォールバックを伴う可謬チェックにしかならず、「match は網羅必須」という Plew の原則と噛み合わない。
- **`as` は infallible 固定**（[型変換](../03-expressions/12-operators.md)）で可謬なダウンキャストを載せられない。`TryFrom` は値変換であって型同一性クエリではない（別カテゴリ）。
- ダウンキャストの定番動機＝エラー検査は、Plew では[エラーが値型 enum](../03-expressions/13-error-handling.md) で集約 From 済みのため**既に具体 `match` で見る**。最大の使い所が存在型側に無い。

> 欲しくなったら設計の誤りを疑う、という立場を既定にします。将来 additive で入れるとしても、`Any` 風の opt-in 定型ではなく `match` の型パターン（`_` 強制で開放性に正直・具体型のみ・`any P → any Q` のグローバル準拠探索は採らない）を第一候補とします。

## 標準トレイト

言語・コアライブラリが提供する主要トレイトです。**演算子・変換・Optional 系トレイトの意味論（シグネチャ・脱糖・型引数の有無・NaN の扱い）の正典は [型変換と演算子](../03-expressions/12-operators.md)** にあり、ここでは所在の一覧だけを示します。型引数を持つか関連型にするかの判断基準は[上記の使い分け](#関連型associated-type)（入力＝型引数で多重 conformance／出力＝関連型）に従います。

### 基本トレイト

演算子に対応しない純粋なトレイトで、本章が正典です。

> **`Clone` トレイトは持ちません**：値意味論（CoW）では代入・受け渡しが独立コピー（`mut val b = a`）なので明示的な複製は不要です。共有 identity が要るときだけ [`Ref` / `MutableRef`](../01-basics/03-values.md#ref--mutableref--weakref共有参照)（コピーで共有）→ [値・変数・所有権](../01-basics/03-values.md)。

- `Hash: Eq`: ハッシュ値計算。`Dictionary`/`Set` のキー境界で、衝突解決に等価比較が要るため `Eq` をスーパートレイトに持つ（`Ord: Eq` と同じ形）。算法は Rust 流の `Hasher` ストリーミング方式に倒すが、正確なシグネチャはコアライブラリ設計時に確定（`@[Hash]` で導出可）
- `FormatOptions`: 失敗しない引数なしfactoryによるデフォルト書式設定の構築。詳細は [文字列](../01-basics/02-basic-types.md#変数展開)。
- `Format` / `TextOutput`: 出力先へ書く書式化と、その出力先。型付きOptions・`Output.Error`・String factoryによる文字列化は [文字列](../01-basics/02-basic-types.md#変数展開) を参照。

### 演算子・変換・Optional 系トレイト

各演算子は対応トレイトのメソッドの糖衣です。詳細な意味論は [型変換と演算子](../03-expressions/12-operators.md) 章を参照（一覧のみ）。

| 種別 | トレイト | 演算子・用途 |
| --- | --- | --- |
| 変換（全域） | `From[Source]` | `x as T`（無名 factory `(from:)`・必ず成功。`try` のエラー変換も） |
| 変換（可謬） | `TryFrom[Source]` | `<T.checked source=… />`（fallible factory `checked`・関連型 `Error`・`Result[Self, Error]`。`as` 糖衣なし） |
| 算術 | `Add[Rhs]` / `Sub[Rhs]` / `Mul[Rhs]` / `Div[Rhs]` | `+ - * /`・結果型は `type Output` |
| 等価 | `Eq`（型引数なし・右辺 `Self`） | `== !=` |
| 順序 | `Ord: Eq`（型引数なし） | `< <= > >=` |
| 単項 | `Not` | 前置 `!`（eager） |
| 添字 | `Index[Key]` | `collection[key]` |
| Optional チェーン | `Chain` | `?.` |

> **`&&` / `||` はトレイトではありません** — Bool 限定・オーバーロード不可の、短絡する制御フロー（`if` の糖衣）です。`??`（nil 合体）は演算子として持たず（右オペランドの暗黙遅延を避けるため）、`Optional.unwrapOr(fallback:)` メソッドで代替します（→ [論理結合子・Nil 合体演算子は持たない](../03-expressions/12-operators.md)）。
