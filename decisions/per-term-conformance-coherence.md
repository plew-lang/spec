# Make each type term's conformance unique / 型の項ごとに準拠を一意にする

- Decision date: 2026-12-21
- References: [SE-0143 Conditional conformances — Overlapping conformances](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0143-conditional-conformances.md), [Swift compiler generics book — conformances.tex (Coherence, Future directions)](https://github.com/swiftlang/swift/tree/main/docs/Generics)

## English

### Decision

A type term, including its extension views, has at most one conformance to each complete trait instance, and that conformance is fixed where the term is written.

1. Competing conformance paths of one type are a declaration error in the module that owns the type. Two trait-to-trait edges into the same trait, or a direct impl beside an edge, are such paths. Paths whose conditions depend on type arguments are checked conservatively: they compete unless the type arguments differ structurally. No use site selects a path with `#P` any more; a trait view selects only among same-named methods.
2. A conformance reached through a trait-to-trait edge cannot be replaced. An extension's direct impl, or another edge, beside it is an error. An extension may override only a bare direct conformance (`impl X as A`), at most once, and only with an impl it writes itself that targets `A`: a direct `impl X as A` or an edge `impl B as A`. An implicit replacement is an error: an extension that only adds `B` must not let a bare edge `impl B as A` compete with the type's direct `A`. Overriding the source of an edge is allowed; the edge then applies to the overriding conformance. Every conformance an override changes (the overridden one, and those reached from it through edges) must satisfy what the term's other conformances require: `trait Sub: Super[Item = Foo]` fixes `Item` for an overriding `Super`, and with `trait C: A[Item = I64]` and `impl B as A { type Item = Self.BI }`, overriding `B` must keep `BI = I64`. A view therefore keeps the conformances of its base.
3. When a formed extension set contains two extensions that both provide the same conformance, the term is rejected.
4. The term decides. A generic body calls the conformance of the type term bound to the parameter. By 2, a conformance the body derives from its bound through an edge is always that conformance.
5. A generic body uses edges like supertraits: for methods, associated projections, `for`, and satisfying a callee's `where` clause. A projection through an edge reduces to the edge's binding: under `where T: Iterator[Item = I64]`, `for x in it` gives `x: I64` through the core `impl Iterator as Iterable`. `any P` likewise uses conformances reached by bare edges out of `P`, computed from `P`'s witness. Edges inside an extension are not visible through `any P`.
6. In a generic body, the extension set on a subject whose type the body does not know (a type parameter, an abstract projection, or an abstract `Self`) must be a subset of the set the enclosing signature gives it. This covers both writing `#Ext` and types obtained by substituting a callee's signature. A body that needs an extension declares it in the signature (`x: T#E`). Matching `K#E` against `T#E` binds `T := K`; an explicit type argument for `T` that contains `E` is an error. `#!E` in the body may remove only an extension the signature declares (in a trait-subject extension body, the extension itself counts as declared). Trait views are unaffected. An extension cannot be applied to an existential value in any body: `p#E` on `p: any P` would form `H#E` for the hidden type `H`, which no site writes concretely.
7. Collisions (1–3), the override rules (2) and the per-view-set cycle check are one judgment: build the conformance table of a term (subject and extension set) and check it. The judgment is exact for a concrete subject and conservative for an abstract one, since Plew does not reason about negative trait facts. It runs at the earliest place its inputs are known: the type's owner module for the bare term; the extension declaration for `K#E` and for `Self#E` with `Self: B`, against everything visible there; and every site that forms an extension set, for combinations and for bare declarations not visible earlier. Abstract terms such as `T#E` in a signature are judged where they are written. The place decides only when an error is found, not what is an error.

### Why

The previous rule let several paths coexist and resolved them at use. The bare use was "not conforming", and `#P` selected a path. Probes on the self-hosted compiler showed that this leaves one fact with several answers:

- The same concrete type got the P path through `viaP[T: P]` and the Q path through `viaQ[T: Q]`, with different associated outputs.
- A direct impl beside an edge had no view that selects the direct path, so the claim that a disambiguating `#` always exists was false.
- An extension override was visible to `k#E.a()` but not to a generic body that derived the trait from its bound. The compiler answered 2, 1 and "ambiguous" for the one fact `K#E: A`.
- A collision of two extensions formed inside a generic body compiled, while the same term written directly was rejected.

Plew rejects meaning that is ambiguous at the definition even when a later instantiation would make it clear. Per-term uniqueness restores that rule. It also gives one mechanism: the term is the only authority for a conformance, so instantiation reads the term's conformance instead of re-deriving it along a path.

A generic body derives edge-reached conformances from its bound without seeing the extensions an argument carries. If an extension could replace such a conformance, the body's derivation and the term's conformance would differ: in method behavior, in associated types the body reduced, and for an existential that only holds `P`'s witness. Forbidding the replacement makes them equal by construction, so bodies can use edges as freely as supertraits. A direct impl is reachable from a bound only through `where T: A` or a subtrait bound, which read the term, so overriding it is safe as long as the subtrait's requirements still hold. The override must be written by the extension itself because Plew makes the source of behavior explicit: an extension that only adds `B` would otherwise change `A` through someone else's bare edge.

The same reasoning fixes the remaining cases. An override that breaks a supertrait binding, directly or through an edge from the overridden trait, would falsify `T.Item = Foo`, which a body under `where T: Sub` derives. An existential value cannot take an extension because the hidden type may come from a module the use site cannot see: a downstream `impl R as Q` can collide with the extension's `impl P as Q` in `K#E`, and neither the body nor the site that boxed `k` writes `K#E`, so only a runtime check could find it.

Swift aims at the same property differently. Its compiler guarantees coherence only if there is at most one conformance per type and protocol, and SE-0143 bans overlapping conformances, citing complexity and ambiguity in dynamic casts. Under that assumption a global lookup equals the conformance the caller saw. Swift cannot enforce it across modules: retroactive conformances and library evolution can still produce overlap, which it only warns about. The Swift generics book names correctness "in the presence of overlapping conformances" as a major undertaking. It would require each lookup to be done exactly once and saved, and a generic nominal type to carry its substitution map. Plew keeps overlap only where it is explicit: an extension view in the type term. Its ownership rules place every bare path of a type in the type owner's dependency closure, so it can detect everything else as a declaration error. Plew therefore needs neither hidden evidence in type identity nor a runtime search, and it adopts Swift's current model, reading the substituted term's conformance at instantiation, with the uniqueness Swift can only assume.

### Alternatives considered

- **Keep use-site path selection and read conformances from the caller's root evidence (Swift's future direction).** This would make each instantiation consistent with what the caller admitted. However, some roots cannot be spelled as a view (the direct path), so type identity would have to carry hidden roots. Different derivations of one fact would also remain observable through different bounds. Rejected.
- **Reject at the call site a view that overrides a conformance derivable from the callee's bounds.** This would keep generic bodies reading edge paths, but it makes extension overrides unusable exactly where generic code consumes them. Rejected.
- **Allow overriding edge-reached conformances, and let bodies use edges only to know that a conformance exists, without reducing projections through them** (an earlier draft of this decision). Generic `for` over `T: Iterator[Item = I64]` would no longer give `I64`, and opening `any P` into a body that uses an edge-derived `Q` would need the hidden term's `Q` witness, which the existential does not hold. Rejected.
- **Let generic bodies use only traits written in `where` and their supertraits, nothing reached through edges.** Sound, but `where T: Iterator` could no longer iterate with `for`. Rejected.
- **Inside a body, take an edge-derived conformance from the bound's witness whatever extensions the argument carries.** This is sound only if such a conformance never satisfies a callee's `where` or a type's constraint: `first[U: Iterable]` would return `String` where the body expects `I64`, and `Set[K#E]` would mix two `Hash` conformances. The same value would also behave differently inside and outside the body. Rejected.
- **Allow overriding edges and edge-reached conformances now, if the override keeps the associated bindings bodies derive and existentials capture edge-derived witnesses at erasure.** Only method bodies could change, and demand is low. It can be added later without breaking programs. Not adopted now.
- **Let an override that breaks a supertrait binding make the view lose the subtrait conformance.** A body over `T#E` with `where T: Sub` could no longer rely on its view keeping `Sub`. Rejected.
- **Check bare-versus-extension collisions on abstract subjects only at concrete sites.** This would accept `T#E` in a signature that the conservative judgment rejects, so it changes what is an error rather than when it is found. Rejected in favor of one judgment at the earliest place.
- **Let a body apply an extension to a type parameter, with the body's extension taking precedence over hidden ones.** The resulting term would need an order between extensions, but extension sets are unordered and the same term written in one place is a collision. Rejected.
- **Collect the extensions a body applies into implicit call-site obligations.** The body would become part of the callee's contract without appearing in its signature, so editing a body could break callers. Rejected in favor of declaring `T#E` in the signature.

### Impact

- Spec 09: the section on selecting trait-to-trait paths with `#` is replaced by per-term uniqueness and extension overrides, and a section on where the one judgment runs. A new section forbids view changes on abstract subjects in generic bodies and on existential values. Trait views only choose among same-named methods.
- Spec 08 and 06: generic bodies use edges like supertraits and reduce projections through them. `any P` uses conformances reached by bare edges out of `P`; spec 08's `probe` example is now valid.
- Adding a bare conformance or a bare trait-to-trait edge can break compatibility: an upstream edge can make a downstream type's conformances conflict, and a type owner's new conformance can make a downstream extension declaration or view formation conflict.
- An extension cannot change the behavior of an edge-reached conformance, such as the `Iterable` of an `Iterator`; a differently named method expresses it. An extension edge into a trait that another trait already reaches by a visible bare edge is rejected conservatively.

### Conditions for reconsideration

- If the conservative overlap check rejects common generic or conditional impls, or common extension edges into widely targeted traits, consider explicit disjointness evidence. Plew has no negative trait reasoning today.
- If overriding edge-reached conformances turns out to be needed, add it under the conditions above: the override keeps the associated bindings bodies derive through the edge, and existentials capture edge-derived witnesses at erasure. Bare edges out of `P` are closed in `P`'s dependency closure, so the set is known statically.
- If generic code commonly needs an extension that a callee applies internally, consider a signature form that declares it. The new form must not hide the extension from the call site.

## 日本語

### 決定

型の項（拡張ビューを含む）は、完全な trait instance ごとに高々一つの準拠を持ちます。その準拠は、項を書いた位置で決まります。

1. 一つの型が持つ競合する準拠の経路は、その型を所有するモジュールで宣言時エラーです。同じトレイトへ入る二つのトレイト間準拠や、トレイト間準拠と並ぶ直接の impl がこれに当たります。型引数によって成り立つかが変わる経路は保守的に判定し、型引数の構造が異なる場合を除いて競合とみなします。使用位置で `#P` によって経路を選ぶことはなくなり、トレイトビューが選ぶのは同名メソッドの出所だけになります。
2. トレイト間準拠で届く準拠は差し替えられません。拡張の直接の impl や別の辺を並べるとエラーです。拡張が上書きできるのはベアの直接の準拠（`impl X as A`）だけで、一度だけ、しかも拡張自身が `A` を対象とする impl（直接の `impl X as A` か辺 `impl B as A`）を書いた場合に限ります。暗黙の差し替えはエラーです。`B` を足しただけの拡張が、ベアの辺 `impl B as A` を型の直接の `A` と並べてはいけません。辺の元になる準拠の上書きは構いません。辺は上書き後の準拠に当たります。上書きによって変わる準拠（上書きした準拠と、そこから辺で届く準拠）は、項の他の準拠が課す条件を満たさなければなりません。`trait Sub: Super[Item = Foo]` は、上書きする `Super` の `Item` を固定します。`trait C: A[Item = I64]` と `impl B as A { type Item = Self.BI }` があれば、`B` の上書きは `BI = I64` を保たなければなりません。そのため、拡張ビューは元の項の準拠を保ちます。
3. 作った extension 集合の中で、二つの拡張が同じ準拠を与える場合は、その項を拒否します。
4. 型の項が決めます。generic 本体が呼ぶのは、型パラメータに束縛された型の項の準拠です。2 により、本体が bound から辺で導いた準拠は、常にその準拠と一致します。
5. generic 本体は、辺を上位トレイトと同じように使います。メソッド、関連型の射影、`for`、呼び出す関数の `where` の充足のどれにも使えます。辺を通した射影は辺の束縛へ還元します。`where T: Iterator[Item = I64]` では、core の `impl Iterator as Iterable` を通して `for x in it` の `x` が `I64` になります。`any P` も同様に、`P` から出るベアの辺で届く準拠を、`P` の witness から作って使います。拡張の中の辺は `any P` からは見えません。
6. generic 本体の中で、本体から型の分からない主語（型パラメータ、抽象的な射影、抽象的な `Self`）に付く extension 集合は、囲む宣言のシグネチャがその主語に与えた集合の部分集合でなければなりません。`#Ext` を書く場合も、呼び出した関数のシグネチャを置換して得た型も対象です。拡張が必要な本体は、シグネチャで宣言します（`x: T#E`）。`K#E` を `T#E` と照合すると `T := K` になり、`T` へ `E` を含む型引数を明示するとエラーです。本体の `#!E` で外せるのは、シグネチャが宣言した拡張だけです（トレイトを主語とする拡張の本体では、その拡張自身も宣言済みとして扱います）。トレイトビューには影響しません。存在型の値には、どの本体でも拡張を付けられません。`p: any P` に対する `p#E` は、隠れた型 `H` について、どこにも具体的に書かれない `H#E` を作るからです。
7. 衝突（1〜3）、上書きの規則（2）、view 集合ごとの循環検査は、一つの判定です。項（主語と extension 集合）の準拠表を作って確かめます。判定は、主語が具体的なら正確に、抽象的なら保守的に行います。Plew はトレイトの否定を推論しないからです。判定は、入力がそろう最も早い位置で行います。拡張のない項は型の所有モジュールで、`K#E` と `Self#E`（`Self: B`）はそこから見える全てに対して拡張の宣言で、拡張の組み合わせとそれまで見えなかったベアの宣言は extension 集合を形成する全ての位置で判定します。シグネチャの `T#E` のような抽象的な項も、書いた位置で判定します。位置が決めるのはエラーがいつ分かるかだけで、何がエラーかではありません。

### 理由

これまでの規則は、複数の経路の併存を許して使用位置で解決していました。ベアの使用は「準拠しない」とし、`#P` で経路を選んでいました。セルフホストのコンパイラで試すと、一つの事実に複数の答えが出ることが分かりました。

- 同じ具体型について、`viaP[T: P]` では P 経由、`viaQ[T: Q]` では Q 経由の準拠が使われ、関連型の出力も異なっていました。
- トレイト間準拠と並ぶ直接の impl があるとき、直接の経路を選ぶビューは存在しませんでした。「経路を一意にする `#` は常に存在する」という記述は誤りでした。
- 拡張による上書きは `k#E.a()` からは見えますが、bound からトレイトを導く generic 本体からは見えませんでした。`K#E: A` という一つの事実に対して、コンパイラは 2、1、「曖昧」の三通りの答えを返していました。
- generic 本体の中で二つの拡張の衝突が作られる場合はコンパイルが通りました。同じ項を直接書くと拒否されます。

Plew は、具体化で後から明確になる場合でも、定義時点で曖昧な意味を拒否します。型の項ごとの一意性は、この規則を取り戻します。仕組みも一つになります。準拠の権威は型の項だけなので、具体化では経路を辿り直さず、項の準拠を読みます。

generic 本体は、引数が持つ拡張を見ないまま、bound から辺で届く準拠を導きます。拡張がその準拠を差し替えられると、本体の導いたものと型の項の準拠が食い違います。メソッドの振る舞いも、本体が還元した関連型も、P の witness しか持たない存在型も食い違います。差し替えを禁じれば両者は構成上一致し、本体は辺を上位トレイトと同じように自由に使えます。直接の impl は、bound からは `where T: A` か下位トレイトの bound を通してしか届かず、そこでは型の項を読むので、下位トレイトの条件を満たす限り上書きしても安全です。上書きを拡張自身が書いた impl に限るのは、Plew が振る舞いの出どころを明示するからです。そうしないと、`B` を足しただけの拡張が、他人のベアの辺を通して `A` を変えてしまいます。

残る場合も同じ理由で決まります。上位トレイトの束縛を、直接または上書きした trait からの辺を通して破る上書きは、`where T: Sub` の本体が導く `T.Item = Foo` を偽にします。存在型の値に拡張を付けられないのは、隠れた型が使用位置から見えないモジュールで定義され得るからです。下流の `impl R as Q` が、`K#E` の中で拡張の `impl P as Q` と衝突し得ますが、本体も `k` を包んだ位置も `K#E` を書かないので、実行時に検査するしかありません。

Swift は同じ性質を別の方法で目指しています。Swift のコンパイラが一貫性を保証できるのは、型とプロトコルの組ごとに準拠が高々一つの場合だけです。SE-0143 は、複雑さと動的キャストでの曖昧さを理由に、重なる準拠を禁止しています。この前提のもとでは、大域的な探索の結果が、呼び出し側の見た準拠と一致します。ただし Swift はモジュールをまたいでこの前提を強制できず、後付けの準拠やライブラリの進化で重なりが生じても警告にとどまります。Swift のジェネリクス解説書は、重なる準拠があっても正しく動くことを大きな課題に挙げています。そのためには、各探索をちょうど一度だけ行って保存し、generic な名前型が置換表を持つ必要があるとしています。Plew は、明示された重なり（型の項に現れる拡張ビュー）だけを残します。所有の規則により、型のベアな経路はすべて型の所有モジュールの依存閉包にあるので、それ以外を宣言時エラーとして検出できます。そのため、型の同一性に隠れた証拠を持たせることも、実行時に探索することも不要です。具体化では置換後の型の項の準拠を読む、Swift の現在の方式を採ります。Swift が前提とするしかない一意性を、Plew は検査で保証します。

### 検討した代案

- **使用位置での経路選択を残し、呼び出し側の根の証拠から準拠を読む（Swift が将来の方向として挙げる方式）。** 具体化が、呼び出し側の認めた内容と食い違わなくなります。しかし直接の経路のようにビューで書けない根があるので、型の同一性に隠れた根を持たせる必要があります。また、一つの事実の異なる導出が、bound の違いを通して観測できるまま残ります。採りませんでした。
- **呼び出される関数の bound から導ける準拠を上書きするビューを、呼び出し位置で拒否する。** generic 本体は辺の経路を読み続けられますが、generic なコードが拡張を使う場面でこそ上書きが使えなくなります。採りませんでした。
- **辺で届く準拠の上書きを許し、本体は辺を準拠の存在の確認だけに使い、辺を通した射影を還元しない**（この決定の初期案）。`T: Iterator[Item = I64]` に対する generic な `for` が `I64` を返さなくなります。また、辺で導いた `Q` を使う本体へ `any P` を開いて渡すと、隠れた項の `Q` の witness が必要ですが、存在型はそれを持ちません。採りませんでした。
- **generic 本体で使えるのは `where` に書いたトレイトとその上位トレイトだけとし、辺で届くものは使えなくする。** 健全ですが、`where T: Iterator` で `for` が書けなくなります。採りませんでした。
- **本体の中では、辺で導いた準拠を、引数の拡張にかかわらず bound の witness から作る。** 健全なのは、その準拠で呼び出す関数の `where` や型の制約を満たさない場合だけです。`first[U: Iterable]` は本体が `I64` と見なす位置に `String` を返し、`Set[K#E]` には二つの `Hash` 準拠が混ざります。同じ値の振る舞いが本体の内外で変わることにもなります。採りませんでした。
- **辺と辺で届く準拠の上書きを今から許す。上書きは本体が導く関連型の束縛を保ち、存在型は包む時点で辺から導いた witness を保持する。** 変えられるのはメソッドの本体だけで、需要も少なく見込まれます。後から追加しても既存のプログラムは壊れません。今は採りません。
- **上位トレイトの束縛を破る上書きを許し、そのビューは下位トレイトの準拠を失うとする。** `where T: Sub` で `T#E` を受ける本体が、ビューが `Sub` を保つことに頼れなくなります。採りませんでした。
- **抽象的な主語でのベアの準拠と拡張の衝突は、具体的な位置だけで検査する。** 保守的な判定が拒否するシグネチャの `T#E` を受理することになり、エラーが分かる時期ではなく、何がエラーかを変えてしまいます。採らず、一つの判定を最も早い位置で行う形にしました。
- **本体が型パラメータに拡張を付けることを許し、本体の拡張を隠れた拡張より優先する。** できた項は拡張の間に順序を持つ必要がありますが、extension 集合は順序を持ちません。また、同じ項を一箇所で書くと衝突になります。採りませんでした。
- **本体が付ける拡張を、暗黙に呼び出し位置の検査条件へ加える。** 本体の中身がシグネチャに現れない契約になり、本体を変えると呼び出し側が壊れます。採らず、シグネチャで `T#E` を宣言する方式にしました。

### 影響

- spec 09：トレイト間準拠の経路を `#` で選ぶ節を、型の項ごとの一意性と拡張による上書きの節、一つの判定を行う位置の節に置き換えました。generic 本体で抽象的な主語のビューを変えること、存在型の値に拡張を付けることを禁じる節を加えました。トレイトビューは同名メソッドの出所だけを選びます。
- spec 08・06：generic 本体は辺を上位トレイトと同じように使い、辺を通した射影を還元します。`any P` は `P` から出るベアの辺で届く準拠を使え、spec 08 の `probe` の例は OK になりました。
- ベアな準拠やトレイト間準拠の追加は、互換性を壊し得ます。上流の辺は下流の型の準拠を衝突させることがあり、型の所有者が加えた準拠は、下流の拡張の宣言や view の形成を衝突させることがあります。
- 拡張は、辺で届く準拠（`Iterator` の `Iterable` など）の振る舞いを変えられません。別の名前のメソッドで表します。別のトレイトから見えるベアの辺がすでに届いているトレイトへの拡張の辺は、保守的に拒否されます。

### 再検討の条件

- 保守的な重なり判定が、よく使う generic な impl や条件付き impl、よく対象になるトレイトへの拡張の辺を拒否するようなら、互いに重ならないことを示す明示的な根拠を検討します。現在の Plew はトレイトの否定を推論しません。
- 辺で届く準拠の上書きが必要になったら、上の条件で追加します。上書きは本体が辺で導く関連型の束縛を保ち、存在型は包む時点で辺から導いた witness を保持します。`P` から出るベアの辺は `P` の依存閉包の中で閉じているので、その集合は静的に分かります。
- 呼び出される関数が内部で付ける拡張を generic なコードで頻繁に必要とするなら、それを宣言するシグネチャの形を検討します。ただし、新しい形が呼び出し位置から拡張を隠してはいけません。
