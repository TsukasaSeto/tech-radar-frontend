# メッセージ管理のベストプラクティス

翻訳メッセージは「文字列ハードコード」と「翻訳者ワークフロー」を両立するため、ICU MessageFormat + 階層化 namespace + 型生成で扱う。

## ルール

### 1. メッセージは ICU MessageFormat で書き、複数形・性別を扱う

「1 件のメッセージ」「2 件のメッセージ」「3 件のメッセージ」のような複数形分岐は、メッセージ自体に `{count, plural, ...}` 構文を埋め込む。
JavaScript 側で if-else しない。

**根拠**:
- 複数形は言語によって規則が大きく異なる（英語: 1 / 2-many、日本語: 区別なし、アラビア語: 0/1/2/few/many/other 6 形式、ロシア語: 3 形式）
- アラビア語の区分は数そのものではなく 100 で割った余りで決まる。3〜10 は few、11〜99 は many、100 は other、103 は再び few（`Intl.PluralRules('ar')` で確認）。3 件や 5 件だけの確認では 11 以上の誤りを見逃すので、0 / 1 / 2 / 3 / 11 / 100 / 103 を表示して確かめる。1 と 2 は名詞の形が数を含むため、数字を付けずに書く
- if-else でロジックを組むと多言語化で必ず破綻する
- ICU MessageFormat は Unicode CLDR の plural rules を準拠して扱う標準フォーマット
- FormatJS / next-intl / i18next-icu などほぼ全ての主要 i18n ライブラリが対応
- ゼロの扱いも言語で分かれる（英語は 0 を複数扱い、フランス語は 0 を単数扱いにする等）。`plural` カテゴリを対象言語ごとに正しく網羅しないと、未対応カテゴリが `other` へ静かにフォールバックし不自然な文言のまま気づかれずに残る

**コード例（ICU MessageFormat）**:
next-intl はキーの `.` を入れ子のアクセスに使うので、キー自体には `.` を入れず、入れ子のオブジェクトで書く（#2 の階層 namespace と同じ形）。

```json
// messages/en.json
{
  "inbox": {
    "unread": "{count, plural, =0 {No unread} =1 {1 unread message} other {# unread messages}}"
  },
  "greeting": {
    "user": "Hello, {name}!",
    "gender": "{gender, select, female {She wrote} male {He wrote} other {They wrote}} this article."
  },
  "delete": {
    "confirm": "Delete {count, plural, =1 {this item} other {these # items}}?"
  },
  "date": {
    "format": "Published on {date, date, long}"
  },
  "price": {
    "format": "{price, number, ::currency/USD}"
  }
}
```

```json
// messages/ja.json
{
  "inbox": {
    "unread": "{count, plural, =0 {未読なし} other {未読 #件}}"
  },
  "greeting": {
    "user": "{name}さん、こんにちは！",
    "gender": "{gender, select, other {この人が}}この記事を書きました。"
  },
  "delete": {
    "confirm": "{count, plural, other {これら #件}}を削除しますか？"
  },
  "date": {
    "format": "{date, date, long} 公開"
  },
  "price": {
    "format": "{price, number, ::currency/JPY}"
  }
}
```

```json
// messages/ar.json — 6 区分をすべて書く。one / two は数字（#）を付けない
{
  "comments": {
    "count": "{count, plural, zero {لا تعليقات} one {تعليق واحد} two {تعليقان} few {# تعليقات} many {# تعليقًا} other {# تعليق}}"
  }
}
```

**Server Component での使用（next-intl）**:
```tsx
import { getTranslations, getFormatter } from 'next-intl/server';

export default async function InboxPage({ unreadCount }: { unreadCount: number }) {
  const t = await getTranslations('inbox');
  const format = await getFormatter();

  return (
    <div>
      <h2>{t('unread', { count: unreadCount })}</h2>
      {/* unreadCount=0 → "未読なし" / unreadCount=5 → "未読 5件" */}

      <p>{format.dateTime(new Date(), { dateStyle: 'long' })}</p>
    </div>
  );
}
```

**避けるべきパターン**:
```tsx
// Bad: ロジックを JS 側で組む
const message = count === 0
  ? t('no_messages')
  : count === 1
  ? t('one_message')
  : t('many_messages', { count });
// 言語ごとに必要な分岐が違うので破綻する

// Bad: 翻訳キーを動的に組み立てる
t(`messages.count_${count}`);  // count に応じてキーが変わる → 抽出ツールが認識できない

// Good: ICU MessageFormat で 1 キーに集約
t('messages.unread', { count });
```

**MessageFormat の構文サマリ**:
- `{name}` — 単純置換
- `{count, plural, ...}` — 複数形（CLDR 規則）
- `{value, select, ...}` — 値ベースの分岐（性別など）
- `{date, date, long|short|medium}` — 日付フォーマット
- `{n, number, ::currency/USD}` — 数値・通貨フォーマット
- `{n, number, percent}` — パーセンテージ

**出典引用**:
> "English treats zero as plural. French treats it as singular."
> ([Zero is singular in French, and five other translation bugs that never throw](https://dev.to/catidegla/zero-is-singular-in-french-and-five-other-translation-bugs-that-never-throw-2gpi), セクション "Zero Plurality") ※2026-09-10に実際にfetch成功

**出典**:
- [ICU MessageFormat](https://unicode-org.github.io/icu/userguide/format_parse/messages/) (Unicode)
- [next-intl: Messages](https://next-intl.dev/docs/usage/messages) (next-intl 公式、namespace のキーに `.` は使えず、入れ子の表現に使われること) ※2026-10-25 確認
- [FormatJS: ICU Message Syntax](https://formatjs.io/docs/core-concepts/icu-syntax) (FormatJS)
- [Unicode CLDR: Plural Rules](https://cldr.unicode.org/index/cldr-spec/plural-rules) (Unicode CLDR)
- [Zero is singular in French, and five other translation bugs that never throw](https://dev.to/catidegla/zero-is-singular-in-french-and-five-other-translation-bugs-that-never-throw-2gpi) (dev.to、ゼロの単複判定・空文字列がフォールバックを迂回する事例等、実運用で踏みやすい6つの落とし穴) ※2026-09-10 fetch
- [Your Arabic UI says «5 طالب». Here is the grammar you are missing.](https://dev.to/yossefelnggar/your-arabic-ui-says-here-is-the-grammar-you-are-missing-3mm3) (dev.to Yossef Elnggar、11〜99 の語形と、数字を表示しない 0 / 1 / 2 の扱い) ※2026-12-27に実際にfetch成功
  > "From 11 to 99 the counted noun is singular and accusative"
  > (セクション "The range that broke my first version: 11 to 99")

**バージョン**: ICU MessageFormat 標準, next-intl 3+
**確信度**: 高
**最終更新**: 2026-12-27

---

### 2. メッセージキーは階層 namespace（`feature.component.action`）で構造化する

メッセージキーは平坦な文字列ではなく、機能・コンポーネント・アクションの 3 階層で namespace を切る。
フラットな辞書はキー衝突と探しにくさを生む。

**根拠**:
- フラットなキー（`button_submit`）はアプリが大きくなると衝突する
- 階層化（`form.submit`, `dialog.confirm`, `auth.login.title`）で feature ごとに整理できる
- 翻訳者にとっても「どこで使われるか」が推測しやすい
- 型生成で `t('foo.bar.baz')` を補完できるようになる
- クライアントへ送る辞書は、表示中のロケールの分だけにする。全ロケールの辞書を HTML のインラインスクリプトに入れた静的サイトの計測では、辞書がスクリプトの 95.6% を占め、英語の閲覧者が使うのはその 7.9% だけだった。インラインスクリプトは単独でキャッシュされないため、再訪問でも gzip 後で約 20KB を毎回受け取っていたと報告されている。ロケール別の JSON に分けるか、ロケール別にページを生成する

**推奨構造**:
```json
{
  "common": {
    "buttons": {
      "submit": "送信",
      "cancel": "キャンセル",
      "delete": "削除"
    },
    "validation": {
      "required": "必須項目です",
      "email": "メールアドレスを正しく入力してください"
    }
  },
  "auth": {
    "login": {
      "title": "ログイン",
      "submit": "ログインする",
      "forgotPassword": "パスワードをお忘れですか？"
    },
    "signup": {
      "title": "新規登録",
      "agreeToTerms": "利用規約に同意します"
    }
  },
  "products": {
    "list": {
      "title": "商品一覧",
      "empty": "商品がありません",
      "filter": {
        "all": "すべて",
        "inStock": "在庫あり"
      }
    },
    "detail": {
      "addToCart": "カートに追加",
      "outOfStock": "在庫切れ"
    }
  }
}
```

**避けるべき構造**:
```json
// Bad: フラット（衝突しやすい）
{
  "title": "...",            // どこのタイトル？
  "submit": "...",           // どこの送信？
  "products_list_title": "...",  // _ 区切りでは namespace の意味が薄い
  "PRODUCTS_LIST_TITLE": "..."   // 定数風はキー設計を窮屈にする
}

// Bad: 1 文字列にコンテキストを詰める
{
  "delete.product.from.cart.confirmation.title": "..."  // 階層が深すぎ
}
```

**namespace 切り方の指針**:
- **第 1 階層**: `common` / `auth` / `products` 等の業務ドメイン
- **第 2 階層**: コンポーネント名 / ページ名 / セクション名
- **第 3 階層**: 個別のテキスト（短い名詞 / 動詞）

**next-intl での namespace 使用**:
```tsx
// 階層を namespace で指定して取得
const t = await getTranslations('auth.login');
t('title');           // → 'auth.login.title'
t('forgotPassword');  // → 'auth.login.forgotPassword'

// 必要な namespace だけ Provider に渡して bundle 削減
<NextIntlClientProvider
  messages={pick(messages, ['common.buttons', 'auth.login'])}
>
  <LoginForm />
</NextIntlClientProvider>
```

**翻訳の分割（モノレポでの運用）**:
```
i18n/
├── messages/
│   ├── ja/
│   │   ├── common.json
│   │   ├── auth.json
│   │   └── products.json
│   └── en/
│       ├── common.json
│       ├── auth.json
│       └── products.json
└── request.ts  # 動的に namespace を読み込んで merge
```

**出典**:
- [next-intl: Message structure](https://next-intl-docs.vercel.app/docs/usage/messages#nested-messages) (next-intl)
- [i18next: Namespace](https://www.i18next.com/principles/namespaces) (i18next)
- [I inlined every language into my homepage. An English visitor needed 7.9% of the dictionary.](https://dev.to/melisawrites/i-inlined-every-language-into-my-homepage-an-english-visitor-needed-79-of-the-dictionary-1dbg) (dev.to Melisa Wong、全ロケール同梱とロケール別ファイルの転送量の比較、未使用キーの検出) ※2026-12-23に実際にfetch成功
  > "It also means the entire dictionary for every language sits inline in the HTML, in one <script> tag, and every visitor downloads all of it to read one language."

**バージョン**: パターン（実装依存）
**確信度**: 高
**最終更新**: 2026-12-23

---

### 3. メッセージファイルは外部翻訳ツール（Crowdin / Lokalise / Phrase）連携を前提に設計する

翻訳ファイルは `JSON` または `Format.js JSON / ARB`（Flutter 系）で書き、CAT ツール（Computer-Assisted Translation）と連携できる構造にする。
翻訳者は Git を使えない前提で、外部 UI で編集できるパスを用意する。

**根拠**:
- 翻訳者は技術者ではない。直接 JSON を編集させると JSON 構文エラーが頻発
- CAT ツール（Crowdin / Lokalise / Phrase / Localazy）は翻訳メモリ・用語集・進捗管理を提供
- ツール側で承認された翻訳が PR で自動的に降りてくる運用が業界標準（承認済みだけを取り込むには `export_only_approved` を有効にする。既定では未承認の訳も取り込まれる）
- ARB / XLIFF など標準フォーマットを使えばツール乗り換えコストが下がる

**主要な選択肢**:

| ツール | 強み | 料金 |
|---|---|---|
| **Crowdin** | 無料枠あり、GitHub 統合、業界スタンダード | 無料〜（OSS も無料プランを使える） |
| **Lokalise** | UI 良好 | 有料（常設の無料プランはなく 14 日間の試用のみ。非営利の OSS は無償） |
| **Phrase** | 大企業向け、用語管理が強力 | 有料（14 日間の試用あり） |
| **Localazy** | 開発者向け、無料プランあり | 無料〜（無料プランはソースキー 200 まで） |
| **Tolgee** | OSS / self-host 可、in-context 編集 | self-host は無料、クラウドにも無料プランあり |
| **Transifex** | 長年の実績、CLI 強力 | 有料 |
| **Weblate** | OSS（GPLv3+）/ self-host、Fedora・LibreOffice・openSUSE などが利用 | self-host は無料、クラウドは有料（libre なプロジェクトは申請で無料） |

料金欄は 2026-10-25 時点の各社公式の料金ページによる。プランと無料枠は変わりやすいので、導入前に公式ページで確認する。

**運用フロー（Crowdin の場合）**:
```yaml
# crowdin.yml
project_id_env: CROWDIN_PROJECT_ID
api_token_env: CROWDIN_API_TOKEN

files:
  - source: /messages/en.json
    translation: /messages/%two_letters_code%.json
    update_option: update_as_unapproved
```

```yaml
# .github/workflows/crowdin.yml
name: Crowdin Sync
on:
  push:
    branches: [main]
    paths: ['messages/en.json']
  schedule:
    - cron: '0 0 * * *'  # 翻訳完了を毎日取り込む

jobs:
  sync:
    runs-on: ubuntu-latest
    # 翻訳ブランチへの push と PR 作成に必要（リポジトリ設定で「GitHub Actions による PR の作成」も許可しておく）
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v7
      # 実運用では SHA でピン留めする（practices/ci-cd/github-actions.md #7）
      - uses: crowdin/github-action@v3
        with:
          upload_sources: true
          download_translations: true
          export_only_approved: true  # 承認済みの訳だけを取り込む（未承認の文字列は原文で埋まる）
          create_pull_request: true
          localization_branch_name: i18n/crowdin
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # PR の作成に使う
          CROWDIN_PROJECT_ID: ${{ secrets.CROWDIN_PROJECT_ID }}
          CROWDIN_API_TOKEN: ${{ secrets.CROWDIN_API_TOKEN }}  # crowdin.yml の api_token_env と同じ名前
```

**翻訳ワークフロー**:
1. 開発者が英語（master）でメッセージを追加 → push
2. Crowdin が自動で取り込み、未翻訳項目として表示
3. 翻訳者が Crowdin UI で翻訳
4. 承認された翻訳が PR で main に降りてくる
5. レビュー後マージ

**メッセージ追加のチェックリスト**:
- [ ] master 言語（通常 en）で書く
- [ ] ICU 構文を使う（複数形・性別）
- [ ] 翻訳者向けコメントを付ける（CAT ツールに表示される）
- [ ] スクリーンショット URL を付ける（context が伝わる）
- [ ] 文字数制限を明記（UI 制約がある場合）

**翻訳者向けコメントの埋め込み**（ICU メッセージのコメント）:
```json
// 多くのツールが拡張属性として扱う（キーは #1 と同じく入れ子で書く）
{
  "products": {
    "detail": {
      "addToCart": {
        "defaultMessage": "Add to Cart",
        "description": "Button label on product detail page",
        "screenshots": ["https://figma.com/proto/..."],
        "maxLength": 20
      }
    }
  }
}
```

**出典**:
- [Crowdin Docs](https://support.crowdin.com/) (Crowdin)
- [crowdin/github-action](https://github.com/crowdin/github-action) (Crowdin 公式、`GITHUB_TOKEN` に contents / pull-requests の write 権限が必要なこと、`export_only_approved` の既定が `false` であること、最新メジャーが v3 であること) ※2026-10-25 確認
- [Lokalise Docs](https://docs.lokalise.com/) (Lokalise)
- [Tolgee](https://tolgee.io/) (Tolgee)
- 各社公式の料金ページ: [Crowdin](https://crowdin.com/pricing)（Free Plan $0、OSS も利用可）/ [Lokalise](https://lokalise.com/pricing)（Explorer $149/月〜、14 日間の試用、非営利 OSS は無償）/ [Phrase](https://phrase.com/pricing/)（14 日間の試用のみ）/ [Localazy](https://localazy.com/pricing)（無料プランはソースキー 200 まで）/ [Tolgee](https://tolgee.io/pricing)（クラウドの Free は 30,000 語・3 シート、self-host は OSS）/ [Transifex](https://www.transifex.com/pricing)（無料プランの記載なし）/ [Weblate](https://weblate.org/en/)（GPLv3+、self-host は無料、libre プロジェクト向けの無料ホスティングあり。利用例に openSUSE・LibreOffice・Fedora。Linux Foundation の記載はない） ※2026-10-25 確認
- [Lokalise Docs: Structured JSON](https://docs.lokalise.com/en/articles/3229161-structured-json) (Lokalise、TypeScript については `keyof typeof import(...)` で自前のコードからキー補完する書き方の紹介だけで、型の生成機能ではない) ※2026-10-25 確認
- [FormatJS: Translation Management](https://formatjs.io/docs/getting-started/message-distribution) (FormatJS)

**バージョン**: パターン（ツール依存）。例は crowdin/github-action v3
**確信度**: 高
**最終更新**: 2026-10-25

---

### 4. メッセージキーは TypeScript 型レベルで補完・検証する

`useTranslations('home')` の引数や `t('title')` のキーを TypeScript で補完・検証可能にする。
キーの typo / 削除済みキーへの参照を実行時ではなくコンパイル時に検出する。

**根拠**:
- メッセージキーの typo は実行時まで気付かない（i18n ライブラリは undefined キーをサイレントに `key` 表示する）
- `next-intl` / `react-i18next` のどちらも TypeScript declaration で型補完できる
- 不要になったキーを検出するツール（未使用キーの検出）でメッセージファイルが肥大化するのを防ぐ
- 型生成は CI に組み込めば翻訳ファイル変更時に自動更新できる

**next-intl での型補完（next-intl 4+）**:
```ts
// global.ts（tsconfig の resolveJsonModule が有効であること。Next.js の既定の tsconfig では有効）
import { routing } from './i18n/routing';
import messages from './i18n/messages/en.json';  // JSON は default import で読む

declare module 'next-intl' {
  interface AppConfig {
    Locale: (typeof routing.locales)[number];
    Messages: typeof messages;
  }
}
```

next-intl 3 系では `AppConfig` がなく、`declare global { interface IntlMessages extends Messages {} }`（`type Messages = typeof messages`）で拡張する。

これで以下のように補完が効く:
```tsx
const t = useTranslations('home');
t('titl');  // ← compile error: 'titl' は 'home' namespace に存在しない
t('title'); // ← OK
```

**`paraglide-js` の場合**（型生成が標準）:
```ts
// 翻訳キーごとに関数が生成される
import * as m from '$paraglide/messages';

<h1>{m.home_title()}</h1>
<p>{m.inbox_unread({ count: 5 })}</p>
// 型エラー: m.home_titl() は存在しない
```

**未使用メッセージ検出**:
```bash
# next-intl / react-intl / i18next: @lingual/i18n-check（next-intl 対応は experimental）
# -s: 基準ロケール、--locales: 翻訳ファイルのディレクトリ、-u: 解析するソースのディレクトリ
npx @lingual/i18n-check --locales messages -s en -f next-intl -u src

# react-i18next: i18next-cli（i18next-parser は 2025-09 から deprecated で、後継は i18next-cli）
# 未使用キーがあると非ゼロで終了するので CI のチェックにできる
npx i18next-cli status --unused

# 辞書の更新漏れを CI で検出する: --dry-run で書き込まず、--ci で更新が必要なら非ゼロ終了
npx i18next-cli extract --ci --dry-run
```

Babel プラグイン（`babel-plugin-i18next-extract`）での抽出は、使わない変換結果のためにトランスパイルが毎回走る。キー抽出は構文解析だけで足りるので、SWC で解析する `i18next-cli extract` に置き換える（1 社の事例では抽出全体が約 100 秒から約 19 秒に短縮したと報告されている）。

**実装例（自前スクリプト）**:

`t('...')` の文字列を拾うだけの簡易版で、`useTranslations('home')` / `getTranslations('home')` の namespace を解決しない。`home.title` を `t('title')` で使っていても未使用と判定するので、結果は確認用の候補一覧として扱い、そのまま削除の判断に使わない（削除の判断には namespace を解決する上記のツールを使う）。

```ts
// scripts/check-i18n.ts（Node.js 22+。fs/promises の glob を使う）
import { readFile, glob } from 'node:fs/promises';

const messages = JSON.parse(await readFile('messages/en.json', 'utf-8'));
const usedKeys = new Set<string>();

// .tsx ファイルを grep してキー使用箇所を集める
for await (const file of glob('**/*.{ts,tsx}')) {
  const content = await readFile(file, 'utf-8');
  for (const match of content.matchAll(/t\(['"]([^'"]+)['"]/g)) {
    usedKeys.add(match[1]);
  }
}

// 定義済みだが未使用のキーを列挙
function flatten(obj: any, prefix = ''): string[] {
  return Object.entries(obj).flatMap(([k, v]) =>
    typeof v === 'object' ? flatten(v, `${prefix}${k}.`) : [`${prefix}${k}`],
  );
}

const definedKeys = flatten(messages);
const unused = definedKeys.filter((k) => !usedKeys.has(k));
console.log('Unused:', unused);
```

**翻訳カバレッジの可視化**:
```bash
# 各言語の翻訳カバレッジを数える
for lang in messages/*.json; do
  total=$(jq '[paths(scalars)] | length' messages/en.json)
  translated=$(jq '[paths(scalars)] | length' "$lang")
  echo "$lang: $translated/$total ($(echo "scale=2; $translated*100/$total" | bc)%)"
done
```

**`Intl.Locale` API で BCP 47 を検証**:
```ts
function isValidLocale(tag: string): boolean {
  try {
    new Intl.Locale(tag);
    return true;
  } catch {
    return false;
  }
}
```

**出典**:
- [next-intl: TypeScript integration](https://next-intl-docs.vercel.app/docs/workflows/typescript) (next-intl)
- [react-i18next: TypeScript](https://react.i18next.com/latest/typescript) (i18next)
- [paraglide-js](https://inlang.com/m/gerre34r/library-inlang-paraglideJs) (inlang)
- [next-intl: TypeScript augmentation](https://next-intl.dev/docs/workflows/typescript) (next-intl 公式、`AppConfig` の `Locale` / `Messages` と JSON の default import) ※2026-10-25 確認
- [i18next-cli](https://github.com/i18next/i18next-cli) (i18next 公式、`status --unused` が未使用キーで非ゼロ終了すること。npm の i18next-parser は "Project is deprecated, use i18next-cli instead") ※2026-10-25 確認
- [@lingual/i18n-check](https://github.com/lingualdev/i18n-check) (README、`-u` / `-f next-intl` による未使用キー検出) ※2026-10-25 確認
- [i18next-cli `src/cli.ts`](https://github.com/i18next/i18next-cli/blob/main/src/cli.ts) (i18next 公式、`extract` の `--ci`: "Exit with a non-zero status code if any files are updated."・`--dry-run`: "Run the extractor without writing any files to disk.") ※2026-11-27 fetch
- [SWCベースのi18next-cliへ移行して、翻訳キーの抽出時間を約5分の1に高速化した話](https://zenn.dev/aldagram_tech/articles/5b09a02dd4c383) (Zenn アルダグラム、Babel 抽出から i18next-cli 1.68.0 への移行と `extract --ci --dry-run` による CI の辞書差分チェック) ※2026-11-27 fetch
  > "--dry-runによってファイルへの書き込みは行わず、辞書に更新が必要な場合は--ciによって非ゼロの終了コードを返します。"（セクション "CLIで辞書の差分をチェックする"）

**バージョン**: TypeScript 5+, next-intl 4+（`AppConfig`。3 系は `IntlMessages`）
**確信度**: 高
**最終更新**: 2026-11-27

---

### 5. AI翻訳を使う場合はプレースホルダー整合性とロケール間キー差分をCIで検証する

LLM による自動翻訳はメッセージ内の `{name}` のような変数プレースホルダーや ICU 複数形構文まで「言葉らしきもの」として書き換えてしまうことがある。
また翻訳漏れのキーは実行時にエラーにならず、対象ロケールのユーザー体験だけが静かに劣化する。
どちらも人間のレビューだけに頼らず、プレースホルダー（ICU メッセージは構文解析した引数）の照合とロケール間キー差分の両方を CI で機械的に検証する。

**根拠**:
- LLM は `{name}` → `{nombre}` のように変数名自体を翻訳したり、ICU 複数形構文 `{count, plural, one {...} other {...}}` を壊したりすることがある
- 欠落した翻訳キーはビルドを通過し、実行時にも例外を投げないため気付かれにくい（Rule #4 の「型レベル検証」はキー存在チェックが中心で、ロケール間の翻訳内容の整合性までは検証しない）
- 「ロケールのドリフトをビルド失敗として扱う」ことが最もレバレッジの高い対策として紹介されている
- ICU メッセージは正規表現では照合できない。`{count, plural, one {# apple} other {# apples}}` のような入れ子は、正規表現だと訳文ごと 1 つのトークンとして取り込まれ、正しく訳しても不一致になる。`@formatjs/icu-messageformat-parser` で構文木にしてから、引数名と型を比べる（plural / select の分岐キーは言語ごとに違ってよいので比べない）

**コード例**:
```javascript
// プレースホルダー整合性チェック（ICU メッセージ。翻訳前後で引数・型・タグが変わっていないか）
import { parse, TYPE } from '@formatjs/icu-messageformat-parser';

// 引数名と型（argument / number / date / time / plural / select）とタグ名を集める。
// plural / select の分岐キー（one / many / other など）は言語ごとに違ってよいので比べない
function signature(message) {
  const found = new Set();
  const walk = (elements) => {
    for (const el of elements) {
      if (el.type === TYPE.literal || el.type === TYPE.pound) continue;
      if (el.type === TYPE.tag) {
        found.add(`<${el.value}>`);
        walk(el.children);
        continue;
      }
      found.add(`${el.value}:${TYPE[el.type]}`);
      if (el.type === TYPE.plural || el.type === TYPE.select) {
        for (const option of Object.values(el.options)) walk(option.value);
      }
    }
  };
  walk(parse(message));  // LLM が構文を壊していればここで例外になる
  return [...found].sort();
}

function validate(source, translated, key) {
  const a = signature(source);
  let b;
  try {
    b = signature(translated);
  } catch (err) {
    throw new Error(`ICU syntax error in "${key}": ${err.message}`);
  }
  if (JSON.stringify(a) !== JSON.stringify(b)) {
    throw new Error(`Placeholder mismatch in "${key}": ${a} vs ${b}`);
  }
}

// OK:   '{count, plural, one {# apple} other {# apples}}' と '{count, plural, one {# pomme} many {# de pommes} other {# pommes}}'
// NG:   'Hello, {name}!' と 'Hola, {nombre}!'（name:argument vs nombre:argument）
```

i18next の `{{name}}` のように入れ子にならない書式だけを扱う場合は、正規表現での照合でもよい。

```bash
# ロケール間のキー差分をCIで検知する。comm は差分を出力しても終了コードが 0 なので、出力の有無で fail させる
missing=$(comm -23 \
  <(jq -r 'paths(scalars) | join(".")' locales/en.json | sort) \
  <(jq -r 'paths(scalars) | join(".")' locales/es.json | sort))
if [ -n "$missing" ]; then
  echo "es.json に無いキー:"
  echo "$missing"
  exit 1
fi
```

**出典引用**:
> "It translates everything that looks like words, and a surprising amount of what's inside a locale string isn't text meant for humans."
> ([Why AI-translating your app quietly breaks placeholders (and how to validate it)](https://dev.to/pakvothe/why-ai-translating-your-app-quietly-breaks-placeholders-and-how-to-validate-it-23pg), セクション本文) ※2026-07-22に実際にfetch成功

> "The single highest-leverage move: make locale drift fail the build."
> ([How to keep locale JSON files in sync (next-intl, i18next, or anything else)](https://dev.to/pakvothe/how-to-keep-locale-json-files-in-sync-next-intl-i18next-or-anything-else-17i6), セクション本文) ※2026-07-22に実際にfetch成功

**バージョン**: ライブラリ非依存（next-intl / react-i18next / react-intl 等）。ICU の解析は `@formatjs/icu-messageformat-parser`
**確信度**: 中（非公式・単一著者の2記事+コード例のため。異なる著者による裏付けは未確認）
**最終更新**: 2026-10-25
