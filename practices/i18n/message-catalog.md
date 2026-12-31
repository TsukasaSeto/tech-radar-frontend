# 翻訳メッセージの管理のベストプラクティス

翻訳メッセージの書き方、キーの付け方、壊れた翻訳の検出を扱う。

## ルール

### 1. 数や条件で変わる文は、ICU MessageFormat で翻訳側に書く

件数や性別による文の違いは、コードの分岐ではなく `{count, plural, ...}` や `{kind, select, ...}` で翻訳メッセージに書く。分岐の中には、単語ではなく文全体を入れる。

**根拠**:
- 複数形の分け方は言語で違う。日本語は 1 種類、英語は 2 種類、ロシア語とポーランド語は 4 種類、アラビア語は 6 種類ある。コードに英語の「1 とそれ以外」を書くと、ほかの言語で正しい文を作れない
- 文を部品に分けてつなぐと、語順を変えられない。分岐ごとに完全な文を書く
- `plural` と `select` には `other` が必須になる
- 境界の値を実際に表示して確かめる。アラビア語なら 0・1・2・3・11・100・103 で、`few` や `many` は 100 で割った余りで決まる
- 通貨は翻訳で変えない。翻訳ごとに `::currency/USD` と `::currency/JPY` を書くと、同じ金額が別の通貨で表示される（[`i18n/localization.md`](./localization.md) #2）

**コード例**:
`messages/en.json`

```json
{
  "inbox": {
    "unread": "{count, plural, =0 {No unread messages} one {You have # unread message} other {You have # unread messages}}"
  }
}
```

`messages/ja.json`

```json
{
  "inbox": {
    "unread": "{count, plural, =0 {未読のメッセージはありません} other {未読のメッセージが#件あります}}"
  }
}
```

```tsx
// Good: 数だけを渡す
import { useTranslations } from 'next-intl';

export function UnreadCount({ count }: { count: number }) {
  const t = useTranslations('inbox');
  return <p>{t('unread', { count })}</p>;
}
```

```tsx
// Bad: 英語の複数形と語順が、コードに固定される
const label = `${t('youHave')} ${count} ${count === 1 ? t('message') : t('messages')}`;
```

**出典**:
- [ICU Message Syntax](https://formatjs.github.io/docs/core-concepts/icu-syntax) (FormatJS) ※2026-12-31 確認
- [Formatting Messages](https://unicode-org.github.io/icu/userguide/format_parse/messages/) (ICU、文全体を分岐に入れる) ※2026-12-31 確認
- [Language Plural Rules](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html) (Unicode CLDR) ※2026-12-31 確認
- [Rendering translations](https://next-intl.dev/docs/usage/translations) (next-intl) ※2026-12-31 確認

**バージョン**: ICU MessageFormat に対応したライブラリ（next-intl 4+ など）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. メッセージのキーは、使う場所と役割が分かる名前にする

`auth.login.title` のように、機能と画面で分けて名前を付ける。階層の数は固定せず、訳す人が文脈を判断できることを基準にする。

**根拠**:
- `title` や `submit` だけでは衝突し、どの画面の文か分からない。訳す人は、文脈によって別の言葉を選ぶ必要がある
- 英語が同じでも、意味が違う文は別のキーにする。`Open` は「開く」と「公開中」の両方がある
- キーを `t(`status.${value}`)` のように組み立てると、未使用の検出から漏れ、存在しないキーにも気づけない。値とキーの対応表を書く
- next-intl では `.` が階層の区切りになり、キーの名前には使えない。区切りの扱いはライブラリで違うので、混ぜる前に確かめる
- ブラウザには、表示中の言語の必要な部分だけを送る。全言語をまとめると、使わない辞書まで毎回届く（[`nextjs/server-components.md`](../nextjs/server-components.md) #2）

**コード例**:
```json
{
  "auth": {
    "login": { "title": "ログイン", "submit": "ログインする" }
  },
  "orders": {
    "status": { "open": "受付中", "shipped": "発送済み" }
  }
}
```

```tsx
// Good: 値とキーの対応を書く。値が増えると型エラーになる
import { useTranslations } from 'next-intl';

type OrderStatus = 'OPEN' | 'SHIPPED';
const statusKeys = { OPEN: 'open', SHIPPED: 'shipped' } as const satisfies Record<OrderStatus, string>;

export function OrderStatusLabel({ status }: { status: OrderStatus }) {
  const t = useTranslations('orders.status');
  return <span>{t(statusKeys[status])}</span>;
}
```

```tsx
// Bad: どのキーが使われるかを、道具でも人でも追えない
t(`status_${status.toLowerCase()}`);
```

**出典**:
- [Rendering translations](https://next-intl.dev/docs/usage/translations) (next-intl、階層とキーの制約) ※2026-12-31 確認
- [Namespaces](https://www.i18next.com/principles/namespaces) (i18next) ※2026-12-31 確認
- [Request configuration](https://next-intl.dev/docs/usage/configuration) (next-intl、ブラウザへ渡す辞書) ※2026-12-31 確認

**バージョン**: ライブラリに依存しない（区切りの扱いは next-intl 4 の例）
**確信度**: 中
**最終更新**: 2026-12-31

---

### 3. メッセージのキーと引数を、TypeScript と未使用の検出で確かめる

基準にする言語の辞書から型を作り、存在しないキーをコンパイルエラーにする。引数の名前まで確かめるなら、next-intl の宣言ファイルの生成も有効にする。

**根拠**:
- 存在しないキーは、実行してもキー名などの代わりの表示になるだけで、画面を開くまで気づきにくい
- JSON を import しただけでは、メッセージはただの `string` になり、`{count}` の渡し忘れは見つからない。`createMessagesDeclaration` が作る `.d.json.ts` があると、引数も検証される
- 型は使われていないキーを見つけない。`i18n-check` や `i18next-cli` で別に調べる。キーを組み立てている箇所は誤って未使用と判定されるので、消す前に検索する

**コード例**:
```ts
// Good: global.ts。next-intl 4 の型の拡張
import type { routing } from './i18n/routing';
import type messages from './i18n/messages/ja.json';

declare module 'next-intl' {
  interface AppConfig {
    Locale: (typeof routing.locales)[number];
    Messages: typeof messages;
  }
}
```

```ts
// Good: next.config.ts。引数も検証する（tsconfig.json に "allowArbitraryExtensions": true が必要）
import createNextIntlPlugin from 'next-intl/plugin';

const withNextIntl = createNextIntlPlugin({
  experimental: { createMessagesDeclaration: './i18n/messages/ja.json' },
});

export default withNextIntl({});
```

```bash
# Good: 使われていないキーと、辞書に無いキーを調べる（next-intl。機能は experimental）
pnpm exec i18n-check --source ja --locales i18n/messages --format next-intl --unused src
```

```ts
// Bad: 型の検証を外すと、キーの間違いが画面に出るまで残る
t('titel' as never);
```

**出典**:
- [TypeScript augmentation](https://next-intl.dev/docs/workflows/typescript) (next-intl、AppConfig と引数の検証) ※2026-12-31 確認
- [i18n-check](https://github.com/lingualdev/i18n-check) (Lingual、未使用キーの検出) ※2026-12-31 確認
- [i18next-cli](https://github.com/i18next/i18next-cli) (i18next、`status --unused` と `extract --ci`) ※2026-12-31 確認

**バージョン**: next-intl 4+（`createMessagesDeclaration` は experimental）/ TypeScript 5.0+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. 翻訳のキーの過不足・構文・引数の違いを、CI で検出する

人が訳しても AI が訳しても、キーの抜けや変数名の書き換えは起きる。基準の言語と比べ、違いがあれば CI を失敗させる。

**根拠**:
- `{name}` を `{nombre}` と訳したり、`{count, plural, ...}` の括弧を壊したりしても、型検査は通る。その言語の画面を開いて初めて分かる
- `select` の選択肢（`admin` など）は、プログラムの値なので訳してはいけない。一方、`plural` の種類は言語ごとに違ってよい
- 正規表現や、キーの数を数えるだけの自作の検査では、入れ子の構文や同数のキー違いを見逃す。構文を解析する既存の道具を使う
- 道具によって見つかる違いが異なる。確認した版では、`formatjs verify` は余分なキーを、`i18n-check` は `select` の選択肢の違いを検出した
- 構文が正しくても、意味が正しいとは限らない。金額・期限・法的な文言は、その言語を読める人が確認する

**コード例**:
```bash
# Good: 辞書を messages/ja.json・messages/en.json のように置く場合
pnpm exec formatjs verify --source-locale ja --missing-keys --extra-keys --structural-equality 'messages/*.json'
pnpm exec i18n-check --source ja --locales messages --format next-intl
```

次の違いは、CI で止めたい例になる。

```json
{
  "greeting": "Hola, {nombre}",
  "role": "{role, select, administrador {Administrador} other {Miembro}}"
}
```

基準の言語が次の内容なら、変数名と選択肢が書き換わっている。

```json
{
  "greeting": "こんにちは、{name}さん",
  "role": "{role, select, admin {管理者} other {メンバー}}"
}
```

**出典**:
- [FormatJS CLI](https://formatjs.github.io/docs/tooling/cli) (FormatJS、verify) ※2026-12-31 確認
- [i18n-check](https://github.com/lingualdev/i18n-check) (Lingual) ※2026-12-31 確認
- [ICU Message Syntax](https://formatjs.github.io/docs/core-concepts/icu-syntax) (FormatJS、select と plural) ※2026-12-31 確認

**バージョン**: @formatjs/cli 5+ / @lingual/i18n-check 0.9+（next-intl・react-intl。i18next は複数形をキー名で表すため、`--format i18next` を使う）
**確信度**: 高
**最終更新**: 2026-12-31

---
