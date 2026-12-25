# CatalogFallbackReceipt / gettext翻訳カタログ供給経路監査

[配布ZIPをダウンロード](./CatalogFallbackReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A free, local, read-only preflight for an application that uses Python GNUTranslations and an explicit chain of compiled GNU MO catalogs. A fallback-order or plural-rule change can silently switch the supplying catalog or plural form even when the visible translated string is identical. This tool reports the actual route as well as the returned text for user-specified finite calls, before and after an update.

## Quick start

Python 3.10+ standard library, tested CPython 3.12 and 3.13. No extra packages, server, account or network.

~~~text
python catalog_fallback_receipt.py inspect examples/before/manifest.json
python catalog_fallback_receipt.py compare examples/before/manifest.json examples/after/manifest.json --summary
python catalog_fallback_receipt.py compare examples/before/manifest.json examples/after/manifest.json -o report.json
~~~

UTF-8 JSON to stdout or a new exclusive output file. Original manifest and catalogs are never modified, and existing output is refused. Exit 0 means report created, not translation quality approved. Exit 2 means unsupported input or read/parse/native call/output error.

### Declare each version

Place the existing MO files (not PO files) beside its manifest. Explicitly put the catalogs in their real priority order, highest priority first. The tool does not guess OS locale precedence.

~~~json
{
  "schema": "catalog-fallback-receipt.manifest.v1",
  "catalogs": [
    {"key": "regional", "file": "regional.mo"},
    {"key": "base", "file": "base.mo"}
  ],
  "queries": [
    {"key": "menu-open", "context": "menu", "singular": "Open",
     "plural": null, "counts": []},
    {"key": "item-count", "context": "report", "singular": "Item",
     "plural": "Items", "counts": [0, 1, 2, 11]}
  ]
}
~~~

Use stable catalog keys and query keys for the same logical entities across snapshots, even if filenames or call strings change. Catalog order is semantically important. Empty catalog list is allowed (source-text fallback). Context null means no context; the empty string is a different explicitly present context. A plural null with empty counts calls gettext or pgettext; a nonempty plural string and explicit unique integer counts calls ngettext or npgettext. No interpolation or formatting is performed. Use only the finite counts you want to audit; no extrapolation.

The CLI reads only normal sibling .mo files (no path traversal, absolute paths or symlink catalogs). Existing compiled GNU revision-0 little/big-endian UTF-8 files are supported with bounded explicit Content-Type and Plural-Forms headers. No compilation of the user's PO, editing or locale discovery.

### Why provenance instead of comparing text?

Each original catalog is parsed and loaded by the actual Python GNUTranslations runtime. The utility also constructs an in-memory marker catalog with the same original IDs, context, plural rule and number of translation forms, replacing only translated forms by unique synthetic identifiers. Actual native translation dispatch on the original chain and marker chain identifies the supplying catalog and exact form even if multiple original values are identical, empty or identical to the untranslated source. An explicit catalog lookup trace derived from the binary descriptors is checked against both native calls. Marker files are never saved, source files are never rewritten and marker values are not returned.

Each candidate catalog evaluates its own plural rule. A missing form can advance the fallback chain, recomputing the plural index. A present empty translated string can be selected instead of falling through. In the tested Python implementation a singular API can select the plural form for n=1 when only a plural entry exists, while a plural API does not consume a singular-only entry. A catalog lookup uses the singular msgid (and context) rather than the caller's plural spelling; a mismatch of the stored and call plural is reported. No context is not the same as empty context. The audit deliberately accepts incomplete plural form arrays and empty translated strings in bounded raw MO fixtures to expose observed Python behavior; it does not claim a GNU msgfmt build always emits these records.

### Read the report

For each call: source text, actual result, route (catalog stable key, context, stored singular/plural and form index), attempted catalog order with selected/missing entry/wrong entry kind/missing form and index, selected empty translation, result-equals-source flag and stored-plural mismatch. A null route indicates source fallback, not necessarily missing text in every conceivable lookup.

Before/after comparison matches query key plus explicit count (null for singular). Reports changed call signature, text, selected route, attempt trace, equal-text route change, catalog-to-source/source-to-catalog, empty selection and stored plural mismatch. Calls added/removed are independent. The synthetic portal/catalog example switches regional/base priority: 15 calls have differences in trace, four selected-route changes, three of those keep the identical text and one changes text. In the original order, an Item count of zero first asks the regional English-like rule for form 1 (missing), then the base French-like rule for form 0 (available). See the included native-ready MO files, manifests, human-readable synthetic catalog source and actual CLI reports.

### Limits and supported inputs

UTF-8 manifest ≤1 MB, 8 catalogs each ≤2 MB and chain ≤12 MB, ≤20,000 binary entries/catalog, ≤100,000 forms across chain, 256 queries, ≤128 distinct integer counts (0–1,000,000) per plural call, ≤8,000 observations, ≤5,000,000 accumulated text-evidence characters. Stable keys ASCII 1–80 characters (letters/digits/dot/underscore/colon/hyphen), .mo basename only, context ≤256, singular/plural ≤512, translated form ≤2,048 characters, no NUL or EOT in individual source fields. Header requires plain text with explicit UTF-8 and canonical two fields nplurals=1–6; plural=expression; (expression bounded to 300 arithmetic/conditional characters). MO revision 0, sorted unique original keys, valid descriptor ranges/terminators; duplicate logical context/msgid refused. Invalid formula/results for tested counts or any native/marker/model disagreement refuses the audit.

Other encodings, revisions, PO/fuzzy compilation, locale discovery, libc/GNU gettext implementation or other languages, custom subclasses, platform-specific catalog search, string interpolation, translation quality, plural-domain completeness and actual GUI use are outside scope. Reports contain explicitly supplied message strings and selected text; review before sharing. Use catalogs you are authorized to inspect. All examples fictional; no actual personal information.

### Verify

~~~text
python tests/fixtures.py
python tests/oracle.py
python tests/guards.py
~~~

See SOURCES.md and verification/README.md. MIT license.
---

## 日本語

Python GNUTranslationsの翻訳カタログ（コンパイル済みGNU MO）のフォールバック順変更による供給元・複数形の変化を調べる、無料のローカル読み取り専用CLIです。表示文字が同じでも別カタログから供給されていることを実経路で区別します。

### 実行

Python 3.10以上の標準ライブラリのみ。追加料金・API・アカウント・ネットワーク不要。

~~~text
python catalog_fallback_receipt.py inspect examples/before/manifest.json
python catalog_fallback_receipt.py compare examples/before/manifest.json examples/after/manifest.json --summary
python catalog_fallback_receipt.py compare examples/before/manifest.json examples/after/manifest.json -o report.json
~~~

元ファイルは変更せず標準出力または新規JSON。既存出力は上書き拒否。終了コード0は解析成功で翻訳品質の保証ではなく、2は入力・実行・出力エラーです。

### 入力

実際の優先順のMOをマニフェストと同じフォルダーに置きます。英語部のJSONと合成例を参照。catalogs の key は安定した供給元識別子、file は同フォルダーの.moファイル名。queries は安定key、context、singular、plural、counts。context の null は文脈なし、空文字は明示的な空文脈で別扱い。plural がnullでcounts空ならgettext/pgettext、それ以外はngettext/npgettextとして明示件数をテスト。カタログなしは原文フォールバック。全件数を網羅する保証ではありません。

### 供給元の証明

実MOを読み、実GNUTranslationsチェーンを呼び出す一方、元のメッセージID・文脈・複数形ルールとフォーム数を維持したまま訳文だけを固有合成識別子に置き換えたメモリ内MOを作ります。同じ訳文・空訳文・原文と同文でも、実ネイティブ呼出で供給元とフォーム番号を識別し、バイナリ記述子から独立に追った経路と照合します。合成MOは保存せず元ファイルも変更しません。

カタログごとに別の複数形ルールを評価するため、前のカタログで対象フォームが欠落すると次のカタログで別の番号を再計算します。空文字が存在するとフォールバックせず採用される場合があります。実Pythonでは単数APIがn=1の複数形を参照する場合、複数APIが単数専用レコードを参照しない場合、保存されたpluralと呼出側pluralの文面が違ってもsingularによって一致する場合を区別します。合成例の不完全フォーム・空訳文は実Pythonの反応を調べるためのMOで、GNU msgfmt一般の出力を保証するものではありません。

### 結果

各要求に実返値、原文、選択カタログ/フォーム、試行順、欠落、空訳文、原文と同文の翻訳、保存pluralとの不一致を表示。前後は安定keyと明示の件数で照合し、訳文変更、同じ訳文なのに別供給元/フォームへの変更、原文フォールバックへの変更、試行経路差を分離。合成例では15呼出の経路証跡、4供給経路が変更、うち3は訳文が同じで1は訳文も変更。n=0では先行カタログのフォーム1欠落後に別ルールのフォールバックがフォーム0を選択します。

### 対応範囲

UTF-8 JSON 1MB、8 MO各2MB/計12MB、カタログ2万エントリ、全10万フォーム、256要求/各128件数、最大8,000観測、証跡500万文字。通常のGNU MO revision 0、両エンディアン、UTF-8ヘッダー、nplurals 1〜6と300文字以内の限定式、厳密な記述子境界・重複確認。式が要求件数について無効、または実経路とモデル/マーカーが不一致なら拒否。別文字コード、他revision、POコンパイル、OSロケール探索、Cや他言語実装、文字列補間、翻訳品質および実GUIは未確認。メッセージ原文や選択訳文が結果に含まれるため共有前に確認してください。合成例のみ、日英README、一次資料、独立検証、MITライセンス付き。
