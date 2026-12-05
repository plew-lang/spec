# Language Specification Decision Records / 言語仕様の決定記録

## English

Record every decision that changes the meaning of the language specification from the adoption of this policy onward. This includes changes to whether the same program is accepted or rejected, its observable behavior, or the guarantees made to users. Adding, changing, or removing syntax or standard APIs is in scope, as is settling a rule that had multiple plausible interpretations. Use ordinary Git diffs for typo fixes and improvements to explanations or examples that preserve meaning. Earlier decisions need no backfill.

### Writing a record

Use one Markdown file per decision, with a descriptive English filename such as `remove-newtype.md`. Keep a decision that spans several chapters in one file and commit it with the specification changes.

- The only required metadata are the bilingual title on the first line (`# English title / 日本語タイトル`) and the decision date, written once on its own line before the body (`- Decision date: YYYY-MM-DD`). Put any shared links between the date and the body.
- Write the body under `## English` and `## 日本語` in that order. Keep the two versions aligned when editing the record.
- Preserve what the specification diff cannot show, including the decision, its rationale, and the alternatives considered and how they were evaluated. Include examples, precedents, impacts, and conditions for reconsideration where relevant. Use enough detail to explain the judgment.
- Use the Git diff to trace the specification before and after the change. The [specification](../SPEC.md) defines the current language rules. If an earlier record exists for the decision, link to it from the new record.

### Finding records

Keep records directly under `decisions/`. Numbering, a manually maintained catalog, and entries in the specification table of contents are unnecessary. Search from the specification repository root with a command such as `rg -il 'newtype|Self' decisions/`.

Generate chronological lists or filters from Markdown if they become useful. SQLite can serve as a rebuildable search index. The Markdown files are the source of truth.

## 日本語

この方針の採用以降、言語仕様の意味を変える決定をすべて記録します。同じプログラムの受理・拒否・観測できる挙動、または利用者への保証が変わる場合が対象です。構文・標準 API の追加、変更、削除や、複数の解釈があった規則の意味を確定する場合も含みます。意味を変えない誤字修正、説明や例の改善は通常の Git 差分で扱います。過去の変更への遡及は不要です。

### 書き方

一つの決定につき、このディレクトリに `remove-newtype.md` のように内容が分かる英語名の Markdown ファイルを一つ置きます。複数章にまたがる決定も一つにまとめ、仕様本文を更新するコミットに含めます。

- 必須のメタデータは、先頭行の日英タイトル（`# English title / 日本語タイトル`）と決定日の二つです。決定日は本文より前に独立した行（`- Decision date: YYYY-MM-DD`）で一度だけ記載します。共通の参照リンクは必要に応じて日付と本文の間に置きます。
- 本文は `## English`、`## 日本語` の順に両言語で記載し、更新時も内容をそろえます。
- 決定内容、理由、検討した代案とその評価など、仕様の差分から読み取れない判断材料を残します。必要に応じて具体例、先例、影響、再検討の条件を含めます。分量は判断を理解するのに必要な範囲とします。
- 変更前後の仕様は Git 差分からたどれます。現行の言語規則は [仕様書](../SPEC.md) に置きます。以前の決定記録がある場合は、新しい記録からリンクします。

### 探し方

記録は `decisions/` の直下に置き、連番、手書きの全件一覧、仕様書の目次への追加は不要です。必要なときに仕様リポジトリのルートから `rg -il 'newtype|Self' decisions/` のように検索します。

日付順の一覧や絞り込みが必要になったら、Markdown から生成します。SQLite などを使う場合も再生成できる検索索引として扱い、記録の正本は Markdown に置きます。
