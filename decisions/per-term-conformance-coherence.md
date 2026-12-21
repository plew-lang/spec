# Make each type term's conformance unique / 型の項ごとに準拠を一意にする

- Decision date: 2026-12-21
- References: [SE-0143 Conditional conformances — Overlapping conformances](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0143-conditional-conformances.md), [Swift compiler generics book — conformances.tex (Coherence, Future directions)](https://github.com/swiftlang/swift/tree/main/docs/Generics)

## English

### Decision

A type term, including its extension views, has at most one conformance to each complete trait instance, and that conformance is fixed where the term is written.

1. Competing conformance paths of one type are a declaration error in the module that owns the type. Two trait-to-trait edges into the same trait, or a direct impl beside an edge, are such paths. Paths whose conditions depend on type arguments are checked conservatively: they compete unless the type arguments differ structurally. No use site selects a path with `#P` any more; a trait view selects only among same-named methods.
2. An extension may override a conformance the type already has, including one derived through an edge. One extension must not create two derivations of the same conformance for one type; that is a declaration error at the extension. Two edges into the same trait inside one extension are rejected conservatively.
3. When a formed extension set contains two extensions that both provide the same conformance, the term is rejected where the set is formed. This uses the same sites as the existing per-view-set cycle check.
4. The term decides. A generic body that reaches a trait through an edge from its bound uses the edge only to know that the conformance exists. The witness it calls is the conformance of the type term bound to the parameter, including an extension override.
5. Consequently, a generic body does not reduce an associated projection through an edge to the edge's binding. A body that needs the concrete output binds it in the bound (`where T: R[Item = I64]`), and the call site checks it.
6. In a generic body, the extension set on a subject whose type the body does not know (a type parameter, an abstract projection, an abstract `Self`, or an existential) must be a subset of the set the enclosing signature gives it. This covers both writing `#Ext` and types obtained by substituting a callee's signature. A body that needs an extension declares it in the signature (`x: T#E`). Matching `K#E` against `T#E` binds `T := K`; an explicit type argument for `T` that contains `E` is an error. `#!E` in the body may remove only an extension the signature declares (in a trait-subject extension body, the extension itself counts as declared). Trait views are unaffected.

### Why

The previous rule let several paths coexist and resolved them at use. The bare use was "not conforming", and `#P` selected a path. Probes on the self-hosted compiler showed that this leaves one fact with several answers:

- The same concrete type got the P path through `viaP[T: P]` and the Q path through `viaQ[T: Q]`, with different associated outputs.
- A direct impl beside an edge had no view that selects the direct path, so the claim that a disambiguating `#` always exists was false.
- An extension override was visible to `k#E.a()` but not to a generic body that derived the trait from its bound. The compiler answered 2, 1 and "ambiguous" for the one fact `K#E: A`.
- A collision of two extensions formed inside a generic body compiled, while the same term written directly was rejected.

Plew rejects meaning that is ambiguous at the definition even when a later instantiation would make it clear. Per-term uniqueness restores that rule. It also gives one mechanism: the term is the only authority for a conformance, so instantiation reads the term's conformance instead of re-deriving it along a path.

Swift aims at the same property differently. Its compiler guarantees coherence only if there is at most one conformance per type and protocol, and SE-0143 bans overlapping conformances, citing complexity and ambiguity in dynamic casts. Under that assumption a global lookup equals the conformance the caller saw. Swift cannot enforce it across modules: retroactive conformances and library evolution can still produce overlap, which it only warns about. The Swift generics book names correctness "in the presence of overlapping conformances" as a major undertaking. It would require each lookup to be done exactly once and saved, and a generic nominal type to carry its substitution map. Plew keeps overlap only where it is explicit: an extension view in the type term. Its ownership rules place every bare path of a type in the type owner's dependency closure, so it can detect everything else as a declaration error. Plew therefore needs neither hidden evidence in type identity nor a runtime search, and it adopts Swift's current model, reading the substituted term's conformance at instantiation, with the uniqueness Swift can only assume.

### Alternatives considered

- **Keep use-site path selection and read conformances from the caller's root evidence (Swift's future direction).** This would make each instantiation consistent with what the caller admitted. However, some roots cannot be spelled as a view (the direct path), so type identity would have to carry hidden roots. Different derivations of one fact would also remain observable through different bounds. Rejected.
- **Reject at the call site a view that overrides a conformance derivable from the callee's bounds.** This would keep generic bodies reading edge paths, but it makes extension overrides unusable exactly where generic code consumes them. Rejected.
- **Forbid overriding a conformance derived through an edge.** This conflicts with the purpose of extensions: changing behavior for one type at the use site. Rejected.
- **Let a body apply an extension to a type parameter, with the body's extension taking precedence over hidden ones.** The resulting term would need an order between extensions, but extension sets are unordered and the same term written in one place is a collision. Rejected.
- **Collect the extensions a body applies into implicit call-site obligations.** The body would become part of the callee's contract without appearing in its signature, so editing a body could break callers. Rejected in favor of declaring `T#E` in the signature.

### Impact

- Spec 09: the section on selecting trait-to-trait paths with `#` is replaced by per-term uniqueness and extension overrides. The cycle check's formation sites also carry the collision check. A new section forbids view changes on abstract subjects in generic bodies. Trait views only choose among same-named methods.
- Spec 08 and 06: the existential rule's rationale is now "erasure keeps only P's witness; an edge-derived conformance can be overridden". Generic bodies use edges for existence only and do not reduce projections through them.
- Adding a bare conformance or a bare trait-to-trait edge can break compatibility: an upstream edge can make a downstream type's conformances conflict, and a type owner's new conformance can make a downstream extension declaration or view formation conflict.
- Generic code that relied on an edge's associated binding must bind the output in its bound.
- An extension cannot be applied to an existential value in a body.

### Conditions for reconsideration

- If the conservative overlap check rejects common generic or conditional impls, consider explicit disjointness evidence. Plew has no negative trait reasoning today.
- If generic code commonly needs an extension that a callee applies internally, consider a signature form that declares it. The new form must not hide the extension from the call site.

## 日本語

### 決定

型の項（拡張ビューを含む）は、完全な trait instance ごとに高々一つの準拠を持ちます。その準拠は、項を書いた位置で決まります。

1. 一つの型が持つ競合する準拠の経路は、その型を所有するモジュールで宣言時エラーです。同じトレイトへ入る二つのトレイト間準拠や、トレイト間準拠と並ぶ直接の impl がこれに当たります。型引数によって成り立つかが変わる経路は保守的に判定し、型引数の構造が異なる場合を除いて競合とみなします。使用位置で `#P` によって経路を選ぶことはなくなり、トレイトビューが選ぶのは同名メソッドの出所だけになります。
2. 拡張は、型がすでに持つ準拠を上書きできます。トレイト間準拠から導かれる準拠も対象です。一つの拡張が、ある型に同じ準拠への導出を二つ作ることはできず、その拡張の宣言時エラーです。一つの拡張の中で同じトレイトへ入る辺を二つ書くことは、保守的に拒否します。
3. 作った extension 集合の中で、二つの拡張が同じ準拠を与える場合は、集合を作った位置でその項を拒否します。報告する位置は、既存の view 集合ごとの循環検査と同じです。
4. 型の項が決めます。generic 本体が bound からトレイト間準拠を辿ってトレイトに届くとき、その辺は準拠の存在を知るためだけに使います。呼び出す witness は、型パラメータに束縛された型の項の準拠であり、拡張による上書きも含みます。
5. そのため generic 本体は、トレイト間準拠を通した関連型を、辺の impl の束縛へ還元しません。具体的な出力が必要な本体は bound で束縛し（`where T: R[Item = I64]`）、呼び出し位置で検査します。
6. generic 本体の中で、本体から型の分からない主語（型パラメータ、抽象的な射影、抽象的な `Self`、存在型）に付く extension 集合は、囲む宣言のシグネチャがその主語に与えた集合の部分集合でなければなりません。`#Ext` を書く場合も、呼び出した関数のシグネチャを置換して得た型も対象です。拡張が必要な本体は、シグネチャで宣言します（`x: T#E`）。`K#E` を `T#E` と照合すると `T := K` になり、`T` へ `E` を含む型引数を明示するとエラーです。本体の `#!E` で外せるのは、シグネチャが宣言した拡張だけです（トレイトを主語とする拡張の本体では、その拡張自身も宣言済みとして扱います）。トレイトビューには影響しません。

### 理由

これまでの規則は、複数の経路の併存を許して使用位置で解決していました。ベアの使用は「準拠しない」とし、`#P` で経路を選んでいました。セルフホストのコンパイラで試すと、一つの事実に複数の答えが出ることが分かりました。

- 同じ具体型について、`viaP[T: P]` では P 経由、`viaQ[T: Q]` では Q 経由の準拠が使われ、関連型の出力も異なっていました。
- トレイト間準拠と並ぶ直接の impl があるとき、直接の経路を選ぶビューは存在しませんでした。「経路を一意にする `#` は常に存在する」という記述は誤りでした。
- 拡張による上書きは `k#E.a()` からは見えますが、bound からトレイトを導く generic 本体からは見えませんでした。`K#E: A` という一つの事実に対して、コンパイラは 2、1、「曖昧」の三通りの答えを返していました。
- generic 本体の中で二つの拡張の衝突が作られる場合はコンパイルが通りました。同じ項を直接書くと拒否されます。

Plew は、具体化で後から明確になる場合でも、定義時点で曖昧な意味を拒否します。型の項ごとの一意性は、この規則を取り戻します。仕組みも一つになります。準拠の権威は型の項だけなので、具体化では経路を辿り直さず、項の準拠を読みます。

Swift は同じ性質を別の方法で目指しています。Swift のコンパイラが一貫性を保証できるのは、型とプロトコルの組ごとに準拠が高々一つの場合だけです。SE-0143 は、複雑さと動的キャストでの曖昧さを理由に、重なる準拠を禁止しています。この前提のもとでは、大域的な探索の結果が、呼び出し側の見た準拠と一致します。ただし Swift はモジュールをまたいでこの前提を強制できず、後付けの準拠やライブラリの進化で重なりが生じても警告にとどまります。Swift のジェネリクス解説書は、重なる準拠があっても正しく動くことを大きな課題に挙げています。そのためには、各探索をちょうど一度だけ行って保存し、generic な名前型が置換表を持つ必要があるとしています。Plew は、明示された重なり（型の項に現れる拡張ビュー）だけを残します。所有の規則により、型のベアな経路はすべて型の所有モジュールの依存閉包にあるので、それ以外を宣言時エラーとして検出できます。そのため、型の同一性に隠れた証拠を持たせることも、実行時に探索することも不要です。具体化では置換後の型の項の準拠を読む、Swift の現在の方式を採ります。Swift が前提とするしかない一意性を、Plew は検査で保証します。

### 検討した代案

- **使用位置での経路選択を残し、呼び出し側の根の証拠から準拠を読む（Swift が将来の方向として挙げる方式）。** 具体化が、呼び出し側の認めた内容と食い違わなくなります。しかし直接の経路のようにビューで書けない根があるので、型の同一性に隠れた根を持たせる必要があります。また、一つの事実の異なる導出が、bound の違いを通して観測できるまま残ります。採りませんでした。
- **呼び出される関数の bound から導ける準拠を上書きするビューを、呼び出し位置で拒否する。** generic 本体は辺の経路を読み続けられますが、generic なコードが拡張を使う場面でこそ上書きが使えなくなります。採りませんでした。
- **トレイト間準拠から導かれる準拠の上書きを禁止する。** 使用位置で型ごとに振る舞いを変えるという、拡張の目的に反します。採りませんでした。
- **本体が型パラメータに拡張を付けることを許し、本体の拡張を隠れた拡張より優先する。** できた項は拡張の間に順序を持つ必要がありますが、extension 集合は順序を持ちません。また、同じ項を一箇所で書くと衝突になります。採りませんでした。
- **本体が付ける拡張を、暗黙に呼び出し位置の検査条件へ加える。** 本体の中身がシグネチャに現れない契約になり、本体を変えると呼び出し側が壊れます。採らず、シグネチャで `T#E` を宣言する方式にしました。

### 影響

- spec 09：トレイト間準拠の経路を `#` で選ぶ節を、型の項ごとの一意性と拡張による上書きの節に置き換えました。循環検査の形成位置では、衝突も検査します。generic 本体で抽象的な主語のビューを変えることを禁じる節を加えました。トレイトビューは同名メソッドの出所だけを選びます。
- spec 08・06：存在型の規則の理由を「型消去は P の witness だけを保持し、辺から導いた準拠は上書きされ得る」に改めました。generic 本体は辺を存在の確認だけに使い、辺を通した射影を還元しません。
- ベアな準拠やトレイト間準拠の追加は、互換性を壊し得ます。上流の辺は下流の型の準拠を衝突させることがあり、型の所有者が加えた準拠は、下流の拡張の宣言や view の形成を衝突させることがあります。
- 辺の関連型の束縛に頼っていた generic なコードは、bound で出力を束縛する必要があります。
- 本体の中で存在型の値に拡張を付けることはできません。

### 再検討の条件

- 保守的な重なり判定が、よく使う generic な impl や条件付き impl を拒否するようなら、互いに重ならないことを示す明示的な根拠を検討します。現在の Plew はトレイトの否定を推論しません。
- 呼び出される関数が内部で付ける拡張を generic なコードで頻繁に必要とするなら、それを宣言するシグネチャの形を検討します。ただし、新しい形が呼び出し位置から拡張を隠してはいけません。
