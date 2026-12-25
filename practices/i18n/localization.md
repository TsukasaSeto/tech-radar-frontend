# 日時・数値・通貨ローカライズのベストプラクティス

ECMAScript Internationalization API（`Intl.*`）を活用して、日時・数値・通貨・相対時間・並び替えをロケール対応させる。
独自フォーマット関数を書かない。

## ルール

### 1. 日時は `Intl.DateTimeFormat` で locale に応じて表示する

`new Date().toLocaleString()` または `Intl.DateTimeFormat` を使い、文字列を手動で組み立てない。
ロケールごとの順序（YYYY/MM/DD vs MM/DD/YYYY vs DD/MM/YYYY）・区切り文字・月名を自動処理する。

**根拠**:
- 日付の表示順序は文化圏ごとに大きく異なる（米国: M/D/Y、欧州: D/M/Y、ISO: Y-M-D）
- 月名・曜日名は当然言語別、`Intl.DateTimeFormat` は Unicode CLDR データで全主要言語を提供
- タイムゾーンも `timeZone: 'Asia/Tokyo'` で明示できる
- `dateStyle` / `timeStyle` プリセットで「ロケール標準の表示」を簡単に得られる

**コード例**:
```ts
// 出力例は Node.js 24（ICU 78）での結果。ICU / CLDR のバージョンで細部が変わることがある
const date = new Date('2026-05-16T18:30:00Z');  // JST では 2026-05-17 03:30

// プリセット（timeZone を省くと実行環境のタイムゾーンで表示され、環境によって日付が変わる）
new Intl.DateTimeFormat('ja-JP', { dateStyle: 'long', timeZone: 'Asia/Tokyo' }).format(date);
// → "2026年5月17日"

new Intl.DateTimeFormat('en-US', { dateStyle: 'long', timeZone: 'Asia/Tokyo' }).format(date);
// → "May 17, 2026"

new Intl.DateTimeFormat('de-DE', { dateStyle: 'long', timeZone: 'Asia/Tokyo' }).format(date);
// → "17. Mai 2026"

new Intl.DateTimeFormat('ar-EG', { dateStyle: 'long', timeZone: 'Asia/Tokyo' }).format(date);
// → "١٧ مايو ٢٠٢٦"

new Intl.DateTimeFormat('en-US', { dateStyle: 'long', timeZone: 'UTC' }).format(date);
// → "May 16, 2026"（同じ時刻でも UTC では 16 日）

// カスタム
new Intl.DateTimeFormat('ja-JP', {
  year: 'numeric',
  month: '2-digit',
  day: '2-digit',
  hour: '2-digit',
  minute: '2-digit',
  timeZone: 'Asia/Tokyo',
}).format(date);
// → "2026/05/17 03:30"

// 範囲
const start = new Date('2026-05-16');  // UTC の 0 時
const end = new Date('2026-05-18');
new Intl.DateTimeFormat('ja-JP', { dateStyle: 'long', timeZone: 'Asia/Tokyo' }).formatRange(start, end);
// → "2026/05/16～2026/05/18"
new Intl.DateTimeFormat('en-US', { dateStyle: 'long', timeZone: 'Asia/Tokyo' }).formatRange(start, end);
// → "May 16 – 18, 2026"
```

**`dateStyle` / `timeStyle` の値**（`2026-05-16T18:30:00Z` を `timeZone: 'Asia/Tokyo'` で表示。Node.js 24 での出力）:
| 値 | ja-JP 例 | en-US 例 |
|---|---|---|
| `full` | "2026年5月17日日曜日" | "Sunday, May 17, 2026" |
| `long` | "2026年5月17日" | "May 17, 2026" |
| `medium` | "2026/05/17" | "May 17, 2026" |
| `short` | "2026/05/17" | "5/17/26" |

**注意点**:
- `Date` オブジェクトは UTC 内部表現。`Intl.DateTimeFormat` は **クライアントのローカルタイムゾーン** で表示する
- サーバーレンダリング（SSR）と Hydration で `timeZone` を明示しないと表示がズレる
- SSR では必ず `timeZone: 'UTC'` または `timeZone: 'Asia/Tokyo'` 等を明示

**Next.js Server Component での SSR ハイドレーション対応**:
```tsx
// Bad: クライアントのタイムゾーンに依存（hydration mismatch）
const formatted = new Intl.DateTimeFormat('ja-JP', { dateStyle: 'long' }).format(date);

// Good: 明示的にタイムゾーンを指定
const formatted = new Intl.DateTimeFormat('ja-JP', {
  dateStyle: 'long',
  timeZone: 'Asia/Tokyo',
}).format(date);
```

**`next-intl` での format**:
```tsx
import { getFormatter } from 'next-intl/server';

const format = await getFormatter();
format.dateTime(date, { dateStyle: 'long' });
// → ロケール + Provider の設定済み timeZone で自動フォーマット
```

**よくある間違い**:
```ts
// Bad: 文字列スプリットで「年月日」を組み立てる
const formatted = `${date.getFullYear()}年${date.getMonth() + 1}月${date.getDate()}日`;
// → ロケール変更時に書き換えが必要、月名が出ない、UTC 計算で日付ズレ

// Bad: dayjs / date-fns で format string を書く
dayjs(date).format('YYYY年MM月DD日');
// → ロケール文字列が固定、別言語で出すには差し替えが必要
```

**dayjs / date-fns との関係**:
- `Intl.DateTimeFormat` は **表示** に特化
- `dayjs` / `date-fns` は **計算**（add / subtract / diff）に特化
- 両方使い分け：計算は date-fns、表示は `Intl`

**`Temporal` API 併用時の注意（`iso8601` vs `gregory`）**:
`Temporal.PlainYearMonth` / `Temporal.PlainMonthDay` はデフォルトで暦（calendar）が `iso8601`（年0が存在する天文学的年数、時代区分なし）だが、
`Intl.DateTimeFormat` の既定の暦はロケールで決まり（`ja` / `en` なら `gregory`（BCE/CE）、`th-TH` なら `buddhist`）、年月・月日型は formatter と暦が一致しないと整形できない。
formatter の暦に合わせて、渡す前に `calendar` を指定して明示的に再構築する（下の例は `gregory` のロケール）。

```javascript
const pym = Temporal.PlainYearMonth.from('2026-07');
// Bad: iso8601 のまま Intl.DateTimeFormat に渡すと意図しない結果になりうる
// Good: gregory で明示的に再構築してから渡す
const pymGregory = Temporal.PlainYearMonth.from({
  year: pym.year,
  month: pym.month,
  calendar: 'gregory',
});
new Intl.DateTimeFormat('ja').format(pymGregory); // '2026/7'
```

**出典**:
- [MDN: Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat) (MDN Web Docs)
- [ECMA-402: DateTimeFormat](https://tc39.es/ecma402/#datetimeformat-objects) (TC39)
- [Unicode CLDR](https://cldr.unicode.org/) (Unicode)
- [ECMAScriptにおけるグレゴリオ暦: `iso8601`と`gregory`](https://zenn.dev/fabon/articles/c4b2efbb0c526b) (Zenn、Temporal と Intl の暦不整合の実例) ※2026-07-05に実際にfetch成功
- [TC39 Finished Proposals](https://github.com/tc39/proposals/blob/main/finished-proposals.md) (TC39 公式、Temporal が Stage 4 で 2027 年版に収録予定) ※2026-10-25 確認
- [web-features: temporal](https://github.com/web-platform-dx/web-features/blob/main/features/temporal.yml) (W3C WebDX CG、Chrome 144 / Firefox 139 が対応し Safari は未対応で Baseline 未到達) ※2026-10-25 確認

**出典引用**:
> "暦が`iso8601`のときにISO 8601の週番号を返しますが、それ以他の暦では`undefined`になります。"
> ([ECMAScriptにおけるグレゴリオ暦: `iso8601`と`gregory`](https://zenn.dev/fabon/articles/c4b2efbb0c526b), セクション "Temporal") ※2026-07-05に実際にfetch成功

**バージョン**: 全モダンブラウザ。Temporal は TC39 Stage 4（ES2027 に収録予定）で、Chrome / Edge 144+・Firefox 139+ が実装済み、Safari は未対応（Baseline 未到達。2026-10 時点）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. 数値・通貨は `Intl.NumberFormat` で表示する

`Intl.NumberFormat` で桁区切り・小数点・通貨記号・パーセンテージをロケール対応させる。
通貨は ISO 4217 通貨コード（USD / JPY / EUR）を使う。

**根拠**:
- 桁区切り文字はロケールで異なる（`1,234.56` (en) / `1.234,56` (de) / `1 234,56` (fr) / `١٬٢٣٤٫٥٦` (ar)）
- 通貨記号の位置も異なる（`$1,234` (en) / `1.234 €` (de) / `1,234円` (ja)）
- 小数点表記も異なる（`.` / `,`）
- `compactDisplay: 'short'` で「1.2M / 1.2万」のような短縮表示が可能

**コード例**:
```ts
// 基本
new Intl.NumberFormat('ja-JP').format(1234567.89);  // → "1,234,567.89"
new Intl.NumberFormat('de-DE').format(1234567.89);  // → "1.234.567,89"
new Intl.NumberFormat('fr-FR').format(1234567.89);  // → "1 234 567,89"
new Intl.NumberFormat('hi-IN').format(1234567.89);  // → "12,34,567.89"（インド方式）

// 通貨
new Intl.NumberFormat('ja-JP', { style: 'currency', currency: 'JPY' }).format(1234);
// → "￥1,234"

new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(1234.5);
// → "$1,234.50"

new Intl.NumberFormat('de-DE', { style: 'currency', currency: 'EUR' }).format(1234.5);
// → "1.234,50 €"

// パーセンテージ
new Intl.NumberFormat('ja-JP', { style: 'percent', minimumFractionDigits: 1 }).format(0.1234);
// → "12.3%"

// 単位
new Intl.NumberFormat('ja-JP', { style: 'unit', unit: 'kilometer-per-hour' }).format(60);
// → "60 km/h"

// コンパクト表記
new Intl.NumberFormat('en-US', { notation: 'compact', compactDisplay: 'short' }).format(1234567);
// → "1.2M"

new Intl.NumberFormat('ja-JP', { notation: 'compact', compactDisplay: 'short' }).format(1234567);
// → "123万"

// 桁数制御
new Intl.NumberFormat('en-US', {
  minimumFractionDigits: 2,
  maximumFractionDigits: 4,
}).format(1.5);  // → "1.50"
```

**通貨の表示形式**:
```ts
// 標準表示
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'JPY' }).format(1000);
// → "¥1,000"

// currencyDisplay
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'JPY', currencyDisplay: 'code' }).format(1000);
// → "JPY 1,000"

new Intl.NumberFormat('en-US', { style: 'currency', currency: 'JPY', currencyDisplay: 'name' }).format(1000);
// → "1,000 Japanese yen"

new Intl.NumberFormat('en-US', { style: 'currency', currency: 'JPY', currencyDisplay: 'narrowSymbol' }).format(1000);
// → "¥1,000"
```

**「会計」モード（負数を括弧で）**:
```ts
new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
  currencySign: 'accounting',
}).format(-1234);
// → "($1,234.00)"
```

**Decimal / BigInt との組み合わせ**:
```ts
// 浮動小数点誤差を避けたい場合は decimal.js / bignumber.js で計算
import Decimal from 'decimal.js';

const value = new Decimal('1234.5678');
new Intl.NumberFormat('ja-JP').format(value.toNumber());
// → "1,234.568"

// BigInt
new Intl.NumberFormat('ja-JP').format(BigInt('12345678901234567890'));
// → "12,345,678,901,234,567,890"
```

**`next-intl` での format**:
```tsx
const format = useFormatter();
format.number(1234.5, { style: 'currency', currency: 'JPY' });
```

**メッセージ内での埋め込み（ICU MessageFormat）**:
```json
{
  "price": "価格: {amount, number, ::currency/JPY}",
  "discount": "割引: {rate, number, ::percent}"
}
```

**出典**:
- [MDN: Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat) (MDN Web Docs)
- [ECMA-402: NumberFormat](https://tc39.es/ecma402/#numberformat-objects) (TC39)
- [ISO 4217: Currency Codes](https://www.iso.org/iso-4217-currency-codes.html) (ISO)

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-05-16

---

### 3. 相対時間は `Intl.RelativeTimeFormat` で表示する

「3 日前」「2 時間後」「先週」のような相対時間は `Intl.RelativeTimeFormat` で表示する。
独自関数で「X 日前」を計算しない。

**根拠**:
- 相対時間表現は言語依存（複数形・性別・微妙な単位表現）
- 「now」「yesterday」「tomorrow」のような特殊表現も自動的に出る
- `numeric: 'auto'` で「1 日前」を「昨日」に自動置換する機能あり
- moment.js / dayjs の `fromNow()` は同等機能だがネイティブ API のほうが軽量

**コード例**:
```ts
// 過去
new Intl.RelativeTimeFormat('ja-JP', { numeric: 'auto' }).format(-1, 'day');
// → "昨日"

new Intl.RelativeTimeFormat('ja-JP', { numeric: 'auto' }).format(-3, 'day');
// → "3 日前"

new Intl.RelativeTimeFormat('en-US', { numeric: 'auto' }).format(-1, 'day');
// → "yesterday"

new Intl.RelativeTimeFormat('en-US', { numeric: 'auto' }).format(-3, 'day');
// → "3 days ago"

// 未来
new Intl.RelativeTimeFormat('ja-JP', { numeric: 'auto' }).format(1, 'hour');
// → "1 時間後"

new Intl.RelativeTimeFormat('en-US', { numeric: 'auto' }).format(2, 'week');
// → "in 2 weeks"

// numeric: 'always' で「昨日」ではなく「1 日前」を強制
new Intl.RelativeTimeFormat('ja-JP', { numeric: 'always' }).format(-1, 'day');
// → "1 日前"

// style
new Intl.RelativeTimeFormat('en-US', { style: 'long' }).format(-1, 'day');   // "1 day ago"
new Intl.RelativeTimeFormat('en-US', { style: 'short' }).format(-1, 'day');  // "1 day ago"
new Intl.RelativeTimeFormat('en-US', { style: 'narrow' }).format(-1, 'day'); // "1d ago"
```

**単位の選び方（時刻差から自動決定）**:
```ts
// lib/format-relative.ts
export function formatRelative(date: Date, locale: string, now: number = Date.now()): string {
  const rtf = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' });
  const diff = (date.getTime() - now) / 1000;  // 秒
  const absDiff = Math.abs(diff);

  if (absDiff < 60) return rtf.format(Math.round(diff), 'second');
  if (absDiff < 3600) return rtf.format(Math.round(diff / 60), 'minute');
  if (absDiff < 86400) return rtf.format(Math.round(diff / 3600), 'hour');
  if (absDiff < 86400 * 7) return rtf.format(Math.round(diff / 86400), 'day');
  if (absDiff < 86400 * 30) return rtf.format(Math.round(diff / (86400 * 7)), 'week');
  if (absDiff < 86400 * 365) return rtf.format(Math.round(diff / (86400 * 30)), 'month');
  return rtf.format(Math.round(diff / (86400 * 365)), 'year');
}

formatRelative(new Date(Date.now() - 30000), 'ja-JP');         // → "30 秒前"
formatRelative(new Date(Date.now() - 24 * 60 * 60 * 1000), 'ja-JP'); // → "昨日"
formatRelative(new Date(Date.now() + 7 * 24 * 60 * 60 * 1000), 'ja-JP'); // → "来週"
```

**React コンポーネントとしての実装**:

相対時刻は「今」に依存するので、サーバーとクライアントで値が変わる。初回描画から `Date.now()` で相対時刻を出すと hydration mismatch になるため、マウントするまでは `fallback`（サーバーで整形した絶対時刻）を表示し、マウント後に相対表示へ切り替える。

```tsx
// components/RelativeTime.tsx
'use client';
import { useEffect, useState } from 'react';
import { useLocale } from 'next-intl';
import { formatRelative } from '@/lib/format-relative';  // 上の formatRelative

export function RelativeTime({ date, fallback }: { date: Date; fallback: string }) {
  const locale = useLocale();
  // null の間（SSR と hydration 直後）は fallback を出し、サーバーと同じ HTML にする
  const [now, setNow] = useState<number | null>(null);

  useEffect(() => {
    setNow(Date.now());
    // 1 分ごとに再計算（タイムリーな更新）
    const id = setInterval(() => setNow(Date.now()), 60_000);
    return () => clearInterval(id);
  }, []);

  return (
    <time dateTime={date.toISOString()}>
      {now === null ? fallback : formatRelative(date, locale, now)}
    </time>
  );
}
```

**SSR では絶対時刻を渡す**:
```tsx
// Server Component
import { getFormatter } from 'next-intl/server';
import { RelativeTime } from '@/components/RelativeTime';

type Comment = { id: string; body: string; createdAt: string };

export default async function CommentList({ comments }: { comments: Comment[] }) {
  // 絶対時刻はサーバーで整形する（timeZone は next-intl の request config の値が使われる）
  const format = await getFormatter();
  return (
    <ul>
      {comments.map((c) => {
        const date = new Date(c.createdAt);
        return (
          <li key={c.id}>
            <RelativeTime
              date={date}
              fallback={format.dateTime(date, { dateStyle: 'medium', timeStyle: 'short' })}
            />
          </li>
        );
      })}
    </ul>
  );
}
```

**出典**:
- [MDN: Intl.RelativeTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/RelativeTimeFormat) (MDN Web Docs)
- [ECMA-402: RelativeTimeFormat](https://tc39.es/ecma402/#relativetimeformat-objects) (TC39)

**バージョン**: Chrome 71+, Firefox 65+, Safari 14+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 4. 並び替え・検索は `Intl.Collator` でロケール対応する

文字列の sort / 検索 / 比較は `Array.prototype.sort()` ではなく `Intl.Collator` を使う。
ロケールごとの文字順序（ドイツ語の ß, スウェーデン語の å, 日本語の濁音）を正しく扱う。

**根拠**:
- 標準の `String.prototype.localeCompare()` も `Intl.Collator` を内部で使うが、`Intl.Collator` のインスタンスを再利用するほうが高速
- ドイツ語の `ß` は他言語と扱いが異なる
- 日本語のかな・カタカナ・濁音半濁音の順序は CLDR データで規定
- 大文字小文字・アクセント・記号の扱いをオプションで制御可能

**コード例**:
```ts
const items = ['Äpfel', 'Apfel', 'Banane', 'Birne'];

// Bad: 単純な sort はバイナリ比較（言語規則に従わない）
items.sort();
// → ['Apfel', 'Banane', 'Birne', 'Äpfel'] （Ä が a の後扱い）

// Good: ドイツ語ルールで sort
const collator = new Intl.Collator('de-DE');
items.sort(collator.compare);
// → ['Apfel', 'Äpfel', 'Banane', 'Birne']（Ä を A と同じ位置で比べ、アクセントの差は後で区別する）

// 日本語
const japaneseItems = ['さくら', 'カキ', 'りんご', 'みかん'];
const jaCollator = new Intl.Collator('ja-JP');
japaneseItems.sort(jaCollator.compare);
// → ['カキ', 'さくら', 'みかん', 'りんご']（あ行→か行→さ行 の順）

// オプション
new Intl.Collator('ja-JP', {
  sensitivity: 'base',           // base / accent / case / variant
  caseFirst: 'upper',            // 大文字を先に
  numeric: true,                  // "file2" < "file10"
  ignorePunctuation: true,        // 句読点を無視
}).compare('file10', 'file2');    // → 1（数値として比較）
```

**`sensitivity` の値**:
| 値 | 'a' vs 'A' | 'a' vs 'á' |
|---|---|---|
| `base` | 等しい | 等しい |
| `accent` | 等しい | 異なる |
| `case` | 異なる | 等しい |
| `variant` | 異なる | 異なる |

**実用例**:
```ts
// ユーザー名で大文字小文字を区別せずソート
const users = [{ name: 'Alice' }, { name: 'bob' }, { name: 'Charlie' }];
const collator = new Intl.Collator(undefined, { sensitivity: 'base' });
users.sort((a, b) => collator.compare(a.name, b.name));
// → [{name:'Alice'}, {name:'bob'}, {name:'Charlie'}]

// ファイル名で数値順
const files = ['file1.txt', 'file2.txt', 'file10.txt', 'file20.txt'];
const numericCollator = new Intl.Collator(undefined, { numeric: true });
files.sort(numericCollator.compare);
// → ['file1.txt', 'file2.txt', 'file10.txt', 'file20.txt']
```

**検索（部分一致）でも Collator を使う**:
```ts
// 「aécho」の中に「e」が含まれるか（accent insensitive）
function containsLocaleAware(haystack: string, needle: string, locale: string): boolean {
  const collator = new Intl.Collator(locale, { sensitivity: 'base' });
  // 簡易実装: substring を 1 文字ずつ比較
  for (let i = 0; i <= haystack.length - needle.length; i++) {
    if (collator.compare(haystack.slice(i, i + needle.length), needle) === 0) {
      return true;
    }
  }
  return false;
}

containsLocaleAware('café', 'cafe', 'fr-FR');  // → true
// 簡易実装の限界: needle と同じ文字数の部分文字列だけを比べるので、
// 'Straße' と 'Strasse' のように長さが違う組（compare では 0 になる）は取りこぼす
```

**サーバー側との一致**:
- DB の `ORDER BY` も locale-aware にする必要がある
- PostgreSQL: `COLLATE "ja_JP.UTF-8"` でロケール指定
- MySQL: `ORDER BY column COLLATE utf8mb4_ja_0900_as_cs`
- 検索・並び替えは「フロントで sort」と「DB で ORDER BY」を一致させる

**出典**:
- [MDN: Intl.Collator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Collator) (MDN Web Docs)
- [ECMA-402: Collator](https://tc39.es/ecma402/#collator-objects) (TC39)
- [Unicode UTS #10: Collation Algorithm](https://www.unicode.org/reports/tr10/) (Unicode)

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-10-25

---

### 5. 「見た目通りの文字数」は `.length` やスプレッドではなく `Intl.Segmenter`（`granularity: "grapheme"`）で数える

文字数制限・カウンター表示・切り詰め（truncate）で `String.prototype.length` を使うと、絵文字・結合文字・タイ語のような文字体系で見た目とずれる。人が「1 文字」と認識する単位（書記素クラスタ）で数える・分割するには `Intl.Segmenter` に `granularity: "grapheme"` を指定する。`Intl.Segmenter` は Baseline の Widely available で、ポリフィルなしで使える。

**根拠**:
- `.length` は UTF-16 コード単位の数を返す。`"👨‍👩‍👧‍👦".length` は 11、`"🇯🇵".length` は 4、`"e\u0301".length` は 2 になり、いずれも見た目は 1 文字（記事の検証結果）
- `[...str].length`（コードポイント単位）はサロゲートペアしか解決しない。結合文字や ZWJ で連結した絵文字は複数のコードポイントなので、`[..."👨‍👩‍👧‍👦"].length` は 7 のまま（記事の検証結果）
- `Intl.Segmenter` は grapheme / word / sentence の粒度で locale-sensitive に分割できる（MDN）。`segment()` の各要素は `{ segment, index, input }` で、文字数以外に「N 文字目で安全に切る」用途にも使える（記事）
- TypeScript では `tsconfig.json` の `lib` が `es2021` 以前だと `Intl.Segmenter` の型定義が含まれず型エラーになる、と記事が報告している。`es2022` 以降の `lib`（または `ES2022.Intl`）を指定する
- HTML の `maxlength` / `minlength` も UTF-16 コード単位で判定される（MDN）。Zenn の記事は Chrome 158 で `<textarea maxlength="4">` に 👍 を 3 つ入力すると 2 つしか入らなかったと報告しており、「N 文字まで」と表示する入力欄は `maxlength` だけに頼らず `Intl.Segmenter` で数えてメッセージを出す。dev.to の記事も、かな・漢字だけなら `.length` で一致してしまうためバグが見つかりにくく、絵文字を貼られて初めて制限がずれると報告している
- 注意: 書記素の分割結果は実行環境の Unicode / ICU のバージョンに依存しうるため、サーバー側の文字数上限検証と完全一致させたい場合は、同じ環境（Node.js 等）で同じ方法で数える

**コード例**:
```ts
// Good: 書記素クラスタ単位で数える（Segmenter は再利用する）
const graphemeSegmenter = new Intl.Segmenter('ja', { granularity: 'grapheme' });

export function countGraphemes(text: string): number {
  let count = 0;
  for (const _ of graphemeSegmenter.segment(text)) count++;
  return count;
}

countGraphemes('😀e\u0301あいう'); // 5
countGraphemes('👨‍👩‍👧‍👦');         // 1
countGraphemes('🇯🇵');              // 1

// Bad: コード単位・コードポイント単位で数える
'👨‍👩‍👧‍👦'.length;        // 11（UTF-16 コード単位）
[...'👨‍👩‍👧‍👦'].length;   // 7（ZWJ 連結は解決できない）
```

**アンチパターン**:
- 文字数カウンターや `maxLength` 相当のバリデーションを `.length` だけで実装する
- 表示上「N 文字まで」の入力欄を `maxlength="N"` だけで制限する（絵文字はコード単位で数えられ、N 文字より前で入力が止まる）
- 「スプレッド構文で絵文字は数えられる」と判断して合成文字・ZWJ 絵文字を検証しない

**出典引用**:
> "Intl.Segmenterは、文字列を「書記素クラスタ（grapheme cluster）」単位に分割するためのAPIです。"
> ([Intl.Segmenterで見た目通りの文字数を正確にカウントする](https://zenn.dev/ushi_osushi/articles/intl-segmenter-grapheme-count), Zenn、セクション "Intl.Segmenterで正確にカウント") ※2026-10-29に実際にfetch成功

> "The Intl.Segmenter object enables locale-sensitive text segmentation, enabling you to get meaningful items (graphemes, words or sentences) from a string."
> ([Intl.Segmenter - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter), 冒頭の概要) ※2026-10-29に実際にfetch成功

**出典**:
- [Intl.Segmenter - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter) (MDN、API の定義と Baseline: Widely available) ※2026-10-29に実際にfetch成功
- [Intl.Segmenterで見た目通りの文字数を正確にカウントする](https://zenn.dev/ushi_osushi/articles/intl-segmenter-grapheme-count) (Zenn、`.length` / スプレッドとの比較検証、TypeScript の `lib` 注意点) ※2026-10-29に実際にfetch成功
- [HTML attribute: maxlength - HTML | MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/maxlength) (MDN、`maxlength` が UTF-16 コード単位で判定されること) ※2026-12-12 fetch
  > "The length is measured in UTF-16 code units, which is often but not always equal to the number of characters."
- [JavaScriptで日本語の文字数を正しく数える：lengthではなくIntl.Segmenter](https://zenn.dev/kiyoponkun/articles/fc1a622fb5c960) (Zenn、`maxlength` の実測と半角カナ・空白除外の扱い) ※2026-12-12 fetch
  > "maxlength は「最大コード単位長（maximum code-unit length）」、つまり UTF-16 のコード単位で判定されます。"
  > (セクション "maxlength も UTF-16 で数える")
- ["How many characters is this?" is a surprisingly hard question in Japanese](https://dev.to/myself_anon11_d15c1f310/how-many-characters-is-this-is-a-surprisingly-hard-question-in-japanese-490o) (dev.to Jacob、コードポイント単位では ZWJ 絵文字・国旗が解決しない点の追加検証) ※2026-12-12 fetch
  > "Spreading the string into an array ([...str]) gives you code points, which fixes the apple but not the family or the flag."
  > (セクション "1. .length counts UTF-16 code units, not characters")

**バージョン**: Baseline Widely available（全モダンブラウザ）、TypeScript は `lib: es2022` 以降
**確信度**: 高（API と対応状況は MDN。`.length` の挙動の数値・`lib` の注意は個人記事の検証）
**最終更新**: 2026-12-12

---

### 6. 期間（「1 時間 46 分 40 秒」）は単位文字列と複数形の三項演算子で組み立てず、`Intl.DurationFormat` で表示する

再生時間・所要時間・残り時間などの期間表示を `` `${h} hour${h !== 1 ? "s" : ""}` `` のように手で組み立てると、英語の「1 か、それ以外か」の 2 通りの複数形と英語の語順・区切りしか表現できない。`Intl.DurationFormat` に locale と `style`（`"long"` / `"short"` / `"narrow"` / `"digital"`）を渡し、`{ hours, minutes, seconds }` のような期間オブジェクトを `format()` する。

**根拠**:
- `Intl.DurationFormat` は言語に応じた期間フォーマットを行う標準 API で、同じ期間・同じ呼び出しで locale ごとに単位名・区切り・接続詞（フランス語の `et` など）が切り替わる（MDN）
- 複数形の数は言語によって異なる（ロシア語・ポーランド語は 3 区分、アラビア語は最大 6 区分）ため、`!== 1 ? "s" : ""` の三項演算子は英語以外で例外もログも出さずに誤った表示になる（記事）
- `format()` に渡す期間オブジェクトの各値は整数で、符号は揃える必要がある（MDN）。記事の検証では、小数（`{ hours: 1.5 }`）や符号の混在（`{ hours: -1, minutes: 30 }`）は例外になり、`h` / `m` のような単位名の誤りは警告なしに無視され、有効なフィールドが残らないと例外になったと報告されている。秒未満は `milliseconds` フィールドと `fractionalDigits` オプションで表す
- `format()` は桁上がりしない。`{ seconds: 125 }` は `02:05` ではなく `00:125` になり、0 でない `milliseconds` は表示単位を秒までにしていても出力に現れると報告されている（記事）。総ミリ秒から時・分・秒へ分解してから渡し、秒で止めたい表示は秒単位に丸めてから渡す。秒未満の数値は `roundingMode: "trunc"`（切り捨て）で整形される（MDN）ため、カウントダウンは切り上げ・経過時間は切り捨てのように、丸め方向を呼び出し側で決める
- `format()` の出力は同じ locale でも実装ごとに異なりうる（ノーブレークスペースや双方向制御文字が入る場合がある）ため、ハードコードした文字列と比較しない（MDN）。テストのスナップショットにも直書きしない
- Baseline は Newly available（2025-03-04。Chrome / Edge 129、Firefox 136、Safari 16.4）。それより古いブラウザを対象に含める場合は機能検出してフォールバックする
- サーバー側の実行環境も対応が要る。Node.js が `Intl.DurationFormat` を持つのは 23.0.0 以降で、Node.js 22 以前では未定義になる（MDN browser-compat-data。記事も Node 22 には無いと報告）。Server Components / SSR で整形する場合は、本番の Node.js のバージョンを確認したうえで、ブラウザと同じく機能検出してフォールバックする
- TypeScript の型定義は TypeScript 6.0 の `lib.es2025.intl.d.ts` で入った。TypeScript 5.x の lib には `Intl.DurationFormat` の型が無く、下のコード例は型エラーになる。TypeScript 6.0 以降で `lib` に `es2025`（または `esnext`）を含める

**コード例**:
```ts
// Good: locale と style を渡して期間オブジェクトを整形する（formatter は再利用する）
const durationFormat = new Intl.DurationFormat('fr-FR', { style: 'long' });
durationFormat.format({ hours: 1, minutes: 46, seconds: 40 });
// "1 heure, 46 minutes et 40 secondes"（MDN の例）

// Good: 未対応の実行環境（Node.js 22 以前・古いブラウザ）では機能検出してフォールバックする（Server Components / SSR でも同じ）
function formatClock(locale: string, d: { hours: number; minutes: number; seconds: number }) {
  if (typeof Intl.DurationFormat === 'undefined') {
    const pad = (n: number) => String(n).padStart(2, '0');
    return `${d.hours}:${pad(d.minutes)}:${pad(d.seconds)}`; // 単位語を使わない数字だけの表示に落とす
  }
  return new Intl.DurationFormat(locale, { style: 'digital' }).format(d);
}

// Good: 符号の混在は例外になるため、ここでは絶対値に揃える（負の期間を出すなら全フィールドを同じ符号にする）。秒未満は milliseconds + fractionalDigits で表す
function toDuration(totalMs: number) {
  const ms = Math.abs(Math.trunc(totalMs));
  return {
    hours: Math.floor(ms / 3_600_000),
    minutes: Math.floor((ms % 3_600_000) / 60_000),
    seconds: Math.floor((ms % 60_000) / 1000),
    milliseconds: ms % 1000,
  };
}
new Intl.DurationFormat('en', { style: 'digital', fractionalDigits: 2 }).format(toDuration(330_500));

// Bad: 英語の 2 通りの複数形と語順しか表現できない
function formatDuration(h: number, m: number) {
  return `${h} hour${h !== 1 ? 's' : ''}, ${m} minute${m !== 1 ? 's' : ''}`;
}

// Bad: 単位名の省略・小数・符号の混在を渡す
new Intl.DurationFormat('en').format({ h: 1, m: 30 });          // 有効なフィールドがなく例外
new Intl.DurationFormat('en').format({ hours: 1.5 });           // 整数でないため例外
new Intl.DurationFormat('en').format({ hours: -1, minutes: 30 }); // 符号が混在して例外
```

**アンチパターン**:
- 期間表示のためだけに locale データ付きの npm パッケージを追加する（対象ブラウザが Baseline を満たすなら標準 API で足りる）
- `format()` の結果を `expect(...).toBe("1 hr, 46 min, 40 sec")` のように固定文字列で検証する

**出典引用**:
> "Each property's value should be an integer, and their signs should be consistent."
> ([Intl.DurationFormat.prototype.format() - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DurationFormat/format), セクション "Parameters") ※2026-11-15に実際にfetch成功

> "A two-way ternary can express exactly one rule: English's."
> ([My Duration Formatter Broke in French. Intl.DurationFormat Doesn't.](https://dev.to/parsajiravand/my-duration-formatter-broke-in-french-intldurationformat-doesnt-56gl), セクション "The ternary that only counts to two") ※2026-11-15に実際にfetch成功

**出典**:
- [Intl.DurationFormat - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DurationFormat) (MDN、API の定義・locale ごとの例・Baseline Newly available) ※2026-11-15に実際にfetch成功
- [Intl.DurationFormat.prototype.format() - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DurationFormat/format) (MDN、値は整数・符号を揃える、出力を固定文字列と比較しない) ※2026-11-15に実際にfetch成功
- [My Duration Formatter Broke in French. Intl.DurationFormat Doesn't.](https://dev.to/parsajiravand/my-duration-formatter-broke-in-french-intldurationformat-doesnt-56gl) (dev.to、手組みの複数形の破綻と、単位名・小数・符号混在の挙動の検証) ※2026-11-15に実際にfetch成功
- [Formatting Timer Readouts with Intl.DurationFormat: What It Does and What It Leaves to You](https://dev.to/wozo/formatting-timer-readouts-with-intldurationformat-what-it-does-and-what-it-leaves-to-you-a2p) (dev.to、桁上がりしない・0 でないミリ秒が出る・切り捨てによるカウントダウンの丸め方向) ※2026-11-28 fetch
  > "Pass { seconds: 125 } and you get 00:125, not 02:05."
- [Intl.DurationFormat() constructor - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DurationFormat/DurationFormat) (MDN、秒未満の単位は `roundingMode: "trunc"` で整形) ※2026-11-28 fetch
- [mdn/browser-compat-data: javascript/builtins/Intl/DurationFormat.json](https://github.com/mdn/browser-compat-data/blob/main/javascript/builtins/Intl/DurationFormat.json) (MDN browser-compat-data、Node.js は 23.0.0 で追加) ※2026-11-22 確認
- [TypeScript v6.0.2 src/lib/es2025.intl.d.ts](https://github.com/microsoft/TypeScript/blob/v6.0.2/src/lib/es2025.intl.d.ts) (TypeScript 公式リポジトリ、`Intl.DurationFormat` の型定義。v5.9.3 の lib には無い) ※2026-11-22 確認

**バージョン**: Baseline Newly available（2025-03-04。Chrome / Edge 129+、Firefox 136+、Safari 16.4+）、サーバー側は Node.js 23+、TypeScript 6.0+（`lib: es2025` 以降）
**確信度**: 高（API の仕様・対応状況は MDN と browser-compat-data、型定義は TypeScript 公式リポジトリ。単位名の誤り・小数・符号混在の具体的な挙動は個人記事の検証）
**最終更新**: 2026-11-28

---

### 7. 電話番号などの数字入力は `replace(/\D/g, '')` で消す前に ASCII の数字へ変換し、空になったら値なしとして扱う

JavaScript の `\d` は `[0-9]` だけに一致する。アラビア文字圏の数字（`٠١٢` / `۰۱۲`）や全角数字（`０１２`）は `\D` 側に入るため、「数字以外を消す」処理で番号ごと消え、例外も出ない。
数字を ASCII に変換してから記号を取り除き、空文字になった場合は保存・送信・ハッシュ化をしない。

**根拠**:
- MDN: `\d` は `[0-9]` と同じ。`\D` はその補集合なので、ASCII 以外の数字はすべて取り除かれる
- 空文字の SHA-256 は形の正しい値（`e3b0c442…`）になる。確かめずにハッシュ化すると、別々の利用者に同じ値が付く（記事は広告のコンバージョン送信を例に挙げている）
- 全角数字は `normalize('NFKC')` で ASCII になるが、アラビア文字圏の数字は変わらないので、対応する言語の範囲を個別に変換する（Node.js 22 で確認）
- 言語によって壊れ方が違う。Python の `\d` は Unicode の数字にも一致するため、空にはならず元の数字のまま残ると記事は説明している。サーバー側と同じ正規表現でも結果が揃うとは限らない

**コード例**:
```ts
// アラビア・インド数字（U+0660〜0669）と拡張アラビア・インド数字（U+06F0〜06F9）は、
// コードポイントの下位 4 ビットが 0〜9 の値になる
function toAsciiDigits(input: string): string {
  return input
    .normalize('NFKC') // 全角数字 → ASCII
    .replace(/[\u0660-\u0669\u06F0-\u06F9]/g, (d) => String(d.charCodeAt(0) & 0xf));
}

// Good: 変換してから記号を取り除き、数字が残らなければ null を返す
export function extractDigits(input: string): string | null {
  const digits = toAsciiDigits(input).replace(/\D/g, '');
  return digits === '' ? null : digits;
}

extractDigits('٠١٠٠١٢٣٤٥٦٧');   // '01001234567'
extractDigits('０９０-１２３４-５６７８'); // '09012345678'

// Bad: 全桁が消えて '' になり、エラーにもならない
// '٠١٠٠١٢٣٤٥٦٧'.replace(/\D/g, '');
```

国番号や先頭の 0 の扱いは国ごとに違う。E.164 への変換は自作せず電話番号用のライブラリに任せ、アラビア文字圏の数字を渡したテストを足す。

**アンチパターン**:
- テストデータが ASCII の数字だけで、対応ロケールのキーボードで打った数字を試していない

**出典引用**:
> "Matches any digit character. Equivalent to [0-9]."
> ([Character class escape - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape), セクション "Description") ※2026-12-25に実際にfetch成功

> "In JavaScript, \d means [0-9] and nothing else, so \D treats every Arabic digit as junk and removes it."
> ([Why replace(/\D/g, '') erases Arabic phone numbers, and how to hash them for Meta and Google](https://dev.to/ahmed-abdelhamed/why-replacedg-erases-arabic-phone-numbers-and-how-to-hash-them-for-meta-and-google-299), 冒頭) ※2026-12-25に実際にfetch成功

**出典**:
- [Character class escape - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape) (MDN、`\d` / `\D` の範囲) ※2026-12-25に実際にfetch成功
- [Why replace(/\D/g, '') erases Arabic phone numbers, and how to hash them for Meta and Google](https://dev.to/ahmed-abdelhamed/why-replacedg-erases-arabic-phone-numbers-and-how-to-hash-them-for-meta-and-google-299) (dev.to AHMED Abd Elhamed、空文字のハッシュが混ざる問題・言語ごとの違い・テストケース) ※2026-12-25に実際にfetch成功

**バージョン**: ECMAScript（全モダンブラウザ / Node.js）
**確信度**: 中（`\d` の範囲は MDN。変換と空文字の扱いは 1 記事が出典で、コード例は Node.js 22 で確認）
**最終更新**: 2026-12-25
