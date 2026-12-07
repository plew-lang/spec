# Scope extern declaration collisions to the module / extern 宣言の衝突検査をモジュール内に限定

- Decision date: 2026-12-07
- Specification: [Module system and C integration](../spec/04-execution/15-modules.md#externc-関数の同名宣言)

## English

A Plew module may declare a given C function name once. Different modules can declare the same name independently. A C import and a same-named ordinary Plew function can coexist when the ordinary overload rules distinguish their calls. Duplicate external definitions still follow the `expose` rules.

Each binding author is responsible for matching the foreign implementation. We considered validating all imported signatures across the selected target, or comparing only the imports used together. Module-local declaration checking keeps one module's acceptance independent of another module's FFI declarations. Code generation and linking can diagnose incompatible physical references when they must share a symbol. A future linter can compare module declarations and report likely binding mistakes, including differences that happen to share a machine representation.

## 日本語

一つのPlewモジュールでは同じ名前のC関数を一度だけ宣言できます。別モジュールでは同じ名前を独立に宣言できます。C関数の宣言と同名の通常Plew関数は、通常のオーバーロード規則で呼び出しを区別できれば共存できます。外部定義の重複には `expose` の規則を適用します。

外部実装との整合は各バインディングの作者が担います。代案として、対象全体の外部宣言を照合する方法と、一緒に使われる宣言だけを照合する方法を検討しました。宣言検査をモジュール内に限定すると、他モジュールのFFI宣言によって当該モジュールの宣言の受理が変わりません。実際に同じシンボルを使う物理ABIの不一致は、コード生成やリンクで検出できます。たまたま機械表現が一致する型の違いなど、バインディングの誤りをモジュール間で調べる機能は将来のlinterの候補です。
