# Remove `newtype` / `newtype` の削除

- Decision date: 2026-12-05
- Reference: [Go specification — Type definitions](https://go.dev/ref/spec#Type_definitions)

## English

Remove `newtype` from Plew without a replacement declaration. The original goal was to create a distinct named type that requires an explicit cast to or from the original type while automatically inheriting its methods and factories.

### Decisive example

```plew
struct A {}
newtype B = A

fn f(n: A) {}
fn f(n: B) {}

impl A {
    fn g() {
        f(n: self)
    }
}

fn main() {
    val b = <B />
    b.g()
}
```

The two goals leave room for two plausible readings of `b.g()`. Preserving the original body of `A.g` calls `f(A)`. Treating the inherited method as if it had been declared on `B` calls `f(B)`. The previous specification chose `f(A)`. A rule can make the result deterministic, but a reader still needs to know the particular inheritance rule to predict the call. The example needs no generics or associated types. This was the decisive reason to remove the feature.

### Alternative considered

The closest alternative was a Go-style distinct type that inherits no implementations. Go still provides built-in operators based on the underlying type. In Plew, operators come from trait implementations, so using the original operations would require supplying implementations explicitly. The original type’s default factory would also no longer be inherited, so providing an equivalent factory would require a separate definition. Keeping an automatic `as` between the two types would still leave a special case where the conversion has no corresponding `From` implementation to identify as its source. An ordinary wrapper struct already distinguishes the types and can expose the operations, construction, and conversions its author chooses. The dedicated feature did not offer enough benefit over that wrapper.

## 日本語

`newtype` を Plew から削除し、代わりの専用宣言は設けません。当初の目的は、明示キャストが必要な別の名前付き型を作りながら、元の型のメソッドや factory を自動で引き継ぐことでした。

### 決め手になった例

```plew
struct A {}
newtype B = A

fn f(n: A) {}
fn f(n: B) {}

impl A {
    fn g() {
        f(n: self)
    }
}

fn main() {
    val b = <B />
    b.g()
}
```

二つの要望を両立させると、`b.g()` には二通りの自然な読み方が生まれます。`A.g` の本体をそのまま使うと `f(A)` が呼ばれます。継承されたメソッドを `B` に定義したものとして読むと `f(B)` が呼ばれます。旧仕様では `f(A)` に決まっていました。規則で一意に決めることはできますが、どちらが呼ばれるかを予測するには、その継承規則を知っている必要があります。ジェネリクスも関連型もない例でこの問題が現れることが、削除の決め手でした。

### 検討した代案

次点は、Go のように元の実装を引き継がず、別の型を作る案でした。Go は基底型に応じた組み込み演算を使えます。Plew の演算子は trait 実装に基づくため、元と同じ演算を使うには実装を明示する必要があります。元の型の既定 factory も継承されないため、同等の factory を用意するには別途定義が必要です。また、二つの型の間で `as` を自動的に使えるままにすると、変換の出どころを `From` 実装としてたどれない例外が残ります。通常のラッパー構造体でも型を区別でき、必要な操作・生成方法・変換を選んで公開できます。専用機能を残す利点は、そのラッパーで代替できることに比べて小さいと判断しました。
