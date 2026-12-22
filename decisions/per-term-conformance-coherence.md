# Make each type term's conformance unique / 型の項ごとに準拠を一意にする

- Decision date: 2026-12-22
- References: [SE-0143 Conditional conformances — Overlapping conformances](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0143-conditional-conformances.md), [Swift compiler generics book — conformances.tex (Coherence, Future directions)](https://github.com/swiftlang/swift/tree/main/docs/Generics)

## English

### Decision

A type term, including its extension views, has at most one conformance to each complete trait instance, and that conformance is fixed where the term is written.

1. Competing conformance paths of one type are a declaration error in the module that owns the type. Two trait-to-trait edges into the same trait, or a direct impl beside an edge, are such paths. Paths whose conditions depend on type arguments are checked conservatively: they compete unless the type arguments differ structurally. No use site selects a path with `#P` any more; a trait view selects only among same-named methods.
2. A conformance reached through a trait-to-trait edge cannot be replaced. An extension's direct impl, or another edge, beside it is an error. An extension may override only a bare direct conformance (`impl X as A`), at most once, and only with an impl it writes itself that targets `A`: a direct `impl X as A` or an edge `impl B as A`. An implicit replacement is an error: an extension that only adds `B` must not let a bare edge `impl B as A` compete with the type's direct `A`. Overriding the source of an edge is allowed; the edge then applies to the overriding conformance. Every conformance an override changes (the overridden one, and those reached from it through edges) must satisfy what the term's other conformances require: `trait Sub: Super[Item = Foo]` fixes `Item` for an overriding `Super`, and with `trait C: A[Item = I64]` and `impl B as A { type Item = Self.BI }`, overriding `B` must keep `BI = I64`. A view therefore keeps the conformances of its base.
3. When a formed extension set contains two extensions that both provide the same conformance, the term is rejected.
4. The term decides. A generic body calls the conformance of the type term bound to the parameter. By 2, a conformance the body derives from its bound through an edge is always that conformance.
5. A generic body uses edges like supertraits: for methods, associated projections, `for`, and satisfying a callee's `where` clause. A projection through an edge reduces to the edge's binding: under `where T: Iterator[Item = I64]`, `for x in it` gives `x: I64` through the core `impl Iterator as Iterable`. `any P` likewise uses conformances reached by bare edges out of `P`, computed from `P`'s witness. Edges inside an extension are not visible through `any P`.
6. Type parameters and extensions do not combine. No type that contains an abstract subject (a type parameter, an abstract associated projection, or the abstract `Self` of a body) carries an extension set: not in signatures (`x: T#E`, `-> Array[T#E]`), bodies (`x#E`, `x#!E`), annotations, generic type fields (`Set[T#ById]`) or explicit type arguments, and not as `Array[T]#E`. An existential value cannot take an extension either (`p#E` on `p: any P`). Extensions pass through type parameters only as part of concrete types written elsewhere: `g(x: k#E)` binds `T := K#E`. Inside an impl of extension `E`, `Self` carries `E` implicitly: for a type subject it is the subject with `E` (other extensions on the caller's term are invisible), for a trait subject the term the impl applies to, known only through the bound. `self#!E` is written only where `Self` is concrete (`impl K` in `E`). One extension cannot contain both an impl whose subject contains a type parameter (`impl[T] Box[T]`) and an impl that may override a bare direct conformance of a term that subject can match (`impl Box[I64] as P`). Trait views (`T#P`) are unaffected.
7. Collisions (1–3), the override rules (2) and the per-view-set cycle check are one judgment: build the conformance table of a term (subject and extension set) and check it. By 6, every term with an extension set is concrete and written at some site, so the judgment there is exact. It runs at the earliest place its inputs are known: the type's owner module for the bare term (overlapping generic or conditional bare paths are checked conservatively, as in 1); the extension declaration; and every site that writes an extension set, for combinations and for declarations not visible earlier. At the extension declaration, an impl with a concrete subject is judged exactly against everything visible there; an impl whose subject is abstract or contains a type parameter is rejected only for what fails for every subject it can apply to. A collision that arises only for some subjects (an extension's `impl P as Q` beside a visible bare `impl R as Q`) is judged where a term such as `k#E` is written. Substituting a type argument forms no new extension set. The place decides only when an error is found, not what is an error.

### Why

The previous rule let several paths coexist and resolved them at use. The bare use was "not conforming", and `#P` selected a path. Probes on the self-hosted compiler showed that this leaves one fact with several answers:

- The same concrete type got the P path through `viaP[T: P]` and the Q path through `viaQ[T: Q]`, with different associated outputs.
- A direct impl beside an edge had no view that selects the direct path, so the claim that a disambiguating `#` always exists was false.
- An extension override was visible to `k#E.a()` but not to a generic body that derived the trait from its bound. The compiler answered 2, 1 and "ambiguous" for the one fact `K#E: A`.
- A collision of two extensions formed inside a generic body compiled, while the same term written directly was rejected.

Plew rejects meaning that is ambiguous at the definition even when a later instantiation would make it clear. Per-term uniqueness restores that rule. It also gives one mechanism: the term is the only authority for a conformance, so instantiation reads the term's conformance instead of re-deriving it along a path.

A generic body derives edge-reached conformances from its bound without seeing the extensions an argument carries. If an extension could replace such a conformance, the body's derivation and the term's conformance would differ: in method behavior, in associated types the body reduced, and for an existential that only holds `P`'s witness. Forbidding the replacement makes them equal by construction, so bodies can use edges as freely as supertraits. A direct impl is reachable from a bound only through `where T: A` or a subtrait bound, which read the term, so overriding it is safe as long as the subtrait's requirements still hold. The override must be written by the extension itself because Plew makes the source of behavior explicit: an extension that only adds `B` would otherwise change `A` through someone else's bare edge.

The same reasoning fixes the remaining cases. An override that breaks a supertrait binding, directly or through an edge from the overridden trait, would falsify `T.Item = Foo`, which a body under `where T: Sub` derives. An existential value cannot take an extension because the hidden type may come from a module the use site cannot see: a downstream `impl R as Q` can collide with the extension's `impl P as Q` in `K#E`, and neither the body nor the site that boxed `k` writes `K#E`, so only a runtime check could find it.

Type parameters and extensions that can be freely attached and removed do not fit together, for two reasons. A body that adds `E` to `T := K#F` forms `K#F#E` at each instantiation; the declaration does not know `F` and the caller does not see `E`, so no site can judge collisions or cycles in it. A signature `T#E` fails in another way: when `E` overrides one of `K`'s direct conformances, the bounds and projections of `T` stop holding for `T#E` (with `where T: P[Item = I64]` and `E` overriding `K`'s `P` with `Item = String`, a value of `T#E` would yield `String` where the body expects `I64`). Banning both leaves extensions as plain parts of concrete types, judged exactly where written. Generic code still consumes extension-provided conformances through ordinary bounds, because the term decides (4); to use an extension's added methods generically, the extension states them as a conformance to a trait, and the function bounds on that trait. The same two problems reappear inside an extension's own impls when the subject is abstract or generic. Removing `E` from a trait-subject `self` can drop the very conformance the body relies on, because the bound `Self: N` may come from `E` itself, or change associated types `E` overrides; so `self#!E` is written only where `Self` is concrete, which already lets an override of a concrete type call the method it shadows. A generic body such as `impl[T] Box[T] { fn get() -> T { return self.first() } }` reads `Box[T]#E`'s `P` as the bare `impl[T] Box[T] as P` (`Item = T`), which is wrong for `Box[I64]#E` when the same extension overrides `Box[I64]`'s `P`; Rust's specialization has the same problem. Plew forbids that combination in one extension. Split into two extensions it is sound, because a type-subject body never sees other extensions.

Because every term that carries an extension is concrete, an extension declaration need not guess which subjects it will meet. An extension is applied explicitly, and a collision that only some subjects would hit affects only terms that someone writes; it is judged exactly there.

Swift aims at the same property differently. Its compiler guarantees coherence only if there is at most one conformance per type and protocol, and SE-0143 bans overlapping conformances, citing complexity and ambiguity in dynamic casts. Under that assumption a global lookup equals the conformance the caller saw. Swift cannot enforce it across modules: retroactive conformances and library evolution can still produce overlap, which it only warns about. The Swift generics book names correctness "in the presence of overlapping conformances" as a major undertaking. It would require each lookup to be done exactly once and saved, and a generic nominal type to carry its substitution map. Plew keeps overlap only where it is explicit: an extension view in the type term. Its ownership rules place every bare path of a type in the type owner's dependency closure, so it can detect everything else as a declaration error. Plew therefore needs neither hidden evidence in type identity nor a runtime search, and it adopts Swift's current model, reading the substituted term's conformance at instantiation, with the uniqueness Swift can only assume.

### Alternatives considered

- **Keep use-site path selection and read conformances from the caller's root evidence (Swift's future direction).** This would make each instantiation consistent with what the caller admitted. However, some roots cannot be spelled as a view (the direct path), so type identity would have to carry hidden roots. Different derivations of one fact would also remain observable through different bounds. Rejected.
- **Reject at the call site a view that overrides a conformance derivable from the callee's bounds.** This would keep generic bodies reading edge paths, but it makes extension overrides unusable exactly where generic code consumes them. Rejected.
- **Allow overriding edge-reached conformances, and let bodies use edges only to know that a conformance exists, without reducing projections through them** (an earlier draft of this decision). Generic `for` over `T: Iterator[Item = I64]` would no longer give `I64`, and opening `any P` into a body that uses an edge-derived `Q` would need the hidden term's `Q` witness, which the existential does not hold. Rejected.
- **Let generic bodies use only traits written in `where` and their supertraits, nothing reached through edges.** Sound, but `where T: Iterator` could no longer iterate with `for`. Rejected.
- **Inside a body, take an edge-derived conformance from the bound's witness whatever extensions the argument carries.** This is sound only if such a conformance never satisfies a callee's `where` or a type's constraint: `first[U: Iterable]` would return `String` where the body expects `I64`, and `Set[K#E]` would mix two `Hash` conformances. The same value would also behave differently inside and outside the body. Rejected.
- **Allow overriding edges and edge-reached conformances now, if the override keeps the associated bindings bodies derive and existentials capture edge-derived witnesses at erasure.** Only method bodies could change, and demand is low. It can be added later without breaking programs. Not adopted now.
- **Let an override that breaks a supertrait binding make the view lose the subtrait conformance.** Adding a view would silently remove a conformance of its base, and the error would surface far from the override, where `k#E` meets a `where T: Sub`. Rejected.
- **Allow `T#E` in signatures.** A body would need either to assume that `T#E` keeps the projections of `T`, which a call site must then check for `K#E` (an additive relaxation, not adopted now), or to treat every projection of a trait `E` may override as unknown, so that `for` over `T#E` loses its element type even when `E` only adds a method. Neither is needed for the main use, passing `k#E` to a bounded `T`. Rejected for now.
- **Allow each extension only one subject (one trait or one type).** This removes cycles inside one bundle and mixed-subject cases, but overrides, collisions of several extensions, extension-versus-bare-edge collisions and implicit replacements all involve single impls, and grouping related conformances in one extension would be lost. Rejected.
- **Judge an extension declaration conservatively, assuming that an abstract subject may conform to anything.** It rejects an extension edge into a trait that another trait reaches by a visible bare edge, and an extension that overrides a type's direct conformance beside a trait-subject part reaching the same trait, although the only terms that hit the collision are written somewhere and judged exactly there. Rejected.
- **Allow `self#!E` in every impl of `E`, including trait-subject and generic-subject impls.** Removal is monotone for collisions, but the body would assume the bound and the projections still hold after removal, which fails when `E` itself provided or overrode them. Rejected.
- **In a generic-subject impl of `E`, treat projections of traits that `E` may override for a matching subject as unknown.** Sound, but the natural body stops compiling for a reason that is hard to see. Rejected in favor of a declaration error on the combination.
- **Let a body apply an extension to a type parameter, with the body's extension taking precedence over hidden ones.** The resulting term would need an order between extensions, but extension sets are unordered and the same term written in one place is a collision. Rejected.
- **Collect the extensions a body applies into implicit call-site obligations.** The body would become part of the callee's contract without appearing in its signature, so editing a body could break callers. Rejected.

### Impact

- Spec 09: the section on selecting trait-to-trait paths with `#` is replaced by per-term uniqueness and extension overrides, and a section on where the one judgment runs. A new section forbids extension sets on types containing type parameters and on existential values, with `self#!E` in an extension's own impls as the one exception. Trait views only choose among same-named methods.
- Spec 08 and 06: generic bodies use edges like supertraits and reduce projections through them. `any P` uses conformances reached by bare edges out of `P`; spec 08's `probe` example is now valid.
- Adding a bare conformance or a bare trait-to-trait edge can break compatibility: an upstream edge can make a downstream type's conformances conflict, and a type owner's new conformance can make a downstream extension declaration or view formation conflict.
- An extension cannot change the behavior of an edge-reached conformance, such as the `Iterable` of an `Iterator`; a differently named method expresses it.
- Generic code cannot apply an extension to a type parameter. Inherent-style methods an extension adds to a trait are usable only on concrete terms, or generically once stated as a conformance to a trait; a signature cannot relate two views of one base type (`Set[T#ById]` to `Set[T#ByName]`); a function demands a trait, not a particular extension. Trait-subject and generic-subject extension impls cannot call the method they shadow, and an extension that overrides a conformance for a concrete instance must keep its generic impls of that type in another extension.

### Conditions for reconsideration

- If the conservative overlap check of bare paths rejects common generic or conditional impls, consider explicit disjointness evidence. Plew has no negative trait reasoning today.
- If overriding edge-reached conformances turns out to be needed, add it under the conditions above: the override keeps the associated bindings bodies derive through the edge, and existentials capture edge-derived witnesses at erasure. Bare edges out of `P` are closed in `P`'s dependency closure, so the set is known statically.
- If generic code commonly needs to apply an extension to a type parameter, consider allowing `T#E` in signatures with a call-site check that `K#E` keeps every bound and projection of `T`. The form must not hide the extension from the call site.

## 日本語

### 決定

型の項（拡張ビューを含む）は、完全な trait instance ごとに高々一つの準拠を持ちます。その準拠は、項を書いた位置で決まります。

1. 一つの型が持つ競合する準拠の経路は、その型を所有するモジュールで宣言時エラーです。同じトレイトへ入る二つのトレイト間準拠や、トレイト間準拠と並ぶ直接の impl がこれに当たります。型引数によって成り立つかが変わる経路は保守的に判定し、型引数の構造が異なる場合を除いて競合とみなします。使用位置で `#P` によって経路を選ぶことはなくなり、トレイトビューが選ぶのは同名メソッドの出所だけになります。
2. トレイト間準拠で届く準拠は差し替えられません。拡張の直接の impl や別の辺を並べるとエラーです。拡張が上書きできるのはベアの直接の準拠（`impl X as A`）だけで、一度だけ、しかも拡張自身が `A` を対象とする impl（直接の `impl X as A` か辺 `impl B as A`）を書いた場合に限ります。暗黙の差し替えはエラーです。`B` を足しただけの拡張が、ベアの辺 `impl B as A` を型の直接の `A` と並べてはいけません。辺の元になる準拠の上書きは構いません。辺は上書き後の準拠に当たります。上書きによって変わる準拠（上書きした準拠と、そこから辺で届く準拠）は、項の他の準拠が課す条件を満たさなければなりません。`trait Sub: Super[Item = Foo]` は、上書きする `Super` の `Item` を固定します。`trait C: A[Item = I64]` と `impl B as A { type Item = Self.BI }` があれば、`B` の上書きは `BI = I64` を保たなければなりません。そのため、拡張ビューは元の項の準拠を保ちます。
3. 作った extension 集合の中で、二つの拡張が同じ準拠を与える場合は、その項を拒否します。
4. 型の項が決めます。generic 本体が呼ぶのは、型パラメータに束縛された型の項の準拠です。2 により、本体が bound から辺で導いた準拠は、常にその準拠と一致します。
5. generic 本体は、辺を上位トレイトと同じように使います。メソッド、関連型の射影、`for`、呼び出す関数の `where` の充足のどれにも使えます。辺を通した射影は辺の束縛へ還元します。`where T: Iterator[Item = I64]` では、core の `impl Iterator as Iterable` を通して `for x in it` の `x` が `I64` になります。`any P` も同様に、`P` から出るベアの辺で届く準拠を、`P` の witness から作って使います。拡張の中の辺は `any P` からは見えません。
6. 型パラメータと拡張は組み合わせません。抽象的な主語（型パラメータ、抽象的な関連型射影、本体の抽象的な `Self`）を含む型は、extension 集合を持ちません。シグネチャ（`x: T#E`、`-> Array[T#E]`）、本体（`x#E`、`x#!E`）、型注釈、generic な型のフィールド（`Set[T#ById]`）、明示した型引数のどこでも、`Array[T]#E` の形でも書けません。存在型の値にも拡張を付けられません（`p: any P` に対する `p#E`）。拡張は、別の位置で具体的に書かれた型の一部としてだけ型パラメータを通ります。`g(x: k#E)` なら `T := K#E` です。拡張 `E` の impl の中の `Self` は、暗黙に `E` を含みます。型が主語なら主語に `E` を当てたもので（呼び出し側の項が持つ他の拡張は見えません）、トレイトが主語なら impl が当たる項で、bound を通してだけ分かります。`self#!E` は `Self` が具体的な場合（`E` の中の `impl K`）だけ書けます。一つの拡張に、型パラメータを含む主語の impl（`impl[T] Box[T]`）と、その主語に当てはまり得る項のベアの直接の準拠を上書きし得る impl（`impl Box[I64] as P`）を同居させることはできません。トレイトビュー（`T#P`）には影響しません。
7. 衝突（1〜3）、上書きの規則（2）、view 集合ごとの循環検査は、一つの判定です。項（主語と extension 集合）の準拠表を作って確かめます。6 により、extension 集合を持つ項は必ず具体的で、どこかの位置で書かれるので、そこで正確に判定できます。判定は、入力がそろう最も早い位置で行います。拡張のない項は型の所有モジュールで判定します（generic な経路や条件付きの経路の重なりは、1 のとおり保守的に判定します）。次に拡張の宣言で、最後に extension 集合を書く全ての位置で、拡張の組み合わせとそれまで見えなかった宣言を判定します。拡張の宣言では、主語が具体的な impl はそこから見える全てに対して正確に判定し、主語が抽象的な impl や型パラメータを含む impl は、当たり得るどの主語でもエラーになるものだけを拒否します。一部の主語でだけ起きる衝突（拡張の `impl P as Q` と、見えるベアの `impl R as Q`）は、`k#E` のような項を書いた位置で判定します。型引数の置換は新しい extension 集合を作りません。位置が決めるのはエラーがいつ分かるかだけで、何がエラーかではありません。

### 理由

これまでの規則は、複数の経路の併存を許して使用位置で解決していました。ベアの使用は「準拠しない」とし、`#P` で経路を選んでいました。セルフホストのコンパイラで試すと、一つの事実に複数の答えが出ることが分かりました。

- 同じ具体型について、`viaP[T: P]` では P 経由、`viaQ[T: Q]` では Q 経由の準拠が使われ、関連型の出力も異なっていました。
- トレイト間準拠と並ぶ直接の impl があるとき、直接の経路を選ぶビューは存在しませんでした。「経路を一意にする `#` は常に存在する」という記述は誤りでした。
- 拡張による上書きは `k#E.a()` からは見えますが、bound からトレイトを導く generic 本体からは見えませんでした。`K#E: A` という一つの事実に対して、コンパイラは 2、1、「曖昧」の三通りの答えを返していました。
- generic 本体の中で二つの拡張の衝突が作られる場合はコンパイルが通りました。同じ項を直接書くと拒否されます。

Plew は、具体化で後から明確になる場合でも、定義時点で曖昧な意味を拒否します。型の項ごとの一意性は、この規則を取り戻します。仕組みも一つになります。準拠の権威は型の項だけなので、具体化では経路を辿り直さず、項の準拠を読みます。

generic 本体は、引数が持つ拡張を見ないまま、bound から辺で届く準拠を導きます。拡張がその準拠を差し替えられると、本体の導いたものと型の項の準拠が食い違います。メソッドの振る舞いも、本体が還元した関連型も、P の witness しか持たない存在型も食い違います。差し替えを禁じれば両者は構成上一致し、本体は辺を上位トレイトと同じように自由に使えます。直接の impl は、bound からは `where T: A` か下位トレイトの bound を通してしか届かず、そこでは型の項を読むので、下位トレイトの条件を満たす限り上書きしても安全です。上書きを拡張自身が書いた impl に限るのは、Plew が振る舞いの出どころを明示するからです。そうしないと、`B` を足しただけの拡張が、他人のベアの辺を通して `A` を変えてしまいます。

残る場合も同じ理由で決まります。上位トレイトの束縛を、直接または上書きした trait からの辺を通して破る上書きは、`where T: Sub` の本体が導く `T.Item = Foo` を偽にします。存在型の値に拡張を付けられないのは、隠れた型が使用位置から見えないモジュールで定義され得るからです。下流の `impl R as Q` が、`K#E` の中で拡張の `impl P as Q` と衝突し得ますが、本体も `k` を包んだ位置も `K#E` を書かないので、実行時に検査するしかありません。

型パラメータと、自由に付け外しできる拡張は、二つの理由で相性が悪いものです。本体が `T := K#F` に `E` を足すと、具体化のたびに `K#F#E` ができます。宣言は `F` を知らず、呼び出し側には `E` が見えないので、どの位置でもその衝突や循環を判定できません。シグネチャの `T#E` は別の形で破綻します。`E` が `K` の直接の準拠を上書きすると、`T` の bound や射影が `T#E` では成り立たなくなります（`where T: P[Item = I64]` で、`E` が `K` の `P` を `Item = String` で上書きすると、`T#E` の値は本体が `I64` と見なす位置に `String` を返します）。両方を禁じれば、拡張は具体的な型の一部にすぎなくなり、書いた位置で正確に判定されます。項が決める（4）ので、generic なコードは拡張が与えた準拠を通常の bound で使えます。拡張が足したメソッドを generic に使うには、拡張の中でトレイトへの準拠として書き、関数はそのトレイトを bound にします。同じ二つの問題は、主語が抽象的または generic な拡張自身の impl の中でも起きます。トレイトが主語の `self` から `E` を外すと、bound の `Self: N` は `E` 自身が与えたものかもしれないので、本体が頼る準拠が消えたり、`E` が上書きした関連型が変わったりします。そのため `self#!E` は `Self` が具体的な場合だけ書けます。具体的な型の上書きから元のメソッドを呼ぶことは、これで書けます。`impl[T] Box[T] { fn get() -> T { return self.first() } }` のような generic な本体は、`Box[T]#E` の `P` をベアの `impl[T] Box[T] as P`（`Item = T`）として読みます。同じ拡張が `Box[I64]` の `P` を上書きしていると、`Box[I64]#E` ではこれが誤りになります。Rust の specialization と同じ問題です。Plew は一つの拡張の中でのこの組み合わせを禁じます。型主語の本体には他の拡張が見えないので、二つの拡張に分ければ健全です。

拡張を持つ項がすべて具体的になるので、拡張の宣言は、どの主語に当たるかを推測する必要がありません。拡張は明示して付けるものであり、一部の主語でだけ起きる衝突は、誰かが書いた項だけに影響し、そこで正確に判定されます。

Swift は同じ性質を別の方法で目指しています。Swift のコンパイラが一貫性を保証できるのは、型とプロトコルの組ごとに準拠が高々一つの場合だけです。SE-0143 は、複雑さと動的キャストでの曖昧さを理由に、重なる準拠を禁止しています。この前提のもとでは、大域的な探索の結果が、呼び出し側の見た準拠と一致します。ただし Swift はモジュールをまたいでこの前提を強制できず、後付けの準拠やライブラリの進化で重なりが生じても警告にとどまります。Swift のジェネリクス解説書は、重なる準拠があっても正しく動くことを大きな課題に挙げています。そのためには、各探索をちょうど一度だけ行って保存し、generic な名前型が置換表を持つ必要があるとしています。Plew は、明示された重なり（型の項に現れる拡張ビュー）だけを残します。所有の規則により、型のベアな経路はすべて型の所有モジュールの依存閉包にあるので、それ以外を宣言時エラーとして検出できます。そのため、型の同一性に隠れた証拠を持たせることも、実行時に探索することも不要です。具体化では置換後の型の項の準拠を読む、Swift の現在の方式を採ります。Swift が前提とするしかない一意性を、Plew は検査で保証します。

### 検討した代案

- **使用位置での経路選択を残し、呼び出し側の根の証拠から準拠を読む（Swift が将来の方向として挙げる方式）。** 具体化が、呼び出し側の認めた内容と食い違わなくなります。しかし直接の経路のようにビューで書けない根があるので、型の同一性に隠れた根を持たせる必要があります。また、一つの事実の異なる導出が、bound の違いを通して観測できるまま残ります。採りませんでした。
- **呼び出される関数の bound から導ける準拠を上書きするビューを、呼び出し位置で拒否する。** generic 本体は辺の経路を読み続けられますが、generic なコードが拡張を使う場面でこそ上書きが使えなくなります。採りませんでした。
- **辺で届く準拠の上書きを許し、本体は辺を準拠の存在の確認だけに使い、辺を通した射影を還元しない**（この決定の初期案）。`T: Iterator[Item = I64]` に対する generic な `for` が `I64` を返さなくなります。また、辺で導いた `Q` を使う本体へ `any P` を開いて渡すと、隠れた項の `Q` の witness が必要ですが、存在型はそれを持ちません。採りませんでした。
- **generic 本体で使えるのは `where` に書いたトレイトとその上位トレイトだけとし、辺で届くものは使えなくする。** 健全ですが、`where T: Iterator` で `for` が書けなくなります。採りませんでした。
- **本体の中では、辺で導いた準拠を、引数の拡張にかかわらず bound の witness から作る。** 健全なのは、その準拠で呼び出す関数の `where` や型の制約を満たさない場合だけです。`first[U: Iterable]` は本体が `I64` と見なす位置に `String` を返し、`Set[K#E]` には二つの `Hash` 準拠が混ざります。同じ値の振る舞いが本体の内外で変わることにもなります。採りませんでした。
- **辺と辺で届く準拠の上書きを今から許す。上書きは本体が導く関連型の束縛を保ち、存在型は包む時点で辺から導いた witness を保持する。** 変えられるのはメソッドの本体だけで、需要も少なく見込まれます。後から追加しても既存のプログラムは壊れません。今は採りません。
- **上位トレイトの束縛を破る上書きを許し、そのビューは下位トレイトの準拠を失うとする。** ビューを付けると元の項の準拠が黙って消え、エラーは上書きから離れた位置（`k#E` を `where T: Sub` に渡す位置）で現れます。採りませんでした。
- **シグネチャの `T#E` を許す。** 本体は、`T#E` が `T` の射影を保つと仮定して呼び出し位置で `K#E` を検査する（追加で許せる緩和で、今は採りません）か、`E` が上書きし得るトレイトの射影をすべて未知として扱う必要があります。後者では、`E` がメソッドを足すだけでも `T#E` の `for` が要素型を失います。主な用途である、bound 付きの `T` へ `k#E` を渡すことには、どちらも不要です。今は採りません。
- **一つの拡張の主語を一つ（一つのトレイトか一つの型）に限る。** 一つのバンドルの中で閉じる循環や主語の混在は消えますが、上書き、複数の拡張の衝突、拡張とベアの辺の衝突、暗黙の差し替えは、どれも単独の impl で起きます。関連する準拠を一つの拡張にまとめることもできなくなります。採りませんでした。
- **拡張の宣言を、抽象的な主語は何にでも準拠し得るとみなして保守的に判定する。** 見えるベアの辺が別のトレイトから届くトレイトへの拡張の辺や、型の直接の準拠の上書きと同じトレイトへ届くトレイト主語の部分を併せ持つ拡張を拒否します。しかし衝突する項はどこかで書かれ、そこで正確に判定されます。採りませんでした。
- **`E` のすべての impl（トレイト主語や generic な主語を含む）で `self#!E` を許す。** 衝突については単調ですが、本体は外した後も bound や射影が成り立つと仮定することになり、`E` 自身がそれを与えたり上書きしたりした場合に破綻します。採りませんでした。
- **`E` の generic な主語の impl では、当てはまる主語で `E` が上書きし得るトレイトの射影を未知として扱う。** 健全ですが、自然な本体が分かりにくい理由でコンパイルできなくなります。採らず、組み合わせを宣言時エラーにしました。
- **本体が型パラメータに拡張を付けることを許し、本体の拡張を隠れた拡張より優先する。** できた項は拡張の間に順序を持つ必要がありますが、extension 集合は順序を持ちません。また、同じ項を一箇所で書くと衝突になります。採りませんでした。
- **本体が付ける拡張を、暗黙に呼び出し位置の検査条件へ加える。** 本体の中身がシグネチャに現れない契約になり、本体を変えると呼び出し側が壊れます。採りませんでした。

### 影響

- spec 09：トレイト間準拠の経路を `#` で選ぶ節を、型の項ごとの一意性と拡張による上書きの節、一つの判定を行う位置の節に置き換えました。型パラメータを含む型と存在型の値に extension 集合を付けることを禁じる節を加えました。例外は、拡張自身の impl の本体の `self#!E` だけです。トレイトビューは同名メソッドの出所だけを選びます。
- spec 08・06：generic 本体は辺を上位トレイトと同じように使い、辺を通した射影を還元します。`any P` は `P` から出るベアの辺で届く準拠を使え、spec 08 の `probe` の例は OK になりました。
- ベアな準拠やトレイト間準拠の追加は、互換性を壊し得ます。上流の辺は下流の型の準拠を衝突させることがあり、型の所有者が加えた準拠は、下流の拡張の宣言や view の形成を衝突させることがあります。
- 拡張は、辺で届く準拠（`Iterator` の `Iterable` など）の振る舞いを変えられません。別の名前のメソッドで表します。
- generic なコードは型パラメータに拡張を付けられません。拡張がトレイトに足したメソッドは、具体的な項でだけ使えます。generic に使うには、トレイトへの準拠として書きます。シグネチャで一つの型の二つのビューを関係づけること（`Set[T#ById]` から `Set[T#ByName]`）はできず、関数が要求できるのは特定の拡張ではなくトレイトです。トレイト主語や generic な主語の拡張の impl からは、シャドーした元のメソッドを呼べません。具体的な型引数の項の準拠を上書きする拡張は、その型の generic な impl を別の拡張に分ける必要があります。

### 再検討の条件

- ベアの経路の保守的な重なり判定が、よく使う generic な impl や条件付き impl を拒否するようなら、互いに重ならないことを示す明示的な根拠を検討します。現在の Plew はトレイトの否定を推論しません。
- 辺で届く準拠の上書きが必要になったら、上の条件で追加します。上書きは本体が辺で導く関連型の束縛を保ち、存在型は包む時点で辺から導いた witness を保持します。`P` から出るベアの辺は `P` の依存閉包の中で閉じているので、その集合は静的に分かります。
- generic なコードで型パラメータに拡張を付ける需要が多ければ、呼び出し位置で `K#E` が `T` の全ての bound と射影を保つことを検査する形で、シグネチャの `T#E` を許すことを検討します。ただし、その形が呼び出し位置から拡張を隠してはいけません。
