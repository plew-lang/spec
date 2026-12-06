# Reject fixed where predicates / 固定された where 述語の拒否

- Decision date: 2026-12-06
- Reference: [Rust Reference — Trait and lifetime bounds](https://doc.rust-lang.org/reference/trait-bounds.html#bound.trivial)

## English

Reject each where predicate that has no dependency on a type parameter in its declaration environment. A concrete subject can still constrain a type parameter through a trait argument or an associated-type binding. Lexical Self follows the type it denotes in the declaration.

Both policies were acceptable as language rules. We chose to reject all fixed predicates because it gives the compiler a simpler design. The alternative, used by stable Rust, accepts fixed predicates when they hold and rejects them at declaration checking when they fail. That policy requires determining conformance during declaration checking, including dependencies on conditional conformances and associated types. Rejecting fixed predicates requires only classification of the resolved operands.

## 日本語

宣言の型環境にある型パラメータへ依存しない where 述語を一つずつ拒否します。主語が具体型でも、trait の型引数や関連型束縛に現れる型パラメータを制約できます。Self は宣言位置で表す型に従います。

言語仕様としてはどちらの案も許容できました。コンパイラの実装設計がより単純になるため、固定述語をすべて拒否する案を選びました。代案は、安定版 Rust のように固定の述語が成立すれば許可し、未達なら宣言の検査時に拒否する方針です。その案では宣言の検査時に、条件付き準拠や関連型への依存まで含めて準拠を確定する必要があります。固定述語を拒否する案では、解決済みの型に型パラメータへの依存があるかを調べれば足ります。
