# 関数

## 関数宣言

```plew
pub fn functionName[T, U](
    arg1: Type1,
    inout arg2: Type2,
    arg3: Type3 = defaultValue
) -> ReturnType where T: Trait1, U: Trait2 {
    // 関数本体
}
```

引数のモード（`borrow`／`inout`／`move`・コピー可能は既定で by-value）、`async fn`／`spawn fn`／`diverge fn`、型引数の能力マーカー（`allowunique`／`sendable`）は [値・変数・所有権](03-values.md)・[非同期処理とメモリ管理](../04-execution/14-concurrency.md)・[ジェネリクス](../02-type-system/06-generics.md) を参照。

一つの引数リストに書く**束縛名は互いに異なる必要があります**。これは関数・メソッド・factory・trait要求・クロージャに共通で、`~:`でラベルを抑制した引数も含みます。引数リストは一つの束縛グループであり、後ろの同名引数によるシャドーイングとしては扱いません。

```plew
fn duplicateNames(value~: I64, value~: I64) {} // エラー: 束縛名が重複
val duplicateClosure = fn(value: I64, value: I64) {} // エラー: クロージャも同じ
fn good(first~: I64, second~: I64) {} // OK: 無ラベルの位置は複数あってよい
```

外側の束縛を引数名で隠すことや、本体の後続の明示的な`val`/`mut val`で再宣言することは、[通常のシャドーイング規則](03-values.md#再宣言shadowing)に従います。引数グループ内の重複を禁止することから、同名の再宣言全体を禁止する規則は導きません。関数型の無ラベル位置はローカル束縛を宣言しないため、`fn(I64, I64) -> ()`もこの束縛名の検査対象ではありません。

名前付きの `fn` 宣言は**呼び出せる宣言**であって、第一級の関数値ではありません。裸の関数名を値として読めず、関数値が必要なら[無名関数（クロージャ）](#無名関数クロージャ)で明示的に包みます。

```plew
fn double(value: I32) -> I32 { return value * 2 }

val f = double                                      // エラー: 名前付き関数は値ではない
val g = fn(value: I32) -> I32 { return double(value: value) }  // OK
```

### `diverge fn` ── 正常 return しない関数

`diverge fn` は、正常には呼び出し元へ戻らないことを**宣言で明示する**修飾子です。`panic` や終了処理を構文・隠れた intrinsic として特別扱いせず、呼び出し先のこの契約だけから制御フローを決めます。

```plew
use @Std/Io only { eprint }
use @Std/Process only { ExitCode, exit }

diverge fn fatal(message~: String) {
    eprint("fatal: {message}\\n")
    exit(code: ExitCode.failure)
}
```

- free 関数・読み借用メソッド・関連関数・trait requirement・無名関数・関数型に指定できる。`-> ReturnType` は書けない。名前付き宣言の許可形は `diverge fn` と `assoc diverge fn` で、`inout diverge fn`／`move diverge fn` は不可である。呼び出し元へ戻らないため writeback／消費後の accessibility は観測できず、意味を持たない mode を増やさない。`async`／`spawn` との併用も不可。trait requirement とその `impl` の宣言は一致しなければならない。selector／overload の識別子ではないため、同じ selector に通常の `fn` と `diverge fn` を重ねて宣言できない。
- 本体は通常の `return` または素通りで完了できない。正常return・素通りがないことを本体のフローから検査する。diverge呼び出し・空match・非終了loop等で正常に戻らない本体を認めるが、関数を抜けるreturnは認めない。呼び出しは値を生成せず、代入・引数等の値位置には置けない。分岐の発散アームとしては使える。詳細は[値利用と発散](../03-expressions/11-control-flow.md#値利用と発散)。
- factoryには指定できない。Plewに一般のNever型はなく、発散結果を型引数へ代入しない。ただし発散する関数値は通常の値なので、その関数型はfield・引数・戻り値・associated type・型引数で使える。
- `async diverge fn` と `spawn diverge fn` は当面禁止する。非同期 task の非完了・worker の寿命は、同期的な「呼び出し元へ戻らない」とは別の意味論として定義する。

## 戻り値（`return` は明示）

関数は**末尾式を暗黙に返しません**（Rust と異なる）。`()` 以外の値を返すには `return` を書きます。`give` は[自身が属するブロックの結果](../03-expressions/11-control-flow.md#ブロックと-give-文)を渡します。関数本体に直接書くことはできません。

戻り型を持つ（`()` 以外の）関数は、**全ての経路で `return` または発散して抜けなければコンパイルエラー**です（末尾に到達して値を返さない「素通り」は、未初期化の値を黙って返すことになるため loud に拒否します。[発散規則](../03-expressions/11-control-flow.md)に従い、`diverge fn` の呼び出し・両枝が発散する `if`/`else`・全アームが発散する網羅 `match`・脱出 `break` のない `while true` は「発散」と見なされます）。

```plew
fn f(e: E) -> U64 {
    match e {
        E.A(val x) => { return x }
        E.B(val y) => { return y }
    }
}                         // OK: 全アームが return

fn bad() -> U64 { 5 }     // エラー: 末尾式は暗黙 return されない（`return 5` と書く）
```

### 戻り型の省略は `()`

通常の同期関数宣言で `-> ReturnType` を省略した場合、戻り型は暗黙に `()` となります。省略は `-> ()` と同じ意味であり、「呼出し結果を値として使えない関数」という別の種類を作りません。本体から別の戻り型を推論する指定でもありません。

```plew
fn perform() {}
fn explicitUnit() -> () {}

fn example() {
    val completion: () = perform()       // OK: 省略時も通常の Unit 値を返す
    val other: () = explicitUnit()       // 同じ戻り型
}
```

`()` を返す関数は、正常に本体の末尾へ到達すると `()` を返します。明示的な `return` または `return ()` で終了してもよく、上記の全経路で値を明示的に返す検査の対象外です。呼出し結果は通常の Unit 値なので、束縛・引数・戻り値として利用できます。`diverge fn` は正常に戻らず値を生成しない別の契約であり、この規則で Unit 値を返す関数にはなりません。クロージャの型注釈を期待する関数型から補う規則は[無名関数](#無名関数クロージャ)を参照してください。

**採用理由**：generic 関数が結果型 `T` を介して処理を包む・合成する際、値を生成する処理と作用だけを行う処理を、後者の `T = ()` として同じ仕組みで扱えるようにします。また、成功時に追加情報を持たない処理を `Result[(), E]` で表す設計と一貫させ、通常の関数の結果も同じ Unit 値として接続できるようにします。単に呼出し結果を変数へ保存できるようにするためではなく、generic 関数の汎用化と Result 型との一貫性を優先した規則です。

Unit 値を返すという意味論は、機械語で戻り値のデータを保存・転送することを要求しません。意味上の型と、情報量ゼロの値に対する ABI・最適化上の表現は区別します。

## 引数ラベル

全ての関数呼び出しは、各引数に**ラベル（= 引数名）が必須**です。関数・メソッド・関連関数だけでなく、**クロージャの呼び出しも同様**です。ラベルはパラメータ名と一致し、宣言順に並べます。

**一つのシグネチャ内のラベルは一意**でなければなりません。通常の関数・メソッド・関連関数・factory・trait要求・クロージャ・関数型に共通で、重複はコンパイルエラーです。`fn(value: I64, value: I64) -> ()`のような関数型も拒否します。ラベルを抑制した位置や関数型の裸の型位置はラベルを持たず、互いの重複として数えません。ラベルの一意性と、実際の引数束縛名の一意性は別の条件です。

```plew
fn greet(name: String, greeting: String) -> String {
    return "{greeting}, {name}"
}

greet(name: "Alice", greeting: "Hello")  // ラベル必須・宣言順
```

引数を持たない呼び出しにはラベルはありません（`makeCounter()` など）。クロージャ呼び出しでもラベルが必要なため、**関数型はラベルを保持します**（Swift と異なり、型からラベルは落ちません）。

### ラベルの抑制（`~:`）

ラベルが冗長・無意味な引数（`print` の本文、`min`/`swap` のような位置が本質の引数、メソッドの第一引数など）には、**`~:` を使ってその引数のラベルを抑制**できます。`name~: Type` と書くと、`name` は**本体での束縛名としてだけ使われ、呼び出し側のラベルにはなりません**（＝位置で渡す）。

```plew
fn print(text~: String, terminator: String = "\n") { … }
print("Hello", terminator: "")          // text のラベルは無い・terminator は付く

fn insert(value~: String, index: U64) { … }
insert("x", index: 1)

fn min(a~: I32, b~: I32) -> I32 { … }
min(p, q)                                 // 全引数が無ラベル
```

- **マーカーは `~:` のみ**。`~` は Plew では単項 `BitNot` 専用（二項では使わない）ので、`name` の直後・`:` の直前に現れる `~` は**必ずラベル抑制**を意味し、式と曖昧になりません。
- **既定は常にラベル付き**です。`~:` を**明示的に付けた引数だけ**が無ラベルになります（1 引数だからといって自動では省略されません ── `delay(seconds: 3)` のようにラベルが本質的な 1 引数関数を壊さないため）。
- **ラベル付きと無ラベルは自由に混在**できます（`insert(value~:, index:)`）。順序は常に宣言順に従います。
- **リネームはありません**：ラベルは「引数名そのもの」か「`~:` で無し」の 2 状態だけで、Swift の「外部ラベル ≠ 内部名」（`fn move(to destination: …)`）のような第 3 状態は持ちません。命名を 1 つに保ち、シグネチャを単純にするためです。
- **`factory` では `~:` を使えません**。生成は JSX（`<Type label=… />`）でラベル付きであることが Plew の生成可視性の根幹なので、ファクトリ引数のラベルは抑制できません（[構造体と列挙型](../02-type-system/05-structs-enums.md) のインスタンス生成を参照）。通常の関数・メソッドのみが対象です。

### 引数名とラベルの指針（規約）

`~:` は機構です。ここでは **いつラベルを付け／いつ省略するか**、そして **引数をどう名付けるか** の規約を定めます。これは強制ではなく、Plew コードを書くときの一貫した指針です。

**前提**：Plew はリネーム（外部ラベル ≠ 内部名）を持たないので、**パラメータ名は「呼び出し側のラベル」と「本体のローカル変数」を兼ねます**。だから名前は両方の役で読めなければなりません。ラベルは「呼び出し側で、その値が何かを明らかにする」ためにあり、それが無情報なときだけ `~:` で省略します。

**名付け**

- **値を表す名詞で名付ける。一文字・暗号名は使わない**（`c`/`e`/`n`/`st` は不可 ── `comp`/`expr`/`count`/`state`）。Go の「自明だから短く」は **Plew のパラメータには適用しません**（明示こそ強制ラベルの目的）。短くしたいなら `~:` で **省略**するのであって、略語にはしません。
- **名前は名詞。前置詞をラベルにしない**（`to`/`at`/`only`/`in`/`by`）。名前は本体ローカルも兼ねるので、変数として意味を成す語でなければなりません。前置詞は英語ラベルとしては読めても、ローカルとしては無意味です ── 名詞を採ります。
  - `push(value: A, index: I64)` ○ ／ `push(value: A, to: I64)` ✗（`to` は本体で意味を成さない）

**ラベルが冗長になるとき（→ `~:` で省略、または主語ならメソッドのレシーバに）**

ラベルは「呼び出し側がまだ知らない役割」を伝えるときだけ情報を持ちます。`(操作名) +（引数の型）+（区別すべき兄弟引数の不在）` で役割が既に決まるなら、ラベルは冗長です。冗長になる発生源は 3 つ：

1. **主語（操作が作用する対象）** — 理想は **メソッドのレシーバ**にして引数自体を消す（`a.show()`）。レシーバにできない場合（全体に通すコンテキスト・`print` のような ambient／legacy）**だけ** `~:` で省略する（`comp~:`／`text~:`）。
2. **直接目的語（動詞が作用する対象）** — `~:` で省略する。**サイン＝その引数の自然な名前が `value`/`item`/`element`/`x` のように空っぽになる**（役割を名前でなく動詞が運んでいるから）。「どこに/どうやって」を指定する付加部（`index`/`key`）はラベルを残す。例：`push(value~: T, index: I64)` → `push(a, index: 5)`。
3. **型同名エコー** — `fn f(account: Account)`（呼び出し `f(account: account)`）は、目の前の型 `Account` を言い直しているだけ。`~:` で省略する（`f(account~: Account)` → `f(myAccount)`）。

**共通の前提**：同型・近接の兄弟引数がいるときは **ラベルを残すのが基本**です。冗長性の解消よりも **曖昧性の回避が優先**で、`transfer(source: Account, destination: Account)`・`merge(base: Config, patch: Config)` のように役割ノウン（金の向き・どちらが土台か）を残せば、`transfer(a, b)` で起きるスワップの silent bug を読みで捕まえられます。

**例外（省略のサイン）**：ラベルが `left`/`right`/`lhs`/`rhs`/`first`/`second`/`a`/`b` のような **位置名**に堕ちているときだけは省略します。位置名は **位置そのものの別名**で位置以上の情報を持たず（`merge(a, b)` の時点で第1が「left」なのは自明・非可換の `sub(a, b)` が `a - b` なのも位置が運び `lhs:`/`rhs:` は教えない）、**スワップを読みで捕まえる仕事をしていない**からです。役割ノウンが見つからず位置名に手が伸びるのは **両オペランドが対等なピア＝役割の非対称が無い**サイン＝上記②（サインが空の直接目的語）が2つ並んだだけなので、②どおり省略します。

**注意**：

- 省略しても **パラメータ名はきちんと付けます** ── `comp~:` であって `c~:` ではありません。`~:` が隠すのはラベルであって、本体での名前の必要性ではありません。
- `factory` は `~:` 不可（上記）。直接目的語に当たる引数でも、ファクトリでは **最良の名詞をラベルに**します。

## デフォルト引数

trait本体の要求宣言には既定値を指定できません。実装側のデフォルト引数で呼び出せる形はtrait要求を満たせます。通常呼び出し・generic経由・`via`とも、選択された実装の既定値を使用します。詳細は[要求とデフォルト引数](../02-type-system/08-traits.md#要求とデフォルト引数)。

引数に `= 式` を付けると、その引数は呼び出しで省略できます。

```plew
fn greet(name: String, greeting: String = "Hello", loud: Bool = false) -> String { ... }

greet(name: "Alice")                   // greeting="Hello", loud=false
greet(name: "Alice", greeting: "Hi")   // loud=false
greet(name: "Alice", loud: true)       // greeting="Hello"（途中だけ省略）
```

- **評価は呼び出しごと**です。引数を省略した呼び出しのたびにデフォルト式を新しく評価します（定義時に一度だけ評価して共有する Python 流ではありません）。よって `items: Array[I32] = []` は呼び出しのたびに**新しい空配列**になり、ある呼び出しの破壊的変更が次の呼び出しへ漏れません（値意味論＋毎回評価の帰結＝Python の `def f(x=[])` の罠を踏まない）。`now()` のような副作用や確保を含む式も毎回実行されます（コンパイル時定数に限りません）。
- **評価スコープは関数を定義したモジュール**です（呼び出し側ではありません）。デフォルト式はシグネチャの一部なので、呼び出し側から見えない非公開の名前も参照できます。「省略＝呼び出し側にデフォルト式を貼り付ける」という解釈ではありません。
- **明示引数を先に、既定値を後に評価します**。明示された引数式を記述順にそれぞれ1回評価し、その後、省略された引数のデフォルト式をパラメータ宣言順にそれぞれ1回評価してから本体へ入ります。通常呼び出し・trait経由・`via`で共通です。式を明示引数から既定値へ移すと評価順が変わり得ます。コンパイラは副作用・寿命・panic等の観測挙動を変えない範囲でのみ最適化できます。
- **デフォルト式は suspend できません**。`await` を含む式は不可で、デフォルト式は同期的に値を作る必要があります。`async fn` を呼んで `Promise[T]` を値として作ることはできますが、その場で `await` して呼び出しを暗黙の中断点にすることはできません。
- **各デフォルト式は独立した完全式**です。正常に評価を終えたとき、引数となる結果値を呼び出し側へ渡し、式の内部でだけ使った一時値を[完全式の破棄規則](03-values.md#deinit)に従って破棄してから、次のパラメータの評価へ進みます。最後のパラメータなら、その破棄後に呼び出し先の本体へ入ります。**結果値そのものをこの時点で破棄するわけではありません**。結果値は通常の引数と同じ所有権・借用規則に従い、たとえば一時的な `unique` 値を `borrow` 引数へ渡した場合は、対象の呼び出しが完了するまで所有者を保持し、外側の式へ戻る前にその保持を終えます。明示引数にも同じ規則を適用します。戻り値・保存先への所有権移転や別の共有所有者による保持は継続します。
- **デフォルト式は他の引数も `self` も参照できません**。デフォルトはシグネチャ単体で評価できる自己完結な値であるべきで、他引数の値への依存を持ち込まないためです（`fn f(a: I32, b: I32 = a + 1)` や メソッドの `= self.count` は不可）。既定に使いたい値はモジュールのトップレベル定義や型の `assoc` 値／関数で与えます。`self` 由来の既定が要るときはオーバーロードに分けます。
- **省略できる引数は末尾に限りません**。ラベルが位置を曖昧さなく指すため、`greet(name:, loud:)` のように途中のデフォルト引数だけを省く呼び出しも一意です。省略する引数の組み合わせは自由で、残りの引数は宣言順にラベル付きで並べます。
- **`inout` 引数はデフォルトを持てません**（書き戻し先の場所が必要で、値であるデフォルトとは相容れないため）。

たとえば `Resource` が `unique` 型で、`inspect(item: borrow Resource) -> Bool` が資源を借りて判定する場合：

```plew
fn consume(flag: Bool = inspect(item: <Resource />)) { ... }
consume()
```

評価順は「`Resource` の生成 → `inspect` → 一時的な `Resource` の `deinit` → `consume` 本体」です。結果の `Bool` だけが呼び出し先へ渡ります。一方、`item: borrow Resource = <Resource />` なら、`Resource` 自体が結果値なので、本体での借用が終わる前に破棄されることはありません。いずれも正常評価時の規則であり、panic／プロセス終了での破棄保証は通常の規則と同じです。

### オーバーロードとの関係

デフォルト引数を持つ関数は、**省略した引数の組み合わせごとに呼び出しセレクタ（名前＋ラベル列）を増やします**。例えば `fn f(a: I32 = 0, b: I32)` はセレクタ `f(a:b:)` と `f(b:)` の両方で呼べます。

これらの派生セレクタは通常のオーバーロード集合に加わり、既存の解決規則（通常の型構造による区別と、採用済みの能力条件付き候補群 → [メソッドと impl](../02-type-system/07-methods-impl.md)）に従います。能力別候補群も、default省略後の呼び出し形で全域性・一意性・適応後の共通契約を満たす必要があります。**別途宣言した関数のセレクタと重なり、通常の型区別または許された能力条件でも一意に決まらなければコンパイルエラー**です（例：上の `f` に加えて同じ型の `fn f(b: I32)` を宣言すると `f(b:)` が二重）。「一意に定まらなければエラー」という Plew の方針どおりです。

通常の型区別は、同じ宣言衝突領域・派生セレクタの各宣言対について、**省略後に残る引数位置**で判定します。元の引数列の区別位置が消えた場合、その位置は使えません。型引数の個数・使用位置の一致を別途要求せず、宣言が有効でも各呼び出しが曖昧なら拒否します。

派生セレクタは**呼び出し面の名前**であって、第一級の関数値ではありません。`val g = f(b:)` のような selector の値化は v1 では持ちません。省略済み default を持つ関数値が必要なら、クロージャで明示的に包み、そのクロージャが呼ばれるたびに default 式を評価します。

```plew
fn f(a: I32 = next(), b: I32) -> I32 { ... }

val g = fn(b: I32) -> I32 { return f(b: b) }  // 呼び出しごとに next() を評価
```

## 無名関数（クロージャ）

名前を持たない関数リテラルを `fn` で記述します。第一級の値として、変数への代入・引数渡し・戻り値にできます。キャプチャや escape の意味論は **Swift のクロージャと同じ**です。

```plew
// fn(引数) -> 戻り値型 { 本体 }
val add = fn(a: I32, b: I32) -> I32 {
    return a + b
}
val sum = add(a: 1, b: 2)  // 3
```

関数型は `fn(ラベル: 引数型, ...) -> 戻り値型` で表します（ラベルを含みます）。**無ラベル位置は型を裸で書きます**（型に内部名は要らないため、宣言の `name~:` に対応する型表記は `~:` ではなく裸の型）。ラベルは camelCase・型は PascalCase なので、`fn(value: String)`（ラベル付き）と `fn(String)`（無ラベル位置）は曖昧になりません。

```plew
fn apply(f: fn(n: I32) -> I32, x: I32) -> I32 {
    return f(n: x)
}

val doubled = apply(f: fn(n: I32) -> I32 { return n * 2 }, x: 21)  // 42

// 無ラベル位置を含む関数型
val printer: fn(String, terminator: String) -> () = …   // 第 1 引数は無ラベル位置
```

### ラベルは型の一部（厳密な同一性・暗黙変換なし）

ラベルは関数型の**同一性の一部**です。**ラベル違いの関数型の間にサブタイプ関係も暗黙変換もありません** ── 引数型・戻り値型が同じでもラベルが違えば**別の型**で、代入・受け渡しは型エラーになります。

```plew
val doubleValue = fn(value: I32) -> I32 { return value * 2 }   // 型: fn(value: I32) -> I32

fn mapEach(self: Array[I32], transform: fn(element: I32) -> I32) -> Array[I32] { … }

numbers.mapEach(transform: doubleValue)   // ❌ 型エラー: fn(value:) は fn(element:) ではない
```

これは Swift が初期に持ち（[SE-0111](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0111-remove-arg-label-type-significance.md) で撤廃した）「ラベル付き関数型の暗黙変換」を**意図的に持たない**設計です。Swift の混乱の主因は (a) ラベルによる並べ替えと (b) ラベル違いの暗黙サブタイプ変換でしたが、Plew は**引数順を固定**し**暗黙変換を持たない**ので、ラベルを型に残したまま健全でいられます。

- **クロージャリテラルの引数名はそのままラベル**で、期待される型のラベルと**順序込みで完全一致**しなければコンパイルエラーです。**ラベル多相（文脈のラベルを黙って採用する）はありません**。

  ```plew
  // f は fn(x: I32, y: I32) -> () を期待
  fn f(handler: fn(x: I32, y: I32) -> ()) { … }

  f(handler: fn(x: I32, y: I32) { print("{x}, {y}") })   // OK：ラベル一致
  f(handler: fn(y: I32, x: I32) { print("{x}, {y}") })   // ❌ 型エラー：(y:, x:) ≠ (x:, y:)
  ```

  ラベルが型に書いてあるのに位置で黙って束縛される ── という取り違え（書いたラベルと中身の食い違い）は起こりません。不一致は常にエラーです。**無ラベル位置（型側が裸の型）にはクロージャ側も `~:` で合わせます**：期待型 `fn(String, index: I32) -> ()` には `fn(s~: String, index: I32) { … }`（`s` は本体束縛名）。ラベル付き位置に無ラベルのクロージャ、またはその逆も、別型なので型エラーです。

- **ラベル違いの関数を繋ぐときは、明示的にクロージャで包みます**（暗黙変換が無いので、適応は常に可視）。

  ```plew
  numbers.mapEach(transform: fn(element: I32) -> I32 { return double(value: element) })
  ```

  値は同一でラベルだけ付け替える操作（ゼロコストの relabel キャスト）は持ちません ── 必要になることが稀なため。将来 `as` による relabel を additive に足すことはできます（許容を増やすだけで既存コードを壊さない）。

### 型推論

関数型が文脈から判明している場合、引数・戻り値の**型注釈**を省略できます（Swift と同様）。**ラベル（＝引数名）は推論で埋まらず**、常に書きます ── 上記のとおりラベルは型の一部だからです。

```plew
val f: fn(n: I32) -> I32 = fn(n) { return n * 2 }   // n: I32 の「: I32」は推論。名前 n はラベルとして一致が要る
```

### 発散するクロージャと関数型

`diverge fn(引数) { 本体 }`で発散する無名関数を作ります。型は`diverge fn(ラベル: 型, ...)`です。戻り型は書きません。無ラベル位置の型は通常の関数型と同じく裸の型で表します。

```plew
val stop: diverge fn() = diverge fn() { panic("stop") }
val copy = stop
val wrapped = fn() -> I64 { stop() }
stop() // 呼び出しが発散する。後続に処理を書けない
```

生成・保存・コピー・引数渡し・返却は通常の値操作であり、それ自体は発散しません。`fn() -> diverge fn()`は発散する関数値を正常に返す関数です。呼び出しの完了契約は、呼び出される最外側の関数型から判断します。

通常関数型と発散関数型の間に暗黙変換はありません。通常fnの本体が常にpanicしても、本体解析や期待型によってdivergeへ昇格しません。必要なら上のwrappedのように通常の関数で明示的に包みます。引数型の推論は通常どおり行えますが、diverge指定そのものを推論で補いません。

関数型の同一性には完了契約も含みます。引数として受ける関数型の違いは、通常の具体引数型によるoverload規則に従います。宣言自身のdiverge有無だけでoverloadできない規則とは別です。genericのTには`diverge fn()`という関数値型を入れられますが、`fn() -> T`のTへ発散結果を入れて適合させることはできません。

本体の検査は名前付きdiverge fnと共通です。キャプチャ・escape・unique制限・借用・排他の規則は通常のクロージャと同じであり、正常に戻らないことを理由に免除しません。async/spawnとの併用禁止、C callbackの適格性・ABIの規則は、この拡張で解除しません。

### sendable クロージャ

別スレッドへ安全に送れる関数値は、型とリテラルの両方で **`sendable fn`** と明示します。

```plew
val work: sendable fn(input: Data) -> Report = sendable fn(input: Data) -> Report {
    return analyze(input: input)
}
```

通常の `fn` は、キャプチャを解析すれば安全だと分かる場合でも暗黙に sendable にはなりません。Plew の「意味は唱えた通り」に従い、sendable 保証を得るにはリテラルの宣言地点で `sendable fn` と書きます。期待型が `sendable fn` でも通常の `fn` リテラルを暗黙に昇格しません。

```plew
fn dispatch(task~: sendable fn()) { /* 別スレッドへ送る */ }

dispatch(sendable fn() { calculate() })  // OK
dispatch(fn() { calculate() })           // エラー：fn は暗黙に sendable にならない
```

`sendable fn(...) -> R` から同じシグネチャの `fn(...) -> R` への変換は、保証を捨てるだけなので暗黙に許可します。逆方向は許可しません。

```plew
val transferable = sendable fn() { calculate() }
val ordinary: fn() = transferable                 // OK：sendable 保証を消去

val unknown = fn() { calculate() }
val rejected: sendable fn() = unknown             // エラー：保証を後から獲得できない
```

`sendable diverge fn(...)`を型・リテラルの両方で許可します。修飾順は`sendable diverge fn`です。引数と発散契約を保ったままsendable保証だけを消して`diverge fn(...)`へ変換できます。通常の`fn(...)`へ発散契約を消す変換はできません。逆方向のsendable保証獲得も暗黙には行いません。

`sendable fn`と`sendable diverge fn`はキャプチャ環境もsendableでなければなりません。

- キャプチャなしは sendable。
- sendable な `val` は**値としてコピー**して不変スナップショットをキャプチャできる。
- `mut val` は参照キャプチャ用の可変ストレージを共有するため、読み取りだけでもキャプチャできない。
- `Ref`、nonsendable 値、`borrow`／`inout` はキャプチャできない。
- `unique` 値は通常のクロージャと同じく当面キャプチャ不可（将来 move capture を追加する余地はある）。

```plew
val factor = 2
val scale = sendable fn(value: I64) -> I64 { return value * factor } // factor のスナップショット

mut val count = 0
val increment = sendable fn() { count += 1 }
// エラー：sendable fn は mut val `count` を参照キャプチャできない

val state = <Ref value=0I64 />
val read = sendable fn() -> I64 { return state.* }
// エラー：sendable fn は nonsendable な `state` をキャプチャできない
```

関数型をフィールドに持つ型にも通常の構造的判定が働きます。`fn()` は sendable 保証を持たないため、それをフィールドに持つ struct は nonsendable です。`sendable fn()` フィールドなら、ほかのフィールドも sendable である限り外側も sendable です。

```plew
struct Button {
    val onClick: fn()                 // Button は nonsendable
}

struct Job {
    val run: sendable fn()            // 他フィールドも sendable なら Job も sendable
}
```

**名前付き関数は第一級の値ではありません。** 名前だけを `fn(...)` / `sendable fn(...)` 型の変数へ代入したり、関数値として引数へ渡したりはできず、値として存在する関数は明示的なクロージャリテラルだけです。名前付き関数を関数値から呼びたい場合は `fn(...) { foo(...) }` または `sendable fn(...) { foo(...) }` と明示的に包みます。したがって名前付き関数宣言へ `sendable` や `concurrent` の修飾は付けません。

コンパイラは各名前付き関数を解析するときに、可変／nonsendable なトップレベル状態への到達、引数・戻り値の sendability、呼び先、暗黙実行を含む effect summary を内部表現へ記録します。関数本体の解析を spawn から到達するまで遅らせるのではなく、`spawn` 本体または `sendable fn` から名前付き関数呼び出しへ到達したときに保存済み summary を推移的に照合します。`sendable fn` は将来どの実スレッドへ送られても成立する型保証なので、**リテラルの宣言地点自体が検査 root** です。実際に spawn へ渡された時点まで検査を遅らせません。

```plew
mut val requestCount = 0

fn incrementRequestCount() {
    requestCount += 1
}

spawn {
    incrementRequestCount()
    // エラー：呼び先がトップレベル変数 requestCount へ到達する
}
```

可変／nonsendable なトップレベル/`assoc` 値へ到達せず、境界を越えた引数と戻り値が sendable である名前付き関数は `spawn` から普通に呼べます。sendable な不変トップレベル/`assoc val` の読み取りは許されます。spawn スレッド内で新しく作り、そのスレッド内だけで使う `Ref` なども構いません。関数宣言ごとに日常的な修飾を要求するのではなく、明示された `spawn` と `sendable fn` 宣言を根として whole-program の実行依存を検査します。エラーは `spawn` なら境界側の呼び出し位置、`sendable fn` ならリテラルの宣言地点に出し、そこから禁止された値までの関数列を併記します（→ [spawn からのトップレベルアクセス](../04-execution/14-concurrency.md#spawn-からのトップレベルアクセス)）。

`sendable fn` から不変トップレベル/`assoc val` を読む場合も、`spawn` と同じトップレベルアクセス規則を使います。これはクロージャの環境キャプチャではなく、プロセス寿命が保証された共有不変ストレージへの直接参照なので、unique な不変トップレベル値でも非消費アクセスだけなら許されます。

**v1 実装境界**：`sendable fn` 型の字面は型注釈・シグネチャ・フィールド型に保持しますが、`sendable fn { ... }` リテラルは capture/effect summary と構造的 sendability query が入るまで受理しません。通常 `fn` から `sendable fn` への暗黙昇格、通常 concrete から `any sendable P` への注入、`spawn { ... }` / `spawn fn` も同じ理由で reject します。これは保証を後から作ったことにしないための fail-closed 境界で、mid-ir/effect 段で上記の検査が実装されたら受理範囲を仕様どおり広げます。

### 環境のキャプチャ

クロージャは外側のスコープの変数を**参照でキャプチャ**します（Swift と同じ）。`mut val` をキャプチャした閉包は、その変数を外側のスコープと**共有**します ── 閉包内の変更は外からも見え、呼び出しをまたいで保持されます。

```plew
fn f() {
    mut val x = 1
    val h = fn() { x += 1 }   // x を参照でキャプチャ（h は val 束縛だが x は書き換えられる）
    h()
    print("{x}")              // 2
}
```

- **閉包がスコープの外へ脱出**（返す・格納する）しても、キャプチャした変数は閉包が生きている間存続します。だから状態を持つ閉包に `MutableRef` は要りません。これはクロージャ環境のレキシカルな共有可変であり、`MutableRef` のように独立した共有可変オブジェクトを明示構築する機構とは別です：

  ```plew
  fn makeCounter() -> fn() -> I32 {
      mut val n = 0
      return fn() -> I32 {
          n += 1
          return n
      }
  }

  val counter = makeCounter()
  counter()  // 1
  counter()  // 2
  ```

- `val`（不変束縛）のキャプチャは読み取り専用。書き換え可能なのは `mut val` のキャプチャだけです。
- **単一スレッドだからデータ競合は起きない**：このイベントループモデルでは共有された可変変数へのスレッド間データ競合は起きず、論理的なインタリーブ（再入）だけです（JS と同じ）。ただし [`inout` の memory exclusivity](03-values.md#呼び出し中の同時アクセス防止) は別規則です。`inout` 中に同じ storage を closure capture 経由で読む／書く形は、単一スレッドでも排他違反として拒否または runtime panic になります。
- **`sendable fn` と `spawn` だけが例外**：スレッド境界を越える暗黙コピーのキャプチャは、v1 では**コピー可能かつ sendable な不変の `val` 束縛**に限られます。`sendable fn` は上記のとおり宣言地点で検査し、`mut val` を参照キャプチャした通常の `fn` は nonsendable です。ベア `spawn { }` はそれ自体が明示的なスレッド境界ですが、`mut val` の直接キャプチャは読み取りだけでも拒否します。可変値のスナップショットが必要なら、外側で `val snapshot = mutableValue` と明示的にコピーします（`unique`/`Ref`/`MutableRef`/`borrow`/`inout` の直接キャプチャは不可。`FrozenRef[T]` / `MutexRef[T]` は、その型がsendableなら不変束縛からキャプチャできる）→ [非同期処理とメモリ管理](../04-execution/14-concurrency.md)。
- **`unique` 値はキャプチャできない**（閉包へ move する構文は当面なし）。
- 共有参照を使う動機はクロージャ環境の状態ではなく、[`unique`](03-values.md#uniqueコピー不可型) 値を複数箇所で共有して取り回したいときや、意図した**循環参照**を作るときなど、独立した保有者の間でヒープ上の同一性を共有したい場合です（→ [Ref / MutableRef / WeakRef](03-values.md#ref--mutableref--weakref共有参照)）。閉包が保持する共有参照で循環ができ得る構造は [`WeakRef` / `WeakRef[MutableRef[T]]`](03-values.md#ref--mutableref--weakref共有参照) で断ち切ります。
