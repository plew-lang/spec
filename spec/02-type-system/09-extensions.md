# 拡張システム

Plew の特徴的な機能として、値に対して動的に拡張を適用できるシステムがあります。拡張は値自体を変更するのではなく、その値の型に対して一時的に機能を追加する仕組みです。

## 拡張で追加できる機能

拡張では以下の要素を追加できます：

- **メソッド** - インスタンスメソッドや可変メソッド
- **関連値** - 関連定数や関連変数（`assoc val`）
- **型エイリアス** - 型の別名定義
- **factory** - 新しいインスタンス生成（factory）
- **viaフィールドエイリアス** - 既存フィールドの別名

`impl` の**主語は型でもトレイトでもよい**：`impl Type { … }` は型に、`impl Trait { … }` はそのトレイトの全準拠型に（提供メソッド）、`impl B as A { … }` はトレイト `B` の全準拠型を別トレイト `A` へ準拠させる（トレイト間準拠）。**ベアに書けるのは surface が増える主語の所有モジュールだけ**です。`pub impl Trait` は trait owner が公開提供メソッドを載せ、修飾なし `impl Trait` は trait owner module 内 helper になります。`impl B as A` は主語トレイト `B` owner だけがベアに書け、`A` owner であるだけでは不可です（型の `impl Type as Trait` が型 owner だけに許されるのと同じ主語所有者コヒーレンス・→ [トレイト](08-traits.md)）。拡張内の `impl Trait`／`impl B as A` は**主語所有者でない側が足す追加分**で、`#Ext` で opt-in します。1 つの拡張に複数の `impl` を束ねられ（型・トレイト混在可）、**拡張の名前からは中身を推定できません**（後述の à la carte 適用）。

## 拡張の定義と使用

```plew
struct Person {
    val name: String
    val age: I32
}

extension GreetingExtension {
    impl Person {
        // メソッドの追加
        fn greet() -> String {
            return "Hello, I'm {self.name}"
        }
        
        // 関連値の追加
        assoc val defaultGreeting: String = "Hi there!"
        
        // 型エイリアスの追加
        type NameType = String
    }
}

extension FormalExtension {
    impl Person {
        fn greet() -> String {  // 同名メソッドでも拡張が違えばOK
            return "Good day, my name is {self.name}"
        }

        fn introduce() -> String {
            return "Allow me to introduce myself: {self.name}"
        }
        
        // factory の追加（→ <Person.formalPerson name=… />）
        factory formalPerson(name: String) {
            return <Person name=name age=0 />
        }
    }
}

// トレイト実装の追加例
extension MathExtension {
    impl Person as Add[Person] {
        type Output = Person
        
        assoc fn add(lhs~: Person, rhs~: Person) -> Person {
            return <Person name="{lhs.name} & {rhs.name}" age=(lhs.age + rhs.age) />
        }
    }
    
    // 複数の型を同一拡張内で拡張可能
    impl String {
        fn shout() -> String {
            return "{self}!"
        }
    }
}

fn example() {
    val person = <Person name="Alice" age=25 />

    // 拡張を明示的に適用してメソッド呼び出し
    val greeting1 = person#GreetingExtension.greet()
    val greeting2 = person#FormalExtension.greet()
    
    // 関連値へのアクセス
    val default = Person#GreetingExtension.defaultGreeting
    
    // 拡張でトレイト実装を追加した場合の演算子使用
    val combined = person#MathExtension + <Person name="Bob" age=30 />
    
    // 拡張なしではメソッド呼び出し不可
    person.greet()  // エラー: greet メソッドは定義されていない
}
```

## 拡張名とメンバの公開

extension名の公開も[通常の宣言の公開規則](../04-execution/15-modules.md#公開と再公開)に従います。`pub extension Name { … }` は名前をモジュール外へ公開し、修飾なしの `extension Name { … }` は定義モジュール内だけで利用可能です。

内部の `impl` は独立して公開を指定します。`pub impl` のメンバは外部利用の対象となり、修飾なしの `impl` のメンバは定義モジュール内に留まります。extension名を公開しても内部implを公開したことにはならず、内部の `pub impl` もextension名を公開しません。

| extension宣言 | 内部impl | モジュール外からの利用 |
|---|---|---|
| `pub extension` | `pub impl` | extension名と対象型に到達でき、通常の適用条件を満たせば利用可能 |
| `pub extension` | `impl` | 名前は取り込めるが、このimplのメンバは非公開 |
| `extension` | `pub impl` | 宣言は有効。ただしextension名を外部から取り込めない |
| `extension` | `impl` | 定義モジュール内だけで利用可能 |

非公開extension内の `pub impl` はエラーにしません。これは[非公開型の公開メンバ](05-structs-enums.md#メンバの可視性)と同じ公開範囲の組合せであり、外部到達を与えないだけです。

```plew
// この例ではPersonをpubで公開し、利用側から到達可能とする
// extensionはPersonの定義モジュールに置く
pub extension Display {
    pub impl Person {
        fn displayName() -> String { return self.name }
    }
    impl Person {
        fn localName() -> String { return self.name }
    }
}

extension InternalDisplay {
    pub impl Person {
        fn displayName() -> String { return self.name }
    }
} // 有効。ただしInternalDisplayを他モジュールからuseすることはできない
```

外部から `person#Display.displayName()` を使うには、通常の `use` で公開extension名を束縛する必要があります。`person#Display.localName()` は別モジュールからは呼べません。選択use・名前空間・別名・`pub use` による再公開でも、この二つの公開指定は変わりません。再公開は元のextension宣言identityを保ち、内部メンバを追加公開しません。パッケージ外への到達には、さらに[ルート公開面と公開API閉包性](../04-execution/15-modules.md#公開面と外部到達)の通常規則を適用します。

## 拡張の制約

拡張名は、型名・トレイト名・関数名・変数名・useによる名前空間名と同じモジュールスコープの名前衝突規則に従います（[同一スコープの名前衝突](../04-execution/15-modules.md#同一スコープの名前衝突)）。同名のtraitとextensionを併存させ、receiverへの適用可能性や引数の形で選び分けることはできません。以下の同名メソッドの規則は、メソッド源の名前自体の衝突を許すものではありません。

### 同名メソッドと `#Ext` による曖昧化

拡張は**対象型の既存メソッドと同名のメソッドを定義できます**（旧仕様の「同名禁止」は撤廃）。これは引数ベースのオーバーロードではなく、`#Ext` による明示的なシャドーイングです。

- **ベア `value.foo()` は常に型自身（無名 impl）の `foo`** に解決される。拡張のメソッドはベア解決に参加しない。
- **`value#Ext.foo()` は `Ext` の `foo`**。`#Ext` ビューでは拡張側が同名の型メンバをシャドーする（明示適用したから拡張が優先）。
- 複数拡張を同時適用して同名が衝突する場合はコンパイルエラー。ただし候補が異なるトレイト由来なら `#Trait` で選べる（後述「拡張の型システム統合」）。

外部型を自分のトレイトに準拠させる際、トレイトの要求名が型の既存メソッドと衝突しても（シグネチャ不一致で `via` 束縛できなくても）拡張内で定義でき、`#Ext` で区別できます ── これを禁止すると当該準拠が不可能になるため、同名追加を許容します。トレイト準拠は `via` で実体メンバに束ねます（[トレイト準拠と via](08-traits.md) 参照）。拡張の impl からのアクセスも定義モジュールで判定します。同じモジュールの型なら非公開メンバも見え、別モジュールの型なら `pub` / `pub(get)` の範囲だけを利用できます（→ [メンバの可視性](05-structs-enums.md#メンバの可視性)）。

```plew
struct MyStruct {}

impl MyStruct {
    fn process() -> I32 { return 1 }           // 型自身のメソッド
}

extension Alt {
    impl MyStruct {
        fn process() -> String { return "x" }  // OK: 同名でも #Ext で区別
    }
}

val a = value.process()       // 型自身（-> I32）
val b = value#Alt.process()   // Alt のもの（-> String）
```

### 同一拡張内の解決不能な衝突はエラー

同一 `extension` の中でも、`#Ext` を開いた後に**呼び出し側が一意に選べない**候補だけを定義時点で reject します。通常のオーバーロード規則で区別できるメソッド群は共存できます。さらに、同じセレクタ・同じ呼び出し形でも、異なるトレイト由来なら `#Trait` で選べるので併存できます。これはベア表面で別トレイト由来の提供メソッドを併存させる規則と同じです。

```plew
extension DebugExtra {
    impl User {
        fn debug() -> String { return "a" }
    }

    impl User {
        fn debug() -> String { return "b" }   // エラー: User#DebugExtra.debug が一意でない
    }
}
```

```plew
trait A {}
pub impl A { fn same() -> String { return "bare A" } }
trait B {}
pub impl B { fn same() -> String { return "bare B" } }

struct S {}
pub impl S as A {}
pub impl S as B {}

extension E {
    pub impl A { fn same() -> String { return "E / A" } }
    pub impl B { fn same() -> String { return "E / B" } }
}

val s: S = /* ... */
s.same()        // エラー: ベア A / B が曖昧
s#A.same()      // "bare A"
s#B.same()      // "bare B"
s#E.same()      // エラー: E が加えた A / B が曖昧
s#E#A.same()    // "E / A"
s#A#E.same()    // "E / A"（#E#A と同じ）
s#E#B.same()    // "E / B"
```

一方、同一拡張内の同じ subject に対する同じ trait conformance は重複できません。trait が型引数を持つ場合、重複判定のキーは subject 型・target trait・明示された trait 型引数を正規化したものです。異なる型引数を持つ多重 conformance は、trait 側がそれを許す限り別 conformance として扱います。関連型は conformance が決める出力なので、同じ subject・同じ trait 型引数で関連型だけが違う impl は別 conformance ではなく重複です。

```plew
extension ConvertExtra {
    impl Box as Convert[I64] { /* ... */ }
    impl Box as Convert[I64] { /* ... */ }       // エラー: 同じ conformance の重複
    impl Box as Convert[String] { /* ... */ }    // OK: 別の型引数
}
```

別々の拡張が同じ対象・同じメンバ・同じ conformance を追加することはできます。その場合は `value#A` / `value#B` のように呼び出し側が拡張の出どころを選びます。同じ conformance を与える二つの拡張を一つの項に同時に適用することはできません（[拡張による準拠の上書き](#拡張による準拠の上書き)）。一つの拡張が一つの項に同じ trait instance への候補を二つ与えることもエラーです（同節）。同一拡張内でも、候補が別トレイト由来なら `value#Ext#Trait` のように trait 出所を選べます。直接メンバ同士、または同じトレイト由来でなお重なる候補は、この追加の選択子でも区別できないため定義時エラーです。

### 拡張メソッド内の `self` の型

`extension Bar { impl Foo { … } }` の中では、`self` の型は **`Foo#Bar`**（対象型 + その拡張）です。本体は一度だけ型検査されるので `self` は固定型でなければならず、拡張 `Bar` が定義時に知っているのは **対象型 `Foo` と自分自身 `Bar` だけ**だからです。呼び出し側がさらに別の拡張を効かせていても（`v: Foo#Bar#A` で `v.m()` を呼ぶ）、`m` の本体内では `self` はあくまで `Foo#Bar` で、**呼び出し側の `#A` は本体からは見えません**（見えるとモジュラに型検査できなくなる）。

この帰結として、`#Bar` ビューでは拡張が元メソッドをシャドーするため：

```plew
impl Foo {
    fn m() {}                 // 元メソッド
}

extension Bar {
    impl Foo {
        fn m() {              // self: Foo#Bar
            self.m()          // ← 拡張メソッドの再帰（#Bar ビューで Bar が元を隠す）
            self#!Bar.m()     // ← 元メソッド（#!Bar で Foo に戻す。"super" 相当）
            // self#A.foo()   // ← 別拡張 A の再利用は #A を明示スタック
        }
    }
}
```

- **`self.m()` は再帰**であって「元メソッド呼び出し」ではない。元（シャドーされた本体）へ到達する唯一の経路は **`self#!Bar.m()`**。
- これは主語が具体的な型の場合です。`self: Foo#Bar` は型パラメータを含まない具体的な項なので、`#!Bar` も別の拡張の `#A` も書けます。トレイトを主語とする拡張や、`impl[T] Box[T]` のように型パラメータを含む主語の本体では、`self` の拡張を外すことも足すこともできません（[型パラメータには拡張を付けない](#型パラメータには拡張を付けない)）。
- 可視性は**字句的**で `self` の型に依らない。対象型と同じ定義モジュールのコードなら非公開メンバも見え、別モジュールなら `pub` / `pub(get)` の範囲だけが見え、`self#!Bar` は解決先を変えるだけで可視性は広げない（`self#!Bar.m()` も元メンバの通常の可視性に従う）。

## 拡張の型システム統合

```plew
fn handleFormalPerson(person: Person#FormalExtension) {
    // 拡張適用済みの型として受け取り
    person.greet()      // OK: FormalExtension.greet
    person.introduce()  // OK: FormalExtension.introduce
}

fn convertExtensions(person: Person#GreetingExtension) {
    // 同名メソッドを持つ拡張を同時適用しようとするとコンパイルエラー
    // val conflicted: Person#GreetingExtension#FormalExtension  // エラー: greet メソッドが衝突

    // 拡張を外して別の拡張を適用
    val formalOnly = person#!GreetingExtension#FormalExtension
    formalOnly.greet()  // OK: FormalExtension.greet のみ

    // 拡張の付け替え
    val withGreeting = formalOnly#!FormalExtension#GreetingExtension
    withGreeting.greet()  // OK: GreetingExtension.greet
}
```

### 拡張ビューの変更は明示（暗黙キャストなし）

`A#P` は値の表現を変えない**ゼロコストのビュー**です（C 的には `A` と同一の構造体で、実行時フットプリントを持ちません）。`a#P.m()` は「`P` が `A` 用に定義したメソッド `m` を `a` を self に直接呼ぶ」に落ち、`#P` は「どのメソッド／witness を解決に使うか」を選ぶマーカにすぎません。

一方で**型検査の上では `A#P` は `A` の型細別**として扱い、ジェネリック引数にも流れ、**不変（invariant）に扱います**。帰結は次の 3 点です。

**ビューの変更は常に明示** ── `A`／`A#P`／`A#Q` の間に暗黙キャストはありません。別のビューが欲しければ呼び出し位置で `#`／`#!` を書きます。値が黙って効く拡張を変えることはありません（Plew が他でも暗黙変換を持たない方針の一貫）。

```plew
fn f(a: Person#FormalExtension) { a.introduce() }
val p = <Person name="Alice" age=25 />   // p: Person

f(p)                   // エラー：Person は Person#FormalExtension ではない
f(p#FormalExtension)   // OK：呼び出し位置で Formal ビューを明示
```

**コンテナには伝播しない（不変）** ── `Array[A]` と `Array[A#P]`、`Array[A#Ext1]` と `Array[A#Ext2]` は別の型で、暗黙キャストできません。スカラの再ビューは安全でも、コンテナは impl に依存する**内部不変条件**を抱えるためです。たとえば外部型 `A` に別のハッシュを与える `#Ext1`/`#Ext2` で `Set[A#Ext1]`（Ext1 のハッシュで配置済み）を `Set[A#Ext2]` として読めてしまうと、全ルックアップが空振りする**サイレントな論理バグ**になります。ジェネリクス一般と同じく不変に倒し、付け替えたいときは明示的に組み直します（`Set.from(…)` など）。なお[トレイト制約](08-traits.md)の充足のためにコンパイラが拡張を推論することもありません（`f(x#Ext)` と明示する＝[orphan rule](#外部型への実装は拡張でorphan-rule) の想定された使い方）。

**拡張違いはそのままオーバーロードになる** ── 暗黙キャストが無いので `A` と `A#P` は exact 一致で曖昧なく解決でき、`fn f(a: A)` と `fn f(a: A#P)` は別[オーバーロード](07-methods-impl.md#メソッドのオーバーロード)として共存します（呼び出し側が `#` の有無で選ぶ）。

## メソッド源の選択（`a#P`）

`#` は「**メソッド源の選択子**」です。`a#X.foo()` は「**X が提供する `foo`**」を呼びます ── X は**拡張**でも**トレイト**でもよく、どちらでも操作は同じ（"foo from X"）。**`#Ext`（拡張ビュー）も `#P`（トレイトビュー）も型レベルに現れます** ── `A#X` は[前節](#拡張ビューの変更は明示暗黙キャストなし)のゼロコストなビュー型（`A` の不変な型細別）で、ジェネリック引数にも流れます。`#Ext` はその拡張が加える候補を優先し、`#P` はその中でも `P` 由来の候補を選びます。両者は直交し、並び順に意味はありません：`a#Ext#P.foo()` と `a#P#Ext.foo()` は同じ呼び出しです。`A#P` は「`A`、ただし曖昧なメソッドは `P` 由来の候補で解決する」という細別で、`A` への準拠は何も主張しません（トレイトを値の型として持つ存在型は [`any P`](08-traits.md#トレイトを値の型として使う存在型-any)・`A#P` とは別物）。`A#P` が**必要**になるのは、`A` が `foo` を `P`・`Q` の双方から得て曖昧なとき（メソッド源選択）です。準拠の経路は型の項ごとに一つに決まるので、`#P` で経路を選ぶことはありません（[準拠は型の項ごとに一つ](#準拠は型の項ごとに一つ経路の衝突は宣言時エラー)）。ただし `#P` は**トレイト相対**で、`A` が `P` に直接準拠していても（曖昧でなくても）書けます ── その場合 `a#P.foo()` は冗長なだけで、ベアの `a.foo()` と**同じ `P` 由来の `foo`** に解決します（`fn f(a: A#P)` のオーバーロードを呼ぶときなど）。つまり `#P` は「曖昧時に必須・常時 valid」です。

trait view が選択する単位は、**trait declaration owner と全位置型引数からなる完全な trait instance**です。`trait P[Kind]` なら、値位置では `a#P[I64]`、型位置では `A#P[I64]` と書きます。`a#P`／`A#P` は型引数不足として拒否し、現在の準拠が一つだけでも省略を推論しません。位置型引数を持たない trait では `a#P`／`A#P` で完全です。`A#P[I64]` は元の型 A に選択条件を付けた view で、関連型を取り出す `A#P[I64].Item` とは区別します。view の同一性・メソッド源選択は引数の個数だけでなく各型引数の意味上の同一性を使います。

**ビュー型の正規形**は「順序なしの extension 集合」と「高々一つの trait source selector」である。extension は候補を加えるため `A#E#F` のように複数を重ねられ、順序は意味を持たない。一方 trait view は候補の**出所を一つに絞る**選択子であり、異なる trait を同時に選ぶ意味を持たない。したがって `A#E#P` と `A#P#E` は同じ型だが、`A#P#Q`（P と Q が異なる）はコンパイルエラーである。同じ trait でも型引数が異なる `A#P[I64]#P[Bool]` は二つの instance を同時選択するため拒否します。P と Q の各メンバーを使うだけなら、呼び出しごとに `a#P.foo()`／`a#Q.bar()` と明示する。

具体型でも generic でも同じです。型 A が同名 `foo` を提供する P・Q の両方に準拠していると、`a.foo()` は曖昧でエラー、`a#P.foo()`／`a#Q.foo()` で選びます。generic も同形：

```plew
impl A as P {}
impl A as Q {}              // 併存 OK（→ [提供メソッドの衝突](08-traits.md#提供メソッドの衝突曖昧はエラー)）
a#P.foo()                   // P の foo（a#Q.foo() で Q）

fn f[T](a: T) where T: P + Q {
    a.foo()                 // エラー：P.foo と Q.foo で抽象的に曖昧
    a#P.foo()               // P の foo
}
f(a)                        // A は P・Q 両方に準拠＝そのまま渡せる
```

- `where T: P + Q`（P・Q が同名 `foo` を提供）は **P・Q 両方に準拠する型なら満たせます**（A が直接両方に準拠していればそのまま `f(a)`。片方を拡張に閉じた `A#AWithQ` でも可）。
- `a#P.foo()` は**トレイト相対**なので、P を指定しない候補とは混ざりません。さらに `#Ext` が有効なら、同じ P 由来でも Ext が追加した候補がベア P の候補をシャドーします。したがって `a#P.foo()` はベア P、`a#Ext#P.foo()` と `a#P#Ext.foo()` は Ext 内の P を選びます。これは `#` の並び順でなく、適用された extension と選択した trait provenance の組で決まります。
- これは「全メソッド呼び出しが一意に解決する」という Plew の原則を、**この曖昧化に限って**緩めたものです（同名提供メソッドを持つ複数準拠は併存でき、曖昧なベア呼びだけがエラー＝use site で「曖昧はエラー」）。曖昧化は常に `#` で明示するので解決は可視。
- レシーバ起点なので `a#P.` のオートコンプリートには instance メソッドが出て、`P.` は関連関数・factory のまま汚れません（`P.foo(self: a)` 形を採らない理由）。
- **`#X` は純粋に加算的＝何も差し引かない。** `a#X` は `a` の型に「X ビュー」というタグを 1 つ積むだけで、X が提供するメソッドを可視にし（同名のベアメソッドがあれば X 側がシャドー）、それ以外の `a` の表面（inherent メソッド・**他の準拠が与えるメソッド**・他ビュー）は**そのまま見えます**。だから `a#X.foo()` の `foo` が X の提供物でなくても、`foo` が `a` のどこかにあれば解決します（例：`s#A.p()` で `p` が A でなく `S as P` 由来でも呼べる／`s#P.s()` で inherent `s` も呼べる）。ビューは「見える源を**足す**・曖昧を**選ぶ**」ものであって、引き算ではありません。**extension ビュー**を重ねると（`a#A#B`、または `val v = a#A; v#B`）extension タグは集合として積み上がり、各ビューが同じ規則で参加します（同名を 2 ビューが提供したら曖昧）。trait ビューはこの集合に直交する**単一の選択子**であり、異なる trait タグをさらに重ねて曖昧性を解く機構ではありません。

> **読み手の注意**：`a#X` の X が拡張かトレイトかは字面では決まりません（操作が同一なので実害は小さい・種別はツールで判別）。

### 拡張ビューと トレイトビューの非対称（混同しやすい）

`#X` の解決規則は拡張・トレイトで同型（前項）ですが、**何のために存在するか**は正反対です。ここを取り違えやすいので明示します。

- **拡張ビュー `#A`＝「足す」側（元々衝突させない仕組み）。** 拡張のメソッドは opt-in で、ビューを開くまでベア表面に**載りません**。だから既存のメソッドと**既定では衝突しません**。`#A` はその opt-in されたメソッド群を**追加で可視化**するためのもので、何も絞りません。`#A` を書ける条件は「拡張 A がその型に対する `impl` を持つこと」です。
- **トレイトビュー `#P`＝「絞る」側（衝突しているものを選ぶ仕組み）。** 型が `P` に準拠すると、`P` の witness と公開提供メソッドは**すでにベア表面に載っています**。だから `#P` は**何も足しません**。`#P` が要るのは、同名メソッドが**複数のトレイトから来て衝突**し、ベア呼びが曖昧なときに**出所を選んで絞る**ためだけです（準拠の経路は[型の項ごとに一つ](#準拠は型の項ごとに一つ経路の衝突は宣言時エラー)なので、絞る対象になりません）。`#P` を書ける条件は「型がすでに `P` に**準拠していること**」で、**`#P` は準拠を発生させません**（準拠していない型に `#P` を付けることはできない＝コンパイルエラー）。

一行でいえば：**拡張タグは「衝突させない（足す）」仕組み、トレイトタグは「衝突を絞る（選ぶ）」仕組み**。どちらも加算的な解決（前項の通り base を隠さない）という点では同じですが、拡張は新しい源を持ち込み、トレイトは既存の源の中から選ぶ、という役割の違いがあります。

したがって `a#X` の妥当性条件も非対称です ── **トレイト `#P` は型が `P` に準拠していること**、**拡張 `#A` は A がその型への `impl` を持つこと**。いずれも満たさない `#X`（準拠していないトレイト・適用されない拡張・未知の名前）は、ビューが黙ってベア表面に素通りして意味を失う（hidden meaning）ため**エラー**です。

## 継承・ネストは持たない

拡張は**継承もネストもできません**（`extension B: A` のような「A を引き継ぐ B」も、拡張の入れ子も無し）。理由は拡張の核である「**呼び出し位置の `#Ext` だけで定義場所が一意に分かる**」を保つため。継承・ネストは「`value#B.foo()` の `foo` が B 由来か取り込んだ A 由来か」を不透明にし、これを壊します。

代わりに：

- **別の拡張のメンバを再利用**したいときは、`self#A.foo()` と**明示修飾**して呼ぶ（暗黙の取り込みはしない）。これは主語が具体的な型の拡張の本体に限ります。トレイトを主語とする拡張や、`impl[T] Box[T]` のように型パラメータを含む主語の本体では、`self` に別の拡張を足せません（[型パラメータには拡張を付けない](#型パラメータには拡張を付けない)）。
- **複数の拡張を同時に効かせたい**ときは、呼び出し位置で `value#A#B` と**スタック**する（同名衝突はエラー）。

> **複数の拡張を 1 つの名前にまとめる別名（`alias Web = Json + Http` のような bundling）は持ちません（既定 no）。** 純粋なエルゴ糖衣（`value#Json#Http` → `value#Web`）で新しい意味は無い一方、`value#Web` は**どの拡張が効くか使用位置から見えなくなり**、Plew の「出どころが常に分かる（明示 > 暗黙）」をわずかに侵します。よって「便利だが将来やる」ではなく **「既定で持たない・具体的な苦痛が出たときだけ非破壊で再検討」** とします。万一入れるなら、エディタ／エラーが `#Web` を `#Json#Http` に**1 対 1 で逆展開**できること（出どころの追跡可能性を保てること）を条件とします。

## 外部型への実装は拡張で（orphan rule）

無名 impl（`impl Type …`）を書けるのは **その型を自分のモジュールで定義している場合だけ**です（コヒーレンスのため。Rust の「型 or トレイト所有」より厳格な**型所有**版。配置できるモジュールの詳細は [モジュール](../04-execution/15-modules.md) の「無名 impl の配置」参照）。トレイト自身の提供メソッド `impl Trait { … }` も同じく**トレイトを所有するモジュール内でのみ**書けます（トレイト所有版・→ [トレイト](08-traits.md)）。**外部型（他モジュール定義）への実装は、トレイトの所有を問わず、すべて名前付き拡張で行います** ── 外部トレイトはもちろん、**自分のトレイトを外部型に実装する場合も拡張が必要**です（無名だと呼び出しで結局 `#` 修飾が要り「実質拡張」になるため、経路を `#Ext` 一本に統一）。

```plew
extension Ext {
    impl ImportedStruct as ImportedTrait {
        // ImportedTrait の各要求を via で束ねる / 本体定義する
    }
}
```

Rust がこれを一律禁止するのは大域コヒーレンス（唯一の impl 保証）のためですが、Plew が許せるのは解決方法が違うからです：

- 拡張の impl は**無名ではない**ため暗黙ディスパッチには乗らず、呼び出し位置で `#Ext` を明示した時だけ発動する。
- `#Ext` は**型の一部**（`ImportedStruct#Ext`）なので、ジェネリックにも決定論的に流れる。`fn f[T](x: T) where T: ImportedTrait` は `f(x: v#Ext)` のように、拡張適用済みの型を渡して呼ぶ。
- **素の `ImportedStruct` は `ImportedTrait` を満たさない**。使用箇所で `#Ext` を適用して `ImportedStruct#Ext` にする必要がある。
- 同じ実装を別々の拡張が与えても `ImportedStruct#Ext1` と `ImportedStruct#Ext2` は**別の型**となり、`Array[ImportedStruct#Ext1]` などはコンテナごと型レベルで区別される（非コヒーレンスを「禁止」ではなく「型による区別」で防ぐ）。`ImportedStruct#Ext1#Ext2` のように両方を同時に適用すると、準拠が 2 通りになるためエラーです（[拡張による準拠の上書き](#拡張による準拠の上書き)）。

### 制限

- トレイトの要求がメソッド・関連値・factory・`via` で満たせる場合は完全に実装できるが、**フィールド要求は外部型に新設できない**ため、外部 struct が該当フィールドを既に持ち `via` で束ねられる時だけ満たせる。
- 空の `impl … as … {}` が成立するのは要求ゼロのマーカートレイトのみ。要求があれば本体（`via`／定義）が必要（[トレイト準拠と via](08-traits.md) 参照）。

## 拡張はトレイトも対象にできる（第三者の提供メソッド・トレイト間準拠）

`impl` は**トレイトを主語**にできます。用途は 2 つ：**トレイトに提供メソッドを足す**（`impl Trait`）と、**トレイト間準拠**（`impl B as A`＝あるトレイトの全準拠型を別トレイトへ準拠させる）。

**ベアに書けるのは、増える surface の主語を所有するモジュールだけです**。`pub impl Trait` の提供メソッドはその trait の owner が書き、準拠型の外部ベア表面に自動で生えます（修飾なし `impl Trait` は所有モジュール内限定の helper）。`impl B as A` は主語トレイト `B` の owner だけがベアに書け、`B` の全準拠型が `A` の準拠をベアに得ます。`A` owner であるだけではベアに書けません。**第三者**（主語所有者でない側）が同じことをするのは `extension` 経由で、使用箇所で `#Ext` を明示して opt-in します。拡張に書くのはその追加分です。同じトレイトへの経路が複数できる宣言はエラーです（[後述](#準拠は型の項ごとに一つ経路の衝突は宣言時エラー)）。

```plew
extension ExtraIterOps {             // 第三者が Iterator に足す追加メソッド（opt-in）
    impl Iterator {                  // self は Self: Iterator
        fn chunks(size: U64) -> … { /* self.next() の上に組む */ }
    }
}

extension ToStr {
    impl Format as ToString {        // トレイト間準拠：self は Self: Format
        fn toString() -> String { return <String value=self /> }
    }
}
```

- **`impl Trait { … }`（拡張内の追加提供メソッド）**：`self` は `Self: Trait`。要求や同拡張内の他メソッドを呼べる。本体は一度だけ型検査される。所有者の `pub impl Trait` と違い**自動では生えず**、`x#ExtraIterOps` で opt-in する。
- **`impl B as A { … }`（拡張内のトレイト間準拠）**：`B` の全準拠型を `A` へ準拠させる。`self` は `Self: B`。`A` の要求を `B` の語彙で実装する。所有者がベアに書いたものと違い拡張版は**自動では生えず**、`#Ext` 適用済みの B 型だけが `A` を満たすので、`fn g[T](x: T) where T: A` には `g(x#Ext)` で渡す（[外部型への実装](#外部型への実装は拡張でorphan-rule)の `f(x: v#Ext)` と同じ流れ）。型パラメータを含む型には `#Ext` を付けられない（[型パラメータには拡張を付けない](#型パラメータには拡張を付けない)）。
- **頭なし Self の blanket は禁止**：`impl[T] T { … }` や `impl[T] T as A where T: B { … }`（Self が型構築子を持たないベア型変数）は書けません。型所有が錨を下ろせず、型のベアメソッド一覧をローカルに列挙できなくなるためです。「B の全準拠型を A へ」は `B` owner なら**ベアな `impl B as A`**（主語＝トレイト）、`A` owner を含む第三者なら拡張内の `impl B as A` で表現します（`impl[T] T as A where T: B` と同義だが、頭なし型変数の代わりに主語トレイト `B` が錨になるので列挙可能性が保てる）。

### 準拠は型の項ごとに一つ（経路の衝突は宣言時エラー）

トレイト間準拠（`impl B as A`）は、同名の提供メソッドと違い、**ベアに併存させて使用位置で選ぶことはしません**。型の項（拡張ビューを含む）は、完全な trait instance ごとに**高々一つの準拠**を持ち、その準拠は項を書いた位置で決まります。同じ型が同じ trait instance へ複数の経路で準拠できてしまう宣言は、使用位置を待たずにエラーです。

型 `X` の trait instance `A` への準拠の**導出**は、次のいずれかです。

- `X` を主語とする準拠 impl（`impl X as A`。条件付き・generic な `impl[T] Box[T] as A where …` を含む）
- トレイト間準拠 `impl B as A` と、`X` の `B` への準拠

**準拠は推移します（連鎖）** ── `impl C as B` と `impl B as A` があれば、`C` の全準拠型は `B` を経て `A` にも準拠します（`S: C → B → A`）。直接呼び `s.a()` も `where _: A` 境界も推移準拠を見ます。

導出が二つ以上ある型は、型を所有するモジュールの宣言検査でエラーです。

```plew
trait P {}  trait Q {}  trait R { fn r() -> I64 }
struct S { … }

impl P as R { fn r() -> I64 { return 1 } }   // P 準拠型は R になる
impl Q as R { fn r() -> I64 { return 2 } }   // Q 準拠型も R になる
impl S as P {}
impl S as Q {}   // エラー: S の R が P 経由と Q 経由の 2 通り
```

直接の準拠と、トレイト間準拠による導出も衝突します。

```plew
trait P {}
trait R { fn r() -> I64 }
impl P as R { fn r() -> I64 { return 1 } }

struct K {}
impl K as P {}
impl K as R { fn r() -> I64 { return 2 } }   // エラー: K の R が直接の準拠と P 経由の 2 通り
```

**検査は型の所有モジュールで完結します。** 型を主語とする impl は型の所有モジュールにしか書けず、ベアな `impl B as A` は `B` の所有モジュールにしか書けません。型が準拠するトレイトは型の所有モジュールから見えており、そのトレイトから出る辺もその依存先にあるので、型から辿れる経路はすべて型の所有モジュールの依存閉包の中にあります。エラーは型の所有モジュールで、衝突する二つの導出を示して報告します。ベアな準拠やトレイト間準拠の追加は、互換性を壊し得る変更です。上流のトレイトの所有者がベアな `impl B as A` を追加すると、下流の型の所有モジュールで新たに衝突することがあります。型の所有者がベアな準拠を追加すると、その型を扱う下流の拡張の宣言や、view を形成する位置が新たに衝突することもあります（[拡張による準拠の上書き](#拡張による準拠の上書き)）。

generic な型や条件付き準拠のように、型引数によって導出が成り立つかが変わる場合は**保守的に**判定します。二つの導出の条件が同時に成り立つ型引数があり得る限り、衝突とみなします。トレイト条件の否定は推論しないので、条件のトレイトが異なるというだけでは重ならないと証明できません。型引数の構造が異なる場合（`Box[I64]` と `Box[String]`）だけ、別の型の準拠として扱います。

```plew
impl[T] Box[T] as R { … }
impl P as R { … }
impl Box[Key] as P {}    // エラー: Box[Key] の R が直接と P 経由の 2 通り
```

経路が一つに決まるので、準拠の経路を `#` で選ぶことはありません。`#P` は同名メソッドの出所を選ぶ選択子です（[メソッド源の選択](#メソッド源の選択ap)）。

トレイト間準拠の witness の本体（`impl B as A` の中の `a`）は、`Self: B` の抽象的な本体として一度だけ型検査します。本体の `self.b()` が呼ぶのは、`Self` に束縛された型の項の `B` 準拠の `b` です。その準拠は上の規則で一つに決まっています。呼び出し元の view や単相化の順序が、本体のメソッド解決（どの要求を呼ぶか）を変えることはありません。これは extension メソッド本体で呼び出し側の `#` が見えない規則と同じで、メソッド本体の意味を宣言位置だけから読めるようにします。

辺で届く準拠は拡張でも差し替えられないので（[拡張による準拠の上書き](#拡張による準拠の上書き)）、`any P` の隠れた型も、P からベアなトレイト間準拠で届く trait の準拠を使えます。保持される保証と条件付きメンバの可否は[存在型の呼出し規則](08-traits.md#呼べるメンバ呼べないメンバ使用箇所で診断)に従います。

### 拡張による準拠の上書き

拡張は、型がベアに持つ**直接の準拠**（`impl X as A`）を**上書き**できます。トレイト間準拠で届く準拠は、何によっても差し替えられません。

項 `X#E…` の trait instance `A` への準拠の候補は、次の二種類です。

- **直接の候補**：`impl X as A`。ベアのものと、適用中の拡張のものがあります。
- **辺の候補**：トレイト間準拠 `impl B as A`（ベアのものと、適用中の拡張のもの）を、項の `B` 準拠に当てたもの。項の `B` 準拠も、この規則で先に一つに決まっています。

候補から、項の準拠を次のように一つに決めます。

- 辺の候補は高々一つです。二つ以上あればエラーです。
- 辺の候補があれば、それが項の準拠です。直接の候補と並べることはできず、エラーです。例外は一つだけで、**適用中の拡張が自分で書いた辺は、ベアの直接の準拠を上書きできます**。
- 辺の候補がなければ、直接の候補を使います。適用中の拡張の直接の準拠（高々一つ。二つ以上はエラー）が、ベアの直接の準拠を上書きします。

つまり、上書きできるのはベアの直接の準拠だけで、その拡張自身が `A` を対象とする impl（直接の impl か辺）を書いた場合に限ります。次の場合はどれもエラーです。

- 辺で届く準拠に、拡張の直接の impl や別の辺を並べる。
- 拡張が `B` の準拠を足しただけで、ベアの辺 `impl B as A` が型の直接の `A` 準拠と並ぶ（**暗黙の差し替え**）。拡張は `A` について何も書いていないのに、他人のベアの辺を通して `A` が差し替わるためです。

辺の元になる準拠を上書きするのは構いません。辺の候補は、上書き後の準拠に辺を当てたものになります。

```plew
trait B { fn b() -> I64 }
trait A { fn a() -> I64 }
impl B as A { fn a() -> I64 { return self.b() * 10 } }

struct K {}
impl K as B { fn b() -> I64 { return 1 } }       // K の A は B 経由（10）

extension E {
    impl K as B { fn b() -> I64 { return 2 } }   // K#E の B を上書き。A は上書き後の B 経由（20）
}
extension F {
    impl K as A { fn a() -> I64 { return 3 } }   // エラー: K の A は B から辺で届くので差し替えられない
}

fn f[T](x: T) -> I64 where T: B { return x.a() }

k.a()        // 10
k#E.a()      // 20
f(x: k#E)    // 20: T = K#E。本体が B から辺で辿った A は、K#E の A そのもの
```

拡張が自分で書いた辺は、ベアの直接の準拠を上書きします。拡張が書いていない辺による暗黙の差し替えはエラーです。

```plew
trait Format { fn format() -> String }
trait ToString { fn toString() -> String }

struct V {}
impl V as Format { … }
impl V as ToString { fn toString() -> String { return "own" } }

extension ToStr {
    impl Format as ToString { fn toString() -> String { return self.format() } }
}

v.toString()          // "own"
v#ToStr.toString()    // ToStr の辺（Format 経由）。V の直接の ToString を上書き

trait P {}
trait R { fn r() -> I64 }
impl P as R { fn r() -> I64 { return 1 } }       // ベアの辺

struct L {}
impl L as R { fn r() -> I64 { return 3 } }       // L の直接の R

extension H { impl L as P {} }                   // エラー: L#H の R がベアの辺 P→R と L の直接の R の 2 通り（暗黙の差し替え）
```

上書きによって変わる準拠（上書きした準拠と、そこから辺で届く準拠）は、項が持つ他の準拠が課す条件を満たさなければなりません。満たさなければエラーです。`trait Sub: Super[Item = Foo]` に準拠する型の `Super` を拡張で上書きするなら、上書きした準拠の `Item` も `Foo` です。辺の元を上書きする場合は、辺の先の準拠も条件を満たす必要があります。そのため、拡張ビューを付けても元の項の準拠は失われず、`where T: Sub` の本体が導く `T.Item = Foo` も偽になりません。

```plew
trait B { type BI }
trait A { type Item }
impl B as A { type Item = Self.BI }
trait C: A[Item = I64] {}

struct K {}
impl K as B { type BI = I64 }
impl K as C {}

extension E {
    impl K as B { type BI = String }   // エラー: 辺の先の K#E の A は Item = String になり、K の C が求める Item = I64 を満たさない
}
```

辺で届く準拠は差し替えられないので、generic 本体が bound から辺を辿って使う準拠は、型パラメータに束縛された型の項の準拠と常に一致します。本体は辺を上位トレイトと同じように使え、辺を通した関連型も辺の impl の束縛へ還元します（→ [ジェネリック本体の型検査](06-generics.md#ジェネリック本体の型検査宣言時abstract)）。存在型 `any P` についても同じです（→ [存在型の呼出し規則](08-traits.md#呼べるメンバ呼べないメンバ使用箇所で診断)）。

辺で届く準拠の振る舞いを型ごとに変えたい場合は、別の名前で表します。たとえば `Iterator` に準拠する型の `Iterable`（core の `impl Iterator as Iterable` で届く）を拡張で差し替える代わりに、別の `Iterator` を返すメソッドを用意します。どの振る舞いを使うかが名前で明示されます。

**同一拡張内の衝突もエラーです。** 一つの拡張が、ある項に同じ trait instance への候補を二つ与えることはできません。片方だけなら、どちらでも構いません。主語が具体的な型の impl なら、拡張の宣言でエラーになります。

```plew
trait P {}
trait R { fn r() -> I64 }
impl P as R { fn r() -> I64 { return 1 } }
struct K {}

extension E {
    impl K as P {}
    impl K as R { fn r() -> I64 { return 2 } }   // エラー: K#E の R が E の P からの辺と、E の直接準拠の 2 通り
}
extension F { impl K as P {} }                                  // OK: K#F の R は P 経由（1）
extension G { impl K as R { fn r() -> I64 { return 2 } } }     // OK: K#G の R は G の直接準拠（2）
```

拡張内のトレイト間準拠は、どの型に適用されるかが宣言時には分かりません。拡張の宣言では、それが当たり得るどの型でもエラーになるものだけを拒否します。たとえばベアの `impl B as A` と同じ辺を拡張に書くと、`B` のどの準拠型でも辺で届く `A` を差し替えることになるので、宣言時エラーです。一部の型でだけ起きる衝突は、宣言時にはエラーにしません。一つの拡張の中の `impl B as A` と `impl C as A`、拡張の辺 `impl B as A` とそこから見える別のトレイトからのベアの辺 `impl C as A` は、`B`・`C` の両方に準拠する型に適用したときだけ衝突します。拡張は使用位置で明示して付けるので、その拡張を適用した項を書いた位置（`m#E`）で正確に判定します（[衝突と上書きの検査の位置](#衝突と上書きの検査の位置)）。

```plew
trait B {}  trait C {}
trait A { fn a() -> I64 }

extension E {
    impl B as A { fn a() -> I64 { return 1 } }
    impl C as A { fn a() -> I64 { return 2 } }   // OK: B と C の両方に準拠する型にだけ衝突する
}

struct K {}  impl K as B {}
struct M {}  impl M as B {}  impl M as C {}

k#E.a()      // 1
m#E.a()      // エラー: M#E の A が E の B→A と C→A の 2 通り
```

拡張の宣言での判定は、同じ解決済み extension identity を持つ全 declaration part を統合した bundle と、そこから見える全 bare edge・全ベア準拠の和に対して行います（bundle の単位は[循環の検査](#トレイト間準拠の循環は構造エラー)と同じです）。

**複数の拡張の衝突は、extension 集合を形成した位置でエラーです。** 別々の拡張が同じ準拠を与えること自体はできますが、それらを一つの項に同時に適用することはできません。

```plew
trait B {}
trait A { fn a() -> I64 }
struct K {}
impl K as B {}

extension E { impl B as A { fn a() -> I64 { return 1 } } }
extension F { impl K as A { fn a() -> I64 { return 2 } } }

k#E.a()       // 1
k#F.a()       // 2
k#E#F.a()     // エラー: K#E#F の A が E の辺と F の直接準拠の 2 通り
```

### 衝突と上書きの検査の位置

経路の衝突（[準拠は型の項ごとに一つ](#準拠は型の項ごとに一つ経路の衝突は宣言時エラー)）、上書きの規則、[循環](#トレイト間準拠の循環は構造エラー)の検査は、どれも**一つの判定**です。項（主語と extension 集合）の準拠表を作り、trait instance ごとに準拠が一つであること、上書きの規則を守っていること、辺が循環しないことを確かめます。

抽象的な主語を含む項は extension 集合を持たない（[型パラメータには拡張を付けない](#型パラメータには拡張を付けない)）ので、extension 集合を持つ項は必ず具体的で、どこかの位置で書かれます。判定はそこで正確に行えます。唯一、拡張 E 自身の impl の中の `Self` は暗黙に E を含みますが、それも E を適用した具体的な項の一部で、その項を書いた位置で判定されます。

同じ判定を、入力がそろう最も早い位置で行います。

1. **型の所有モジュール**：拡張のない項 `K`。ベアの経路の衝突です。generic な型や条件付き準拠は、[前述](#準拠は型の項ごとに一つ経路の衝突は宣言時エラー)の保守的な構造検査で判定します。
2. **拡張の宣言**：主語が具体的な型の impl（`impl K as A`）は、そこから見えるベアの宣言すべてに対して正確に判定します。主語が抽象的な impl（トレイトを主語とする impl の `Self`）や型パラメータを含む impl（`impl[T] Box[T] as A`）は、当たり得るどの型でもエラーになるものだけを拒否します。それは、impl の bound とその上位トレイト、そこから見えるベアの宣言、同じ bound のもとで必ず適用される bundle 内の impl だけから導けるエラーです（bundle の中で閉じる循環、ベアの辺で既に届く trait への辺、[型パラメータを含む主語との同居](#型パラメータには拡張を付けない)など）。一部の型でだけ起きる衝突は 3 で判定します。
3. **extension 集合を書く位置**：値 view・型注釈・関数シグネチャ・generic 引数など、extension 集合を書く、または `#!` で変える全ての箇所。拡張の組み合わせによる衝突、拡張の impl と項が持つ他の準拠との衝突、1・2 の時点では見えなかったベアの宣言との衝突を判定します。`#!` で外した拡張は最終集合に含めません。

型引数の置換は新しい集合を作りません。`fn wrap[T](x: T) -> Array[T]` に `k#E` を渡すと `T = K#E` で、`Array[K#E]` の `K#E` は `k#E` を書いた位置で判定済みです。位置が決めるのはエラーがいつ分かるかだけで、何がエラーかは判定が決めます。

### トレイト間準拠の循環は構造エラー

トレイト間準拠の循環は、値の実体・generic の concrete instance・extension を適用する receiver を待たずに reject する**構造エラー**です。`impl A as B` と `impl B as A` のような bare な循環は、宣言グラフそのものが不正です。これは Rust / Swift / Java / C# が trait / protocol / interface の直接・間接循環を拒否する方針と同じです。

```plew
trait A {}
trait B {}

impl A as B {}
impl B as A {}   // エラー: A <-> B の循環
```

extension は receiver に対する適用を opt-in にする名前付き bundle だが、bundle 内の trait-to-trait edge が循環してよいことは意味しない。cycle 検査における bundle は、同じ解決済み extension identity を持つ全 declaration part を統合したものである。コンパイラはロードされたプログラムの全 bare edge と全 bundle を登録してから、各 bundle についてその edge と bare edge の和を宣言検査する。したがって module・ファイル・宣言順によって cycle の可否は変わらない。この検査は関数本体・receiver・concrete instance を検査する前に行う。

そこに cycle があれば、一部の receiver では cyclic edge が到達不能でも、その bundle の**宣言整合性**が壊れているため bundle 全体を reject する。これは「どの receiver にも安全な利用がない」という主張ではない。receiver/bound は後述する bundle の**適用可能性**だけを決め、cycle を解消しない。

```plew
trait A {}
trait B {}

impl A as B {}

extension E {
    impl B as A {} // エラー: bare A -> B と E の B -> A が循環
}
```

同じ bundle の内部だけで閉じる cycle も同様に定義時エラーである。receiver がその trait に準拠しているか、プログラムが bundle を実際に使うかは関係ない。

```plew
trait B {}
trait C {}

extension E {
    impl B as C {}
    impl C as B {} // エラー: E 自身が循環
}
```

別々の extension を**組み合わせたときだけ** cycle になる場合、各 bundle は単独では健全なので宣言検査では reject しない。extension 集合は `#`/`#!` により明示的に変更されるが、cycle 検査の source-set は一つの view 式を最後まで正規化して得る extension 集合である。trait source selector は edge を加えないため含まない。選択した bundle 群と bare edge の和に cycle があれば、receiver の型・bound・実体に依存せず、その view 式を reject する。`#!` は継承した view を base へ戻すため、`k#E#F#!F#E` は最終集合 `{E}` として一度だけ検査し、中間の `{E,F}` は観測しない。この規則は値 view・型注釈・関数シグネチャ・generic 引数など、extension 集合を書く、または変える全ての箇所に適用する。型パラメータを含む項は extension 集合を持たないため（[型パラメータには拡張を付けない](#型パラメータには拡張を付けない)）、extension 集合は必ず具体的な位置で書かれ、そこで検査する。循環の検査は、衝突と上書きの検査と同じ一つの判定として、同じ位置で行う（[衝突と上書きの検査の位置](#衝突と上書きの検査の位置)）。

```plew
trait A {}
trait B {}

extension E {
    impl A as B {}
}
extension F {
    impl B as A {}
}

struct K {}
impl K as A {}

val x = k#E      // OK
val y = k#E#F    // エラー: source-set E + F が A <-> B を作る
```

型引数を持つ trait edge も同じく検査する。trait instance の同一性は、解決済みの**trait declaration owner と位置ごとの型引数**である。各 edge の traversal では binder を fresh にし、substitution はその path にだけ属する。関連型 binding は選ばれた conformance witness の**出力**であって instance identity には含めない。ただし `T#P.Item` が位置型引数に書かれているとき、その射影式自体は通常の型項として比較する。`where T: P[Item = X]` や `any P[Item = X]` は、まずこの instance key で witness を選び、その後に関連型出力が `X` を満たすか照合する二段階の制約である。`where` の充足可能性や現存する conformer は、この構造検査を抑制しない。同じ宣言 edge を別の instance で再び通ることも許され、閉路が同じ instance に戻るなら reject する。

```plew
impl[T] A[T] as B[T] {}
impl B[I64] as A[String] {}
impl B[String] as A[I64] {} // エラー: A[I64] -> B[I64] -> A[String] -> B[String] -> A[I64]
```

実際の concrete instance が現れるまで診断を延期しない。任意の generic 型書換えの停止性を推測する代わりに、trait owner graph の**同一強連結成分（SCC）内**では、各 edge に方向付きの局所**非増大**規則を課す。全位置型引数を一つの product term として比べ、target は subject より多くの固定型構築子（`Array`・タプル・nominal generic application など）を持てない。target が使う free binder は subject の binder に限られ、各 binder `v` ごとに target での出現回数は subject での出現回数を超えられない。したがって型構造や型変数を一時的に増やしてから後で縮める有限経路も、SCC 内では許可しない。SCC 外の edge は戻る経路がないため、この局所規則の対象外であり、型構造を増やしてよい。

```plew
trait A[Item] {}
trait B[Item] {}

impl[T] A[T] as B[Array[T]] {} // エラー: SCC 内で target が Array 構築子を増やす
impl[T] B[T] as A[T] {}
```

この規則は `Array` だけに特別扱いしない。`T ↦ (T, T)`、`A[(T,U)] → B[(T,T)]`、複数 trait をまたぐ同種の増大も SCC 内では reject する。対照的に `A[Array[T]] → B[T]` のような縮小は許可する。exact cycle は別途、fresh binder と path-local substitution で同じ owner＋位置型引数への再訪として reject する。局所非増大により型構築子数は path 上で非増大であり、有限の宣言 signature と初期型の部分項だけから状態が作られるため、無限 path があれば同じ instance を再訪する。要素の capability をコンテナへ持ち上げる通常の実装は、`impl[T] Array[T] as Trait where T: Trait` のように**具体の receiver 型**へ直接条件付き準拠を書き、trait-to-trait closure を無限化しない。

これは Rust の trait solver のように、具体的な利用時に再帰制限や overflow として落ちる挙動にはしない。Plew は extension の**適用可能性**だけを receiver/bound に基づいて判定し、cycle や、どの主語に当てても起きる重複・衝突のような**宣言整合性**は eager に reject する（一部の主語でだけ起きる衝突は、拡張を適用した項を書いた位置で判定する。[衝突と上書きの検査の位置](#衝突と上書きの検査の位置)）。たとえば `extension E { impl B { … } }` の `impl B` 部は、`value#E` の value が B に準拠するときだけ適用されるが、E の trait graph が健全かどうかは value を待たずに決まる。

### 拡張は名前付きバンドル（à la carte 適用）

1 つの拡張は**任意の `impl` を束ねた名前付きバンドル**にすぎず、名前から中身は決まりません。`value#P` は「P の中で value の型が**資格を持つ部分だけ**を活性化する」à la carte 適用です。

```plew
extension P {
    impl B {}        // B 準拠型に効く部分
    impl C {}        // C 準拠型に効く部分
}
```

- `K#P` という型は**何の準拠も主張しません**。`#P` はあくまで「拡張 P のビューを開く」だけで、その中の `impl B { … }` が `K` に**適用される**かは、`K` が `B` に準拠するかで決まります。

型パラメータには拡張を付けられない（[後述](#型パラメータには拡張を付けない)）ので、拡張の追加分を generic に使うには、拡張の中でトレイトへの準拠として書き、そのトレイトを bound にします。呼び出し側は拡張を付けた値を渡します。

```plew
trait Chunked { fn chunks(size: U64) -> … }
extension ChunkOps {                         // Iterator の既定ではない追加拡張
    impl Iterator as Chunked { fn chunks(size: U64) -> … { /* self.next() の上に組む */ } }
}
fn process[T](it: T) where T: Chunked {      // T#ChunkOps とは書けない
    it.chunks(size: 2)
}
process(it: iter#ChunkOps)                    // T = 実引数の型#ChunkOps
```

### 型パラメータには拡張を付けない

宣言時に主語の型が分からないもの（**抽象的な主語**）があります。型パラメータ、抽象的な関連型射影（`T#P.Item`）、トレイト・トレイト間準拠・トレイトを主語とする拡張 impl の本体の `Self`、存在型 `any P` の隠れた型です。抽象的かどうかは、正規化した後の型で判定します（`Box[T]#R.Item` が `T` に還元されるなら主語は `T`）。

**抽象的な主語（型パラメータ、抽象的な関連型射影、本体の抽象的な `Self`）を含む型には、拡張を付けることも外すこともできません。** シグネチャ（`x: T#E`、`-> Array[T#E]`）、本体（`x#E`、`x#!E`）、型注釈、generic な型のフィールド（`Set[T#ById]`）、明示した型引数のどこでも同じです。型構築子が分かる `Array[T]#E` も、項が `T` を含むので書けません。拡張は、別の位置で具体的に書かれた型の一部として、型パラメータを通るだけです。

```plew
trait P {}
extension E { impl P { fn e() {} } }

fn f[T](x: T#E) where T: P { x.e() }    // エラー: 型パラメータに拡張を付けられない
fn g[T](x: T) where T: P { x#E.e() }    // エラー: 同上
fn h[T](x: T) -> Array[T] where T: P { return [x] }

struct K {}
impl K as P {}
h(x: k#E)                               // OK: T = K#E。戻り値は Array[K#E]
```

理由は二つあります。

- 本体で拡張を足すと、型引数に束縛された呼び出し側の拡張（`T = K#F`）と合わさった集合 `K#F#E` が、具体化のたびに作られます。宣言は F を知らず、呼び出し側には本体の E が見えないので、どの位置でも[衝突](#拡張による準拠の上書き)と[循環](#トレイト間準拠の循環は構造エラー)を判定できません。
- シグネチャに `T#E` と書く場合も、E が型の直接の準拠を[上書き](#拡張による準拠の上書き)すると、`T` に課した bound や関連型が `T#E` では成り立ちません。

```plew
trait P { type Item; fn first() -> Item }
struct K {}
impl K as P { type Item = I64; fn first() -> I64 { … } }
extension E { impl K as P { type Item = String; fn first() -> String { … } } }   // K の直接の P を上書き

fn f[T](x: T#E) where T: P[Item = I64] {   // 仮に書けたとすると
    val n: I64 = x.first()                 // T = K のとき、K#E の first は String を返す
}
f(x: k#E)
```

拡張の追加分を generic に使うには、拡張の中でトレイトへの準拠として書き、そのトレイトを bound にします（[拡張は名前付きバンドル](#拡張は名前付きバンドルà-la-carte-適用)）。拡張で与えた準拠を generic な関数に渡すには、呼び出し側で拡張を付けた値を渡します（`h(x: k#E)` で `T = K#E`）。準拠は項が決めるので、bound を満たすかも呼び出し位置で正確に判定します。

**拡張自身の impl の中の `Self`** は E を含みますが、これは書いたものではありません。主語が型なら、`Self` は主語に E を当てたもの（`K#E`、`Box[T]#E`）で、呼び出し側の項が持つ他の拡張は見えません（[拡張メソッド内の `self` の型](#拡張メソッド内の-self-の型)）。主語がトレイトなら、`Self` は impl が当たる項で、bound を通してだけ分かります。どちらも、E を適用した具体的な項の一部で、その項を書いた位置で判定済みです。主語が具体的な型なら `Self` は具体的なので、`self#!E` で元の実装を呼べます。主語がトレイトや型パラメータを含む型なら、`self#!E` は書けません。bound の `Self: N` は E 自身が与えたものかもしれず、外すと本体が頼る準拠が消えたり、E が上書きした関連型が変わったりするからです。

```plew
trait N { fn n() -> I64 }
trait Q { fn q() -> I64 }
struct K {}                                                  // K はベアの N を持たない
extension E {
    impl K as N { fn n() -> I64 { return 1 } }
    impl N as Q { fn q() -> I64 { return self#!E.n() } }     // エラー: 主語がトレイトの本体で self#!E は書けない
}
```

**型パラメータを含む主語の impl と、それに当てはまる主語での上書きは、一つの拡張に同居できません。** 一つの拡張に、型パラメータを含む主語の impl（`impl[T] Box[T]`）と、その主語に当てはまり得る項のベアの直接の準拠を上書きし得る impl（型主語の `impl Box[I64] as P`、または `Box[…]` に当たり得る辺 `impl M as P`）があると、拡張の宣言でエラーです。generic な本体は `Box[T]#E` の `P` をベアの `impl[T] Box[T] as P` として読みますが、`Box[I64]#E` では E の上書きなので、本体の型が合わなくなります。

```plew
trait P { type Item; fn first() -> Item }
struct Box[T] { … }
impl[T] Box[T] as P { type Item = T; fn first() -> T { … } }

extension E {
    impl Box[I64] as P { type Item = String; fn first() -> String { … } }   // Box[I64] の P を上書き
    impl[T] Box[T] { fn get() -> T { return self.first() } }              // エラー: 上の上書きと同居できない
}
```

二つの拡張に分ければ書けます。型主語の impl の本体には他の拡張が見えないので、分けた側の `get` は、`Box[I64]#E1#E2` でもベアの `P` を読みます。

- **トレイトビュー `#P`** は辺を加えないので、型パラメータにも書けます（`T#P`、`T#P.Item`）。

**存在型の値には拡張を付けられません。** `p: any P` に対する `p#E` は、隠れた型 `H` に `E` を当てた `H#E` を作ることになります。拡張ビューが付くのは隠れた型で、存在型そのものへのビュー `(any P)#E` ではありません。`H#E` はどこにも具体的に書かれないので、[衝突の検査](#衝突と上書きの検査の位置)が及びません。隠れた型は、`p#E` を書いたモジュールからは見えないモジュールで定義されていることもあります。

```plew
// モジュール U
trait P {}
trait Q { fn q() -> I64 }
extension E { impl P as Q { fn q() -> I64 { return 1 } } }
fn use(p: any P) -> I64 { return p#E.q() }   // エラー: 存在型の値に拡張を付けられない

// U に依存するモジュール D
trait R {}
impl R as Q { fn q() -> I64 { return 2 } }    // R の所有者が書くベアの辺
struct K {}
impl K as P {}
impl K as R {}
use(p: k)
```

仮に `p#E` を許すと、`use` の中で作られる `K#E` には Q への辺が二つ（E の `P→Q` と、ベアの `R→Q`）あります。U からは D の `impl R as Q` が見えず、D の `use(p: k)` は `K` を包むだけで `K#E` を書いていないので、どの位置でもこの衝突を検出できません。実行時の検査が必要になりますが、Plew は実行時に準拠を探しません。

隠れた型に拡張を使いたい場合は、包む前に拡張を付け、必要な trait を含む存在型に包みます（`k#E` を `any Q` に包むなど）。包む位置で `K#E` が具体的に書かれるので、そこで判定します。あるいは存在型にせず、generic な `T` で受け取り、呼び出し側が `k#E` を渡します（`T = K#E`）。

## 拡張の既定化は持たない

Plew は `defaultExtension` のように、型本体で拡張を既定化する構文を持ちません。拡張は常に使用箇所の `#Ext` で明示します。型の作者が拡張由来の振る舞いを型のベア表面に採用したい場合は、型を所有するモジュールの `pub impl Type` / `pub impl Type as Trait` に明示的な forwarding メソッドや準拠を書きます。

この制限により、拡張メソッド・拡張内トレイト準拠・witness provenance は常に `#Ext` の有無だけで読めます。トレイト自身の公開提供メソッドはこの仕組みではなく、準拠（`impl Type as Trait`）によって自動的にベア表面へ載ります（→ [トレイト](08-traits.md)）。
