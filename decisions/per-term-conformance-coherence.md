# Make each type term's conformance unique and extensions additive / 型の項ごとに準拠を一意にし、拡張を足すだけにする

- Decision date: 2026-12-23
- References: [SE-0143 Conditional conformances — Overlapping conformances](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0143-conditional-conformances.md), [Swift compiler generics book — conformances.tex (Coherence, Future directions)](https://github.com/swiftlang/swift/tree/main/docs/Generics)

## English

### Decision

A type term, including its extension views, has at most one conformance to each complete trait instance, and that conformance is fixed where the term is written. Extensions only add: they never replace a conformance or silently change what an existing member name means.

1. Competing conformance paths of one type are a declaration error in the module that owns the type. Two trait-to-trait edges into the same trait, or a direct impl beside an edge, are such paths. Paths whose conditions depend on type arguments are checked conservatively: they compete unless the type arguments differ structurally. No use site selects a path with `#P` any more; a trait view selects only among same-named methods.
2. An extension adds methods and conformances that the term does not yet have. An extension impl, direct (`impl X as A`) or an edge (`impl B as A`), that gives a conformance the term already has is a collision and an error, whether the existing conformance is a bare direct impl, a bare edge or comes from another extension in the set. Derivations have no precedence. Associated types cannot change for the same reason. To give an existing conformance another behavior, wrap the value in a struct; to change the behavior of an edge-reached conformance, use a differently named method.
3. When a formed extension set contains two extensions that both provide the same conformance, the term is rejected where the set is formed (a case of 2).
4. The term decides. `T := K#E` uses `K#E`'s conformance in every body. Because extensions only add, a fact known from part of a term (a bound, an extension body that sees only its own extension) holds for the whole term.
5. A generic body uses edges like supertraits: for methods, associated projections, `for`, and satisfying a callee's `where` clause. A projection through an edge reduces to the edge's binding: under `where T: Iterator[Item = I64]`, `for x in it` gives `x: I64` through the core `impl Iterator as Iterable`. `any P` likewise uses conformances reached by bare edges out of `P`, computed from `P`'s witness. Edges inside an extension are not visible through `any P`.
6. Same-named members are told apart by their source. A member's source is the type itself (the owner's inherent impl), a trait `P` (requirement witnesses and provided methods of `P`, including those an extension adds), or an extension's plain methods on a type. For one selector and argument types:
   - one source holds at most one member: duplicated inherent methods, or an extension redefining a provided method of `P`, are errors;
   - members of the type itself and of traits, or of different traits, coexist, inside and outside extensions. define-once is relaxed accordingly: a trait impl may give a requirement its own body beside an inherent method of the same signature;
   - an extension's plain method cannot share the signature with any member of the term, so a view never silently changes what a bare name means (a bare call can become ambiguous, which is an error).

   The bare name resolves to the type's own member, otherwise to the trait members (ambiguous if several traits); `#P` and generic code reach `P`'s member. Inside a conformance impl for `P` (bare, in an extension, or an edge `impl B as P`), member lookup on `self` is the same as on `self#P`, so sibling requirements are reached by bare names; the type of `self` is unchanged, and `self#!P` restores the ordinary lookup. Inside an extension's impls, `self` carries that extension (`K#E`, `Self#E`). The body sees only its own extension; by 4 what it knows holds for the term the caller wrote, and `Self` in member signatures is that term at the call site.
7. Extensions on types that contain a type parameter or an abstract associated projection are written only in signatures: parameter and result types, and field types of type declarations (`x: T#E`, `-> Array[T#E]`, `struct Index[T] where T: Identified { val byId: Set[T#ById] }`). Matching an argument of type `K#F#E` against `T#E` binds `T := K#F`; an explicit type argument for `T` that contains `E` is an error. A body may form only sets that appear in its enclosing declaration's signature, whether it forms them with `#`, `#!`, an annotation or by instantiating another generic declaration. The abstract `Self` of trait, edge and trait-subject extension bodies, and the `self` of an extension impl whose subject contains a type parameter, take no further extension and lose none. `self#!E` is written only where the result is concrete. An existential value cannot take an extension, and there is no view `(any P)#E` on the existential type. Trait views (`T#P`, `#!P`) are unaffected.
8. Conformance collisions (1–3), member collisions (6) and the per-view-set cycle check are one judgment on a term's conformance and member tables. It runs at the earliest place its inputs are known: the type's owner module for the bare term (conservatively for generic or conditional bare paths, as in 1); the extension declaration and any signature that writes an abstract set such as `T#E`; and every site where an extension set is formed, either written (value views, annotations, signatures, generic arguments) or produced by substitution (`tag[T](x: T) -> T#E` called with `k#F` forms `K#F#E`). At the declaration, an impl or a set with a concrete subject is judged exactly against everything visible; one whose subject is abstract is rejected only for what fails for every subject it can apply to. A collision that arises only for some subjects is judged exactly where the set is formed. The place decides only when an error is found, not what is an error.

### Why

The previous rule let several paths coexist and resolved them at use. The bare use was "not conforming", and `#P` selected a path. Probes on the self-hosted compiler showed that this leaves one fact with several answers:

- The same concrete type got the P path through `viaP[T: P]` and the Q path through `viaQ[T: Q]`, with different associated outputs.
- A direct impl beside an edge had no view that selects the direct path, so the claim that a disambiguating `#` always exists was false.
- An extension override was visible to `k#E.a()` but not to a generic body that derived the trait from its bound. The compiler answered 2, 1 and "ambiguous" for the one fact `K#E: A`.
- A collision of two extensions formed inside a generic body compiled, while the same term written directly was rejected.

Plew rejects meaning that is ambiguous at the definition even when a later instantiation would make it clear. Per-term uniqueness restores that rule. It also gives one mechanism: the term is the only authority for a conformance, so instantiation reads the term's conformance instead of re-deriving it along a path.

A first version of this decision (2026-12-20 to 2026-12-22) kept extension overrides and constrained them: no override of edge-reached conformances, a binding rule, a ban on implicit replacement, supertrait bindings preserved, no extension on type parameters at all, `self#!E` only for concrete subjects, and a ban on generic-subject impls beside matching overrides in one extension. Four independent reviews kept finding holes of one shape: code that sees only part of a term (a generic body, an extension or trait body, an existential) reasons from facts that an override in the unseen part changes, and trait-to-trait edges carry the change further. The last one: a type-subject extension impl typed with `Self = K#E` served `K#F#E` while `F` overrode `K`'s `Hash`, so `-> Set[Self]` returned a set laid out with the other hash. Generics and traits (partial views), overrides (non-monotone facts) and edges (propagation) are each harmless alone; together they break. Each patch added a rule and the next review found the next hole.

Overrides were not part of the original design. Extensions were additive at first, and a method with the same name as an existing one was a compile error. On 2026-05-26 the ban was lifted so that a retroactive conformance can still be written when a trait requirement's name collides with an existing method whose signature differs (`via` cannot bind it); the extension's method shadowed the type's in the `#Ext` view, and `self#!Ext.m()` became the call to the shadowed original. On 2026-08-08 extensions were allowed to shadow a trait's provided methods. The first version of this decision formalized the shadowing as conformance overriding. The need behind all of this is the name collision, and coexistence by source solves it without shadowing: a trait member always has a selector (`#Job`), a plain method has none, so a requirement witness can sit beside the type's own method of the same signature. Once nothing is replaced, every fact known from part of a term holds for the whole term, and the special rules above disappear.

The same change brings back `T#E` in signatures. It had been banned for two reasons. A signature `T#E` with an overriding `E` falsified `T`'s bounds and projections; with additive extensions it cannot. A set formed only inside a body (`x#E` with `T := K#F` gives `K#F#E`) is seen by no site: the declaration does not know `F` and the caller does not see `E`. That reason remains for bodies, but a set written in a signature is formed by substitution at the call site, where it can be judged exactly. So signatures may carry extensions and bodies may form only what the signature shows. Existential values stay excluded: the hidden type may come from a module the use site cannot see, where a downstream `impl R as Q` can collide with the extension's `impl P as Q` in `K#E`, and no site writes `K#E`.

Inside a conformance impl the body is implementing `P`, so a sibling requirement should be reached by its bare name even when the type has its own method of that signature. Making the trait selection a rule of lookup on `self`, not part of `self`'s type, keeps `return self` and `Self` arguments working without view changes, and it applies the same way to owners' impls, extension impls and edges.

Swift aims at the same property differently. Its compiler guarantees coherence only if there is at most one conformance per type and protocol, and SE-0143 bans overlapping conformances, citing complexity and ambiguity in dynamic casts. Under that assumption a global lookup equals the conformance the caller saw. Swift cannot enforce it across modules: retroactive conformances and library evolution can still produce overlap, which it only warns about. The Swift generics book names correctness "in the presence of overlapping conformances" as a major undertaking. Plew keeps overlap only where it is explicit, as different types: `K#ById` and `K#ByName` may each give `K` a `Hash`, but no term holds both. Its ownership rules place every bare path of a type in the type owner's dependency closure, so it can detect everything else as a declaration error, and it adopts Swift's current model, reading the substituted term's conformance at instantiation, with the uniqueness Swift can only assume.

### Alternatives considered

- **Keep use-site path selection and read conformances from the caller's root evidence (Swift's future direction).** Some roots cannot be spelled as a view (the direct path), so type identity would carry hidden roots, and different derivations of one fact would remain observable through different bounds. Rejected.
- **Keep extension overrides with the constraints of the first version.** Rejected after four reviews: each constraint closed one case of the partial-view problem and the next case appeared.
- **Overrides that change only behavior, dispatched through the term.** Sound for types, but every body would still have to dispatch through the hidden term for every override, and the same call would read differently in a view and in a generic body. Rejected.
- **Keep method shadowing and drop only conformance overrides.** `v#E.toString()` and a generic `show(x: v#E)` would answer differently for one value. Rejected.
- **Allow shadowing only for trait impls, as a special case.** Replaced by coexistence by source, which is one rule and needs no shadowing.
- **Keep define-once and allow same-signature trait members only in extensions.** The owner could not do what any extension can. Rejected.
- **Make `self`'s type inside a conformance impl carry `#P`.** `return self` for `-> Self` and passing `self` as `Self` would need explicit view changes in ordinary impls. Rejected in favor of a lookup rule.
- **Ban extensions on type parameters everywhere, signatures included** (the first version). With additive extensions the ban on signatures no longer protects anything, and the original generic use of extensions (`fn process[T](it: T#ChunkOps)`) would need a trait for every added method. Rejected.
- **Allow `(any P)#E` as a view on the existential type** (members from `P` and the parts of `E` that apply to every `P`, never opened into generics). Definable with additive extensions, but it adds a kind of type and a rule that it cannot be opened. Not adopted; it can be added later without breaking programs.
- **Allow each extension only one subject.** It removes cycles inside one bundle, but collisions of several extensions and extension-versus-bare-edge collisions involve single impls, and grouping related conformances would be lost. Rejected.
- **Judge an extension declaration conservatively, assuming that an abstract subject may conform to anything.** It rejects extensions whose collisions only arise for terms someone writes and that are judged exactly there. Rejected.
- **Let a body apply an extension to a type parameter freely, or collect the extensions a body applies into implicit call-site obligations.** The first leaves sets no site can judge; the second makes the body part of the callee's contract without appearing in its signature. Rejected.

### Impact

- Spec 09: path selection with `#` is replaced by per-term uniqueness. Extension overrides, the binding rule, implicit replacement, the edge-reached replacement ban, the `self#!E` exception, the generic-subject coexistence ban and extension shadowing of type members and provided methods are removed. New sections: same-named members by source; `self` in extension and conformance impls; extensions only add; where the one judgment runs; type parameters and extensions (signatures only, inference, body-formed sets); existentials.
- Spec 08: define-once is per source; a trait impl may give a requirement its own body beside an inherent method; a `via` alias is a trait member; lookup on `self` in a conformance impl selects the trait. Spec 06: generic bodies use edges like supertraits and reduce projections through them; `T#E` in signatures. `any P` uses conformances reached by bare edges out of `P`; spec 08's `probe` example is valid.
- Programs that relied on an extension replacing a conformance (another `Hash` for a type that has one) must wrap the value. Programs whose extension method shadowed a type's method must rename it or turn it into a trait witness. A provided method can no longer be redefined by an extension.
- Adding a bare conformance, a bare edge or an inherent method can break compatibility: an upstream edge can make a downstream type's conformances conflict, and a type owner's new conformance or method can make a downstream extension declaration or view formation conflict.

### Conditions for reconsideration

- If the conservative overlap check of bare paths rejects common generic or conditional impls, consider explicit disjointness evidence. Plew has no negative trait reasoning today.
- If replacing a conformance per view turns out to be needed, it must not change any fact that partial views (generic bodies, extension bodies, existentials) rely on; reintroduce it only with a design that shows this for all of them.
- If code that receives existential values commonly needs extensions, consider the `(any P)#E` view above.

## 日本語

### 決定

型の項（拡張ビューを含む）は、完全な trait instance ごとに高々一つの準拠を持ちます。その準拠は、項を書いた位置で決まります。拡張は足すだけです。準拠を差し替えることも、既存のメンバの呼び名の意味を黙って変えることもしません。

1. 一つの型が持つ競合する準拠の経路は、その型を所有するモジュールで宣言時エラーです。同じトレイトへ入る二つのトレイト間準拠や、トレイト間準拠と並ぶ直接の impl がこれに当たります。型引数によって成り立つかが変わる経路は保守的に判定し、型引数の構造が異なる場合を除いて競合とみなします。使用位置で `#P` によって経路を選ぶことはなくなり、トレイトビューが選ぶのは同名メソッドの出所だけになります。
2. 拡張は、項がまだ持っていないメソッドと準拠を足します。項が既に持っている準拠を与える拡張の impl（直接の `impl X as A` でも辺 `impl B as A` でも）は衝突で、エラーです。既存の準拠がベアの直接の impl でも、ベアの辺でも、集合の中の別の拡張から来たものでも同じです。導出の間に優先順位はありません。同じ理由で関連型も変えられません。既存の準拠を別の振る舞いにしたい場合は値を struct で包み、辺で届く準拠の振る舞いを変えたい場合は別の名前のメソッドを使います。
3. 作った extension 集合の中で、二つの拡張が同じ準拠を与える場合は、集合を作った位置でその項を拒否します（2 の一例）。
4. 項が決めます。`T := K#E` なら、どの本体でも `K#E` の準拠を使います。拡張は足すだけなので、項の一部から分かる事実（bound、自分の拡張だけが見える拡張の本体）は項全体で成り立ちます。
5. generic 本体は辺を上位トレイトと同じように使います。メソッド、関連型の射影、`for`、呼び出す関数の `where` の充足に使えます。辺を通した射影は辺の束縛へ還元します。`where T: Iterator[Item = I64]` なら、core の `impl Iterator as Iterable` を通して `for x in it` の `x` は `I64` です。`any P` も、P からベアな辺で届く準拠を P の witness から作って使います。拡張の中の辺は `any P` からは見えません。
6. 同名のメンバは出どころで区別します。メンバの出どころは、型自身（所有者の inherent impl）、トレイト `P`（`P` の要求の witness と提供メソッド。拡張が足すものを含む）、拡張が型に足すメソッド、のいずれかです。同じセレクタ・同じ引数型について、次のとおりです。
   - 一つの出どころが持てるメンバは一つです。inherent メソッドの重複や、拡張が `P` の提供メソッドを定義し直すことはエラーです。
   - 型自身のメンバとトレイトのメンバ、別々のトレイトのメンバは、拡張の内でも外でも併存できます。これに合わせて define-once を緩め、trait impl は同じシグネチャの inherent メソッドと並べて、要求に自分の本体を与えられます。
   - 拡張が型に足すメソッドは、項のどのメンバとも同じシグネチャにできません。そのため、ビューがベアの呼び名の意味を黙って変えることはありません（ベアの呼び出しが曖昧になることはあり、それはエラーです）。

   ベアの呼び名は型自身のメンバに解決し、なければトレイトのメンバに解決します（複数のトレイトから来れば曖昧）。`#P` と generic なコードは `P` のメンバを使います。`P` への準拠の impl（ベア、拡張の中、辺 `impl B as P`）の中では、`self` に対するメンバ解決は `self#P` と同じで、同じ準拠の別の要求をベアで呼べます。`self` の型は変わらず、`self#!P` で通常の解決に戻せます。拡張の impl の中の `self` には、その拡張が付きます（`K#E`、`Self#E`）。本体から見えるのは自分の拡張までですが、4 により本体が知っていることは呼び出し側が書いた項でも成り立ち、メンバのシグネチャの `Self` は呼び出し位置ではその項です。
7. 型パラメータや抽象的な関連型射影を含む型に拡張を付けられるのは、シグネチャだけです。シグネチャとは、引数型・戻り値型と、型の宣言のフィールドの型です（`x: T#E`、`-> Array[T#E]`、`struct Index[T] where T: Identified { val byId: Set[T#ById] }`）。`K#F#E` 型の実引数を `T#E` に合わせると `T := K#F` です。`T` に `E` を含む型引数を明示するとエラーです。本体で作れるのは、囲む宣言のシグネチャに現れる集合だけです。`#`・`#!`・型注釈で作る場合も、別の generic な宣言を具体化して作る場合も同じです。トレイト・トレイト間準拠・トレイトを主語とする拡張の本体の抽象的な `Self` と、型パラメータを含む主語の拡張 impl の `self` には、拡張を足すことも外すこともできません。`self#!E` は結果が具体的な場合だけ書けます。存在型の値には拡張を付けられず、存在型そのもののビュー `(any P)#E` もありません。トレイトビュー（`T#P`、`#!P`）は影響を受けません。
8. 準拠の衝突（1〜3）、メンバの衝突（6）、ビュー集合ごとの循環の検査は、項の準拠表とメンバ表に対する一つの判定です。入力がそろう最も早い位置で行います。拡張のない項は型の所有モジュールで（generic・条件付きのベアの経路は 1 のとおり保守的に）、拡張の宣言と `T#E` のような抽象的な集合を書くシグネチャはその宣言で、extension 集合ができる全ての位置で判定します。集合ができる位置とは、書く位置（値ビュー、型注釈、シグネチャ、generic 引数）と、置換で生じる位置（`tag[T](x: T) -> T#E` を `k#F` で呼ぶと `K#F#E`）です。宣言の位置では、主語が具体的な impl や集合は見える全てに対して正確に判定し、主語が抽象的なものは、当たり得るどの主語でもエラーになるものだけを拒否します。一部の主語でだけ起きる衝突は、集合ができる位置で正確に判定します。位置が決めるのはエラーがいつ分かるかだけで、何がエラーかは判定が決めます。

### 理由

以前の規則は複数の経路の併存を許し、使用位置で解決していました。ベアの使用は「準拠していない」とし、`#P` で経路を選びました。自己ホストコンパイラでの probe から、一つの事実に複数の答えが残ることが分かりました。

- 同じ具体型が、`viaP[T: P]` では P 経由、`viaQ[T: Q]` では Q 経由の準拠を使い、関連型の出力が異なりました。
- 辺と並ぶ直接の impl には、直接の経路を選ぶビューがなく、曖昧さを解く `#` が常にあるという主張は誤りでした。
- 拡張の上書きは `k#E.a()` からは見えても、bound からトレイトを導く generic 本体からは見えませんでした。コンパイラは `K#E: A` という一つの事実に 2、1、「曖昧」と答えました。
- generic 本体の中でできた二つの拡張の衝突はコンパイルが通り、同じ項を直接書くと拒否されました。

Plew は、後の具体化で明らかになるとしても、定義の時点で曖昧な意味を拒否します。項ごとの一意性はこの原則を取り戻します。仕組みも一つになります。準拠を決めるのは項だけなので、具体化は経路を辿り直さず、項の準拠を読みます。

この決定の最初の版（2026-12-20〜2026-12-22）は拡張による上書きを残し、制約を加えていました。辺で届く準拠の上書き禁止、束縛規則、暗黙の差し替えの禁止、上位トレイトの束縛の維持、型パラメータへの拡張の全面禁止、具体的な主語に限った `self#!E`、一つの拡張の中での generic な主語の impl と当てはまる上書きの同居禁止です。四回の独立レビューは、同じ形の穴を見つけ続けました。項の一部しか見ないコード（generic 本体、拡張やトレイトの本体、存在型）が、見えない部分の上書きで変わる事実に頼って推論し、トレイト間の辺がその変化をさらに伝えます。最後の例では、`Self = K#E` として型付けした型主語の拡張 impl が、`F` が `K` の `Hash` を上書きした `K#F#E` に使われ、`-> Set[Self]` が別のハッシュで配置した集合を返しました。generic とトレイト（部分的な視点）、上書き（単調でない事実）、辺（伝播）は、それぞれ単独では無害ですが、組み合わさると壊れます。穴を塞ぐたびに規則が増え、次のレビューが次の穴を見つけました。

上書きは元の設計にはありませんでした。拡張は当初足すだけで、既存のメソッドと同名のメソッドはコンパイルエラーでした。2026-05-26 に、トレイトの要求の名前がシグネチャの違う既存メソッドとぶつかる場合（`via` で束ねられない）にも後付けの準拠を書けるよう、この禁止を外しました。拡張のメソッドが `#Ext` ビューで型のメソッドをシャドーし、`self#!Ext.m()` がシャドーされた元を呼ぶ手段になりました。2026-08-08 には、拡張がトレイトの提供メソッドをシャドーできるようにしました。この決定の最初の版は、そのシャドーを準拠の上書きとして定式化しました。これらすべての動機は名前の衝突で、出どころによる併存はシャドーなしにそれを解決します。トレイトのメンバには常に選択子（`#Job`）があり、通常のメソッドにはないので、要求の witness は同じシグネチャの型自身のメソッドと並べられます。何も差し替えなければ、項の一部から分かる事実はすべて項全体で成り立ち、上の特別な規則は不要になります。

同じ変更で、シグネチャの `T#E` が戻ります。`T#E` を禁止した理由は二つでした。上書きする `E` を付けたシグネチャの `T#E` では、`T` の bound と射影が成り立たなくなります。拡張が足すだけならこれは起きません。本体だけで作る集合（`T := K#F` で `x#E` なら `K#F#E`）は、どの位置からも見えません。宣言は `F` を知らず、呼び出し側には `E` が見えないからです。この理由は本体には残りますが、シグネチャに書いた集合は呼び出し位置で置換によってでき、そこで正確に判定できます。そのため、シグネチャには拡張を書け、本体ではシグネチャに現れるものだけを作れます。存在型の値は引き続き除きます。隠れた型は使用位置から見えないモジュールのものかもしれず、そこでの下流の `impl R as Q` が `K#E` の中で拡張の `impl P as Q` と衝突しても、`K#E` を書く位置がありません。

準拠の impl の本体は `P` を実装しているので、型自身に同じシグネチャのメソッドがあっても、同じ準拠の別の要求はベアの名前で呼べるべきです。トレイトの選択を `self` の型の一部ではなく `self` に対する解決の規則にすると、`return self` や `Self` の引数はビューを変えずに書け、所有者の impl、拡張の impl、辺のどれにも同じように当てはまります。

Swift は同じ性質を別の方法で目指しています。Swift のコンパイラが一貫性を保証するのは、型とプロトコルごとに準拠が高々一つの場合だけで、SE-0143 は複雑さと動的キャストの曖昧さを理由に、重なる準拠を禁止しています。この前提のもとでは、大域的な検索が呼び出し側の見た準拠と一致します。ただし Swift はモジュールをまたいでこれを強制できず、後付けの準拠やライブラリの進化によって重なりが生じても警告しかしません。Swift のジェネリクスの解説書は、「重なる準拠がある場合」の正しさを大きな課題として挙げています。Plew は重なりを、明示された別々の型としてだけ残します。`K#ById` と `K#ByName` はそれぞれ `K` に `Hash` を与えられますが、両方を持つ項はありません。所有の規則により型のベアの経路はすべて型の所有者の依存閉包に入るので、それ以外はすべて宣言時エラーとして検出できます。そのため Plew は、Swift の現在のモデル（具体化で置換後の項の準拠を読む）を、Swift が前提にするしかない一意性つきで採用します。

### 検討した代案

- **使用位置での経路選択を残し、呼び出し側の根拠から準拠を読む（Swift の将来の方向）。** ビューで書けない根拠（直接の経路）があるので型の同一性が隠れた根拠を持つことになり、一つの事実の異なる導出が別々の bound から観測できてしまいます。不採用。
- **最初の版の制約つきで拡張の上書きを残す。** 四回のレビューを経て不採用。制約は部分的な視点の問題を一件ずつ塞ぐだけで、次の件が現れました。
- **振る舞いだけを変える上書きを、項を通して dispatch する。** 型の上では健全ですが、どの本体も上書きのたびに隠れた項を通して dispatch する必要があり、同じ呼び出しがビューと generic 本体で違って読めます。不採用。
- **メソッドのシャドーは残し、準拠の上書きだけやめる。** 一つの値について、`v#E.toString()` と generic な `show(x: v#E)` の答えが違ってしまいます。不採用。
- **trait impl の場合に限り、特別にシャドーを許す。** 出どころによる併存に置き換えました。こちらは一つの規則で、シャドーが要りません。
- **define-once を保ち、同じシグネチャのトレイトのメンバを拡張でだけ許す。** 所有者が、拡張ならできることをできなくなります。不採用。
- **準拠の impl の中の `self` の型に `#P` を付ける。** `-> Self` での `return self` や、`self` を `Self` として渡す箇所で、普通の impl でもビューの変更を明示する必要が出ます。解決の規則にする案を採用しました。
- **シグネチャを含め、型パラメータへの拡張を全面禁止する**（最初の版）。拡張が足すだけなら、シグネチャでの禁止は何も守らず、拡張を generic に使う元々の用途（`fn process[T](it: T#ChunkOps)`）では足したメソッドごとにトレイトが必要になります。不採用。
- **存在型そのもののビュー `(any P)#E` を許す**（`P` のメンバと、`E` のうちどの `P` にも当たる部分。generic へは開かない）。拡張が足すだけなら定義できますが、型の種類と「開けない」という規則が増えます。今は入れません。後から入れても既存のプログラムは壊れません。
- **一つの拡張の主語を一つに限る。** 一つの bundle の中の循環はなくなりますが、複数の拡張の衝突や拡張とベアの辺の衝突は単独の impl でも起き、関連する準拠をまとめることもできなくなります。不採用。
- **抽象的な主語は何にでも準拠し得るとみなして、拡張の宣言を保守的に判定する。** 衝突が誰かの書く項でしか起きず、そこで正確に判定できる拡張まで拒否します。不採用。
- **本体が型パラメータに自由に拡張を付ける、または本体が付ける拡張を呼び出し側の暗黙の義務として集める。** 前者は判定できる位置のない集合を残し、後者は本体がシグネチャに現れないまま呼ばれる側の契約の一部になります。不採用。

### 影響

- spec 09：`#` による経路の選択を、項ごとの一意性に置き換えます。拡張による上書き、束縛規則、暗黙の差し替え、辺で届く準拠の差し替え禁止、`self#!E` の例外、generic な主語との同居禁止、拡張による型メンバと提供メソッドのシャドーを削除します。新しい節は、出どころによる同名メンバの区別、拡張と準拠の impl の中の `self`、拡張は準拠を足すだけ、一つの判定を行う位置、型パラメータを含む型と拡張（シグネチャに限る、推論、本体で作る集合）、存在型です。
- spec 08：define-once は出どころごとになり、trait impl は inherent メソッドと並べて要求に自分の本体を与えられます。`via` の別名はトレイトのメンバです。準拠の impl の中の `self` に対する解決はそのトレイトを選びます。spec 06：generic 本体は辺を上位トレイトと同じように使い、辺を通した射影を還元します。シグネチャに `T#E` を書けます。`any P` は P からベアな辺で届く準拠を使い、spec 08 の `probe` の例は有効です。
- 拡張で準拠を差し替えていたプログラム（既に持つ型に別の `Hash` を与えるなど）は、値を包む必要があります。拡張のメソッドで型のメソッドをシャドーしていたプログラムは、名前を変えるか、トレイトの witness にします。拡張で提供メソッドを定義し直すことはできなくなります。
- ベアな準拠、ベアな辺、inherent メソッドの追加は、互換性を壊し得る変更です。上流の辺が下流の型の準拠を衝突させることがあり、型の所有者が追加した準拠やメソッドが、下流の拡張の宣言やビューの形成を衝突させることがあります。

### 再検討の条件

- ベアの経路の保守的な重なり検査が、よくある generic・条件付きの impl を拒否するなら、明示的な非重複の根拠を検討します。Plew には今のところ否定的なトレイト推論はありません。
- ビューごとの準拠の差し替えが必要だと分かった場合、部分的な視点（generic 本体、拡張の本体、存在型）が頼る事実を一つも変えてはいけません。それらすべてについてそれを示す設計でだけ再導入します。
- 存在型の値を受け取るコードで拡張がよく必要になるなら、上の `(any P)#E` ビューを検討します。
