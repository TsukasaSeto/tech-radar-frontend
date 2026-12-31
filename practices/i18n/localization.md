# 日時・数値・通貨の表示のベストプラクティス

日時・数値・並び順・文字数を、標準の `Intl` で言語に合わせる。

> 以下の出力例は Node.js 24 のもの。細かな表記は、実行環境が持つ言語データの版で変わる。

## ルール

### 1. 日時は `Intl.DateTimeFormat` で表示し、タイムゾーンを明示する

年月日の順序や月の名前を自分で組み立てず、`Intl.DateTimeFormat` に任せる。`timeZone` を必ず指定し、どの地域の日付として見せるかを決める。

**根拠**:
- 同じ日付でも、国によって並び順・区切り・使う数字が違う。文字列を組み立てると、言語を増やすたびに書き直しになる
- `timeZone` を省くと、実行した環境の設定が使われる。サーバーとブラウザで日付が 1 日ずれ、両方で計算する部品では初期表示も食い違う（[`nextjs/server-components.md`](../nextjs/server-components.md) #3）
- 誕生日のように時刻を持たない日付は、`Date` に変換すると地域によって前日になる。`Temporal.PlainDate` を使うか、UTC の 0 時として作り `timeZone: 'UTC'` で表示する
- `Temporal.PlainYearMonth` と `PlainMonthDay` は、表示側と暦が違うと `RangeError` になる。`calendar` をそろえる

**コード例**:
```ts
// Good: 同じ時刻でも、地域によって日付が変わることを明示する
const date = new Date('2026-05-16T18:30:00Z');

new Intl.DateTimeFormat('ja-JP', { dateStyle: 'long', timeZone: 'Asia/Tokyo' }).format(date);
// 2026年5月17日
new Intl.DateTimeFormat('en-US', { dateStyle: 'long', timeZone: 'UTC' }).format(date);
// May 16, 2026
```

```ts
// Good: Temporal の年月は、暦をそろえて渡す
const month = Temporal.PlainYearMonth.from('2026-07');
new Intl.DateTimeFormat('ja', { calendar: month.calendarId }).format(month);
```

```ts
// Bad: 日本語の並びに固定され、日付も実行した環境のタイムゾーンで決まる
const label = `${date.getFullYear()}年${date.getMonth() + 1}月${date.getDate()}日`;
```

**出典**:
- [Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat) (MDN) ※2026-12-31 確認
- [Temporal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal) (MDN、対応状況) ※2026-12-31 確認
- [Time zone](https://next-intl.dev/docs/usage/configuration#time-zone) (next-intl、既定のタイムゾーン) ※2026-12-31 確認

**バージョン**: 全モダンブラウザ。`Temporal` は Baseline Newly available（2026-12。Chrome / Edge 144、Firefox 139、Safari 27.3）、Node.js 26+。型は TypeScript 6.0+ の `lib: ["esnext"]`
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. 金額・割合は `Intl.NumberFormat` で表示し、通貨と精度をデータ側で決める

桁区切り・小数点・通貨記号の位置は `Intl.NumberFormat` に任せる。通貨は表示言語から決めず、金額と一緒に持つ。

**根拠**:
- 通貨の指定は見た目を変えるだけで、換算はしない。言語に合わせて通貨を変えると、1,000 円が 1,000 ドルと表示される
- 大きな数や小数の金額を `number` に変換すると、桁が失われる。`format()` は数値の文字列や `BigInt` も受け取るので、変換せずに渡す
- `style: 'percent'` は値を 100 倍して表示する。`12.3` のように百分率で持っている値は、100 で割ってから渡す
- 「123万」のような短い表記には `notation: 'compact'` を使う。`compactDisplay` だけでは変わらない
- 出力には、通常の空白と違う文字が入ることがある。テストで、空白まで含めた完全一致を期待しない

**コード例**:
```ts
// Good: 通貨は金額と一緒に持ち、言語は表示にだけ使う
type Money = { amount: Intl.StringNumericLiteral; currency: string };

export function formatMoney({ amount, currency }: Money, locale: string) {
  return new Intl.NumberFormat(locale, { style: 'currency', currency }).format(amount);
}

formatMoney({ amount: '9007199254740993', currency: 'JPY' }, 'en-US');
// ¥9,007,199,254,740,993
```

```ts
// Bad: 言語から通貨を決め、number への変換で桁を失う
const currency = locale === 'ja' ? 'JPY' : 'USD';
new Intl.NumberFormat(locale, { style: 'currency', currency }).format(Number('9007199254740993'));
// ja では ￥9,007,199,254,740,992
```

**出典**:
- [Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat) (MDN) ※2026-12-31 確認
- [Intl.NumberFormat.prototype.format()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/format) (MDN、文字列と BigInt の扱い) ※2026-12-31 確認
- [NumberFormat() constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat) (MDN、notation と percent) ※2026-12-31 確認

**バージョン**: 全モダンブラウザ。文字列を桁落ちなしで渡すのは Chrome 106 / Firefox 116 / Safari 15.4 以降、型は `lib: ["es2023"]` 以降
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. 相対時刻は、経過時間と暦の日付を分けて計算し、`Intl.RelativeTimeFormat` で表示する

`Intl.RelativeTimeFormat` は、渡した数と単位を文にするだけで、差の計算や単位の選択はしない。「3 時間前」のような経過時間と、「昨日」のような暦の日付は、別々に計算する。

**根拠**:
- 24 時間で割って丸めると、一昨日の 23 時が「昨日」と表示されることがある。「昨日」を使うなら、利用者のタイムゾーンで日付の差を数える
- 経過時間は切り捨てる。四捨五入すると、59 分 40 秒が「60 分前」になる
- 月を 30 日、年を 365 日とみなす計算は、実際の暦とずれる。古いものは相対表示をやめ、日付を出す
- `numeric: 'auto'` は「1 日前」を「昨日」に変える。暦の日付を数えたときだけ使う
- 「今」はサーバーとブラウザで違う。初回の表示には同じ基準時刻を使う（[`nextjs/server-components.md`](../nextjs/server-components.md) #3）

**コード例**:
```ts
// Good: 24 時間以内は経過時間、それより前は日付を出す
export function formatElapsed(date: Date, now: Date, locale: string, timeZone: string) {
  const minutes = Math.floor((now.getTime() - date.getTime()) / 60_000);
  if (minutes < 0 || minutes >= 24 * 60) {
    return new Intl.DateTimeFormat(locale, { dateStyle: 'medium', timeZone }).format(date);
  }
  const relative = new Intl.RelativeTimeFormat(locale, { numeric: 'always' });
  return minutes < 60
    ? relative.format(-minutes, 'minute')
    : relative.format(-Math.floor(minutes / 60), 'hour');
}
```

```ts
// Good: 「昨日」は、利用者のタイムゾーンでの日付の差から決める
function dayNumber(date: Date, timeZone: string) {
  const parts = new Intl.DateTimeFormat('en-US', {
    calendar: 'gregory',
    numberingSystem: 'latn',
    timeZone,
    year: 'numeric',
    month: 'numeric',
    day: 'numeric',
  }).formatToParts(date);
  const value = (type: string) => Number(parts.find((part) => part.type === type)?.value);
  return Date.UTC(value('year'), value('month') - 1, value('day')) / 86_400_000;
}

export function formatCalendarDay(date: Date, now: Date, locale: string, timeZone: string) {
  const days = dayNumber(date, timeZone) - dayNumber(now, timeZone);
  return new Intl.RelativeTimeFormat(locale, { numeric: 'auto' }).format(days, 'day');
}
```

```ts
// Bad: 25.5 時間前（一昨日の 23 時）を「昨日」と表示する
const days = Math.round((date.getTime() - now.getTime()) / 86_400_000);
new Intl.RelativeTimeFormat('ja', { numeric: 'auto' }).format(days, 'day');
```

**出典**:
- [Intl.RelativeTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/RelativeTimeFormat) (MDN) ※2026-12-31 確認
- [RelativeTimeFormat() constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/RelativeTimeFormat/RelativeTimeFormat) (MDN、numeric の既定値) ※2026-12-31 確認

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. 言語に合わせた並び替えには、`Intl.Collator` の比較関数を使う

人が読む一覧は、`sort()` に `Intl.Collator` の `compare` を渡して並べる。比較関数は 1 回作って使い回す。

**根拠**:
- 引数なしの `sort()` は文字コードの順に並べる。`Ä` が `Z` より後ろになり、`file10` が `file2` より前に来る
- `numeric: true` を付けると、文字列の中の数字を数として比べる
- 漢字は読みの順にならない。五十音順にしたい氏名や地名には、読み仮名の項目を持たせて比べる
- `Intl.Collator` は 2 つの文字列全体を比べるもので、部分一致の検索には使えない。検索は、検索用のサービスやデータベースの機能で行う
- サーバーでページを分けた一覧は、ブラウザで並べ直さない。照合の規則がデータベースと違うと、ページをまたいだ順序が崩れる

**コード例**:
```ts
// Good
const collator = new Intl.Collator('de', { numeric: true });

['Zebra', 'Äpfel', 'Apfel'].toSorted(collator.compare); // ['Apfel', 'Äpfel', 'Zebra']
['file10', 'file2'].toSorted(collator.compare); // ['file2', 'file10']
```

```ts
// Bad: 文字コードの順になる
['Zebra', 'Äpfel', 'Apfel'].toSorted(); // ['Apfel', 'Zebra', 'Äpfel']
```

**出典**:
- [Intl.Collator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Collator) (MDN) ※2026-12-31 確認
- [Collator() constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Collator/Collator) (MDN、usage と numeric) ※2026-12-31 確認
- [Unicode Collation Algorithm](https://www.unicode.org/reports/tr10/) (Unicode) ※2026-12-31 確認

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-31

---

### 5. 文字数の上限は単位を決め、見た目の文字数なら `Intl.Segmenter` で数える

絵文字や結合文字は、見た目が 1 文字でも `.length` では複数になる。利用者に「残り N 文字」と見せるなら、`Intl.Segmenter` の `grapheme`（書記素。人が 1 文字と感じる単位）で数える。

**根拠**:
- `.length` は UTF-16 の単位で数える。家族の絵文字 `👨‍👩‍👧‍👦` は 11、国旗 `🇯🇵` は 4 になる。`[...text].length` でも、家族の絵文字は 7 になる
- HTML の `maxlength` も UTF-16 の単位で数える。同じ N を指定すると、書記素の上限より先に入力が止まる。書記素で制限する欄では `maxlength` を外すか、大きな値にする
- データベースの列や外部 API の上限は、バイト数や文字コードの数で決まることがある。画面の上限とは別に、送信先の単位でも検証する
- 分割の結果は Unicode の版で変わる。最終的な判定は、サーバーの 1 か所で行う

**コード例**:
```ts
// Good
const segmenter = new Intl.Segmenter('ja', { granularity: 'grapheme' });

export function countGraphemes(text: string): number {
  return Array.from(segmenter.segment(text)).length;
}

countGraphemes('👨‍👩‍👧‍👦🇯🇵か\u3099'); // 3
```

```ts
// Bad: 見た目は 3 文字だが、17 と数える
'👨‍👩‍👧‍👦🇯🇵か\u3099'.length;
```

**出典**:
- [Intl.Segmenter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter) (MDN) ※2026-12-31 確認
- [HTML attribute: maxlength](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/maxlength) (MDN、UTF-16 の単位で数える) ※2026-12-31 確認
- [Unicode Text Segmentation](https://www.unicode.org/reports/tr29/) (Unicode、書記素の定義) ※2026-12-31 確認

**バージョン**: 全モダンブラウザ（Baseline Widely available）。型は `lib: ["es2022"]` 以降
**確信度**: 高
**最終更新**: 2026-12-31

---

### 6. 「1 時間 46 分」のような期間は、単位に分けてから `Intl.DurationFormat` で表示する

期間は、時・分・秒に分けた整数にしてから `Intl.DurationFormat` に渡す。単位の名前や複数形を自分で組み立てない。

**根拠**:
- 単位の名前・複数形・区切り方は言語ごとに違う。`hour` に `s` を付ける分岐は、英語でしか成り立たない
- `format()` は繰り上げをしない。`{ seconds: 125 }` を渡しても、2 分 5 秒にはならない
- 小数や、正と負の混在は `RangeError` になる。型検査では見つからない
- 端数の丸めは先に決める。経過時間は切り捨て、残り時間は切り上げが自然に見える
- 出力の空白や記号は実行環境で変わりうるので、テストで固定の文字列と完全一致させない

**コード例**:
```ts
// Good: 分けてから渡す
export function toDuration(totalSeconds: number) {
  const seconds = Math.max(0, Math.floor(totalSeconds));
  return {
    hours: Math.floor(seconds / 3600),
    minutes: Math.floor((seconds % 3600) / 60),
    seconds: seconds % 60,
  };
}

new Intl.DurationFormat('fr', { style: 'long' }).format(toDuration(6400));
// 1 heure, 46 minutes et 40 secondes
```

```ts
// Bad: 英語の複数形しか表せない
const label = `${hours} hour${hours !== 1 ? 's' : ''}`;
```

**出典**:
- [Intl.DurationFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DurationFormat) (MDN、対応状況) ※2026-12-31 確認
- [Intl.DurationFormat.prototype.format()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DurationFormat/format) (MDN、整数と符号の条件) ※2026-12-31 確認

**バージョン**: Baseline Newly available（2025-03。Chrome / Edge 129、Firefox 136、Safari 16.4）、Node.js 23+。型は TypeScript 6.0+ の `lib: ["es2025"]` 以降。これより古いブラウザに対応するなら、`new` の前に `'DurationFormat' in Intl` で確かめる
**確信度**: 高
**最終更新**: 2026-12-31

---

### 7. 数字の入力は ASCII に変換してから検証し、変換できない数字は捨てずにエラーにする

`replace(/\D/g, '')` は、ASCII 以外の数字も「数字ではない」とみなして消す。対応する数字を ASCII に変換し、それ以外が残ったら入力エラーにする。

**根拠**:
- JavaScript の `\d` は `[0-9]` だけに一致する。全角やアラビア文字圏の数字は `\D` に含まれ、例外も出さずに消える
- 一部だけ消えると、別の番号として保存される。`12３4` が `124` になっても、空ではないので後の検証を通る
- `normalize('NFKC')` は、`①` や `²` も数字に変える。受け付ける数字の範囲を明示して変換する
- 電話番号は、`+` や内線番号にも意味がある。数字だけにせず、libphonenumber などの専用のライブラリに渡す（入力欄は [`web-standards/html.md`](../web-standards/html.md) #2）

**コード例**:
```ts
// Good: 全角、アラビア・インド数字、ペルシア語などの数字を受け付ける会員番号
export function parseMemberNumber(input: string): string | null {
  const ascii = input
    .trim()
    .replace(/[\uFF10-\uFF19\u0660-\u0669\u06F0-\u06F9]/g, (digit) =>
      String(digit.charCodeAt(0) & 0xf),
    )
    .replace(/[\s-]/g, '');
  return /^\d{8}$/.test(ascii) ? ascii : null;
}

parseMemberNumber('１２３４-５６７８'); // '12345678'
parseMemberNumber('1234567८'); // null（対応していない数字）
```

```ts
// Bad: 対応していない数字だけが消え、別の番号になる
const memberNumber = '12３4'.replace(/\D/g, ''); // '124'
```

**出典**:
- [Character class escape](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape) (MDN、\d と \D の範囲) ※2026-12-31 確認
- [Unicode Normalization Forms](https://www.unicode.org/reports/tr15/) (Unicode、NFKC の変換) ※2026-12-31 確認
- [libphonenumber](https://github.com/google/libphonenumber) (Google) ※2026-12-31 確認

**バージョン**: ECMAScript 2015+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 8. 名前や検索語は、NFC にそろえてから保存し、比べる

「が」や「ñ」には、1 つのコードで表す形と、文字と記号を組み合わせる形がある。見た目は同じでも `===` では一致しない。保存する前と検索する前の両方で、`normalize('NFC')` を通す。

**根拠**:
- 片方だけそろえても一致しない。既に保存した値があるなら、それも変換する
- 重複の検査は、そろえた後の値で行う
- `NFKC` は `①` を `1` に変えるなど、元に戻せない置き換えをする。名前の保存には使わず、数字の入力は #7 のように変換する範囲を決める
- 名前を `[A-Za-z]` で検証しない。`Peña` のような実在の名前を拒否してしまう。空でないことと長さだけを確かめる

**コード例**:
```ts
// Good
export function normalizeText(value: string): string {
  return value.normalize('NFC').trim();
}

normalizeText('か\u3099') === normalizeText('が'); // true
```

```ts
// Bad: 見た目が同じ名前を、別の値とみなす
'か\u3099' === 'が'; // false
```

**出典**:
- [String.prototype.normalize()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/normalize) (MDN、NFC と NFKC の違い) ※2027-01-01 確認
- [Peña !== Peña: 4 bugs one letter causes in your app](https://dev.to/copyenyeletter/pena-pena-4-bugs-one-letter-causes-in-your-app-4j12) (dev.to copyenyeletter、保存と検索でそろえる理由と名前の検証) ※2027-01-01 確認

**バージョン**: ECMAScript 2015+
**確信度**: 高
**最終更新**: 2027-01-01

---
