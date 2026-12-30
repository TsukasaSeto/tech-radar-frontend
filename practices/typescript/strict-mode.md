# Strict モードのベストプラクティス

## ルール

### 1. `strict: true` を必ず有効にする

`tsconfig.json` で `strict: true` を設定し、TypeScript の全 strict 系オプションを有効にする。
新規プロジェクトでは最初から有効にし、既存プロジェクトは段階的に対応する。

**根拠**:
- `strict: true` は `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes` などを一括有効化
- null 参照エラー、暗黙の `any` など実行時バグの大多数を型チェックで防げる
- TypeScript を使う最大のメリットを享受できる
- TypeScript 6.0 で `strict` の既定値が `true` になった（7.0 も同じ）。`strict` を書いていない既存プロジェクトは 6.0 に上げた時点で全 strict 系フラグが有効になるので、以前の挙動に頼っていたなら `"strict": false` を明示する必要がある。既定値に頼らず `"strict": true` を明示して、チームへの意図を示すことを推奨
- `strict` が検査するのは TypeScript の型だけで、文字列で書いた SQL の列名などは対象外。列を改名したとき、行を `any` で返すヘルパー経由の生 SQL では、別ファイルに古い列名が残っても `tsc` の誤りは 0 件だったと報告されている（Claude Code に改名を頼んだ小規模な実験）。列名は型付き ORM のスキーマや SQL からの型生成で型に載せ、残った箇所はテストで捕まえる

**コード例**:
```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true
  }
}
```

```tsx
// strict: false の場合はエラーにならない（危険）
function greet(name) { // noImplicitAny: name は暗黙の any
  console.log(name.toUpperCase());
}

let user: User | null = null;
user.name; // strictNullChecks: null かもしれないのにアクセスできる

// strict: true なら上記はコンパイルエラー
```

**出典**:
- [TypeScript tsconfig reference: strict](https://www.typescriptlang.org/tsconfig#strict) (TypeScript公式)
- [TypeScript 6.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) (TypeScript公式、`strict` を含む既定値の変更) ※2026-10-25 確認
- [Jake Bailey さんの TypeScript ネイティブ移植基調講演をまとめた](https://zenn.dev/nishiken_zenn/articles/jake-bailey-keynote-at-tskaigi-2026) (Zenn、TypeScript 6 での strict デフォルト化・レガシー機能削除) ※2026-05-29に実際にfetch成功
- [TypeScript strict は Claude Code の改名漏れを防ぐか：生SQLは10回中10回直らず、Drizzleは9回通過](https://zenn.dev/parsetree/articles/typescript-strict-ai-rename) (Zenn Parsetree Tech Blog、列の改名を 4 通りの書き方で比較。Drizzle だけ課題の形が違う点は記事も限界として挙げている) ※2026-12-21に実際にfetch成功
  > "列名は SQL の文字列の中にあるので、strict でも tsc はそこを見ません。"
  > (セクション "実験2：「service を直して」と頼むと、strict＋生 SQL は10回中10回 report が直らなかった")

> "We wanted to change the behavior not at all and move the code to a new language"
> ([Jake Bailey さんの TypeScript ネイティブ移植基調講演をまとめた](https://zenn.dev/nishiken_zenn/articles/jake-bailey-keynote-at-tskaigi-2026), セクション "Language Selection") ※2026-05-29に実際にfetch成功

**バージョン**: TypeScript 2.3+ / TypeScript 6.0 で既定値が `true` に変更
**確信度**: 高
**最終更新**: 2026-12-21

---

### 2. `noUncheckedIndexedAccess: true` を追加で有効にする

`strict: true` に含まれないが重要な `noUncheckedIndexedAccess` も有効にする。
配列・オブジェクトへのインデックスアクセスの戻り値が `T | undefined` になり、
境界外アクセスを型チェックで検出できる。

**根拠**:
- `arr[0]` は配列が空の場合 `undefined` になるが、`strict: true` だけでは型が `T` のまま
- 境界外アクセスは実行時エラーの主な原因のひとつ
- 配列アクセス後に undefined チェックが強制され、バグを防げる
- AI エージェントが大半を書くコードベースでも効果が確認されている: `strict` に 4 フラグを足して約 202 コミットを検証した事例では、効いた跡が見つかったのはこのフラグだけで、AI は `!` ではなく `??` フォールバックやガード節で `undefined` を処理していた

**コード例**:
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true
  }
}
```

```tsx
const items = ['a', 'b', 'c'];

// noUncheckedIndexedAccess なしの場合
const first: string = items[0]; // OK（でも実行時に undefined の可能性がある）

// noUncheckedIndexedAccess ありの場合
const first: string | undefined = items[0];
if (first !== undefined) {
  console.log(first.toUpperCase()); // 安全
}
```

**出典**:
- [TypeScript tsconfig reference: noUncheckedIndexedAccess](https://www.typescriptlang.org/tsconfig#noUncheckedIndexedAccess) (TypeScript公式)
- [noUncheckedIndexedAccess など tsconfig フラグを 4 つ足して AI に書かせた。効いたのは 1 つだった](https://zenn.dev/kana001_bit/articles/loomit-strict-tsconfig) (Zenn、AI 生成コードでの効果検証) ※2026-10-20 fetch
  > "効いた跡が見つかったのは `noUncheckedIndexedAccess` だけでした。"
  > (同記事, セクション "今回の結果")

**バージョン**: TypeScript 4.1+
**確信度**: 高
**最終更新**: 2026-10-20

---

### 3. `exactOptionalPropertyTypes: true` でオプショナルプロパティを厳密に扱う

`exactOptionalPropertyTypes: true` を有効にすると、オプショナルプロパティに
`undefined` を明示的に代入しようとした場合にエラーになる。

**根拠**:
- オプショナル（プロパティが存在しない）と `undefined` 代入を区別できる
- `in` 演算子での存在チェックが正確になる
- APIのオプショナルフィールドの扱いが厳密になる
- 一方でコストも大きい: 約 20,000 行のコードベースで検出できたエラーは 1 件、回避のための条件付きスプレッドが約 111 箇所に増え、事例の著者は不採用に倒す予定としている。導入前に既存コードでの書き換え量を計測してから判断する

**コード例**:
```json
{
  "compilerOptions": {
    "strict": true,
    "exactOptionalPropertyTypes": true
  }
}
```

```tsx
type Config = {
  theme?: 'light' | 'dark';
};

// exactOptionalPropertyTypes あり
const config: Config = { theme: undefined }; // エラー
// Type 'undefined' is not assignable to type 'light' | 'dark'

// 正しい書き方
const config: Config = {}; // OK
const config: Config = { theme: 'dark' }; // OK
```

**出典**:
- [TypeScript tsconfig reference: exactOptionalPropertyTypes](https://www.typescriptlang.org/tsconfig#exactOptionalPropertyTypes) (TypeScript公式)
- [noUncheckedIndexedAccess など tsconfig フラグを 4 つ足して AI に書かせた。効いたのは 1 つだった](https://zenn.dev/kana001_bit/articles/loomit-strict-tsconfig) (Zenn、費用対効果の反例) ※2026-10-20 fetch
  （原文引用ではなく要旨。同記事, セクション "exactOptionalPropertyTypes"）

**バージョン**: TypeScript 4.4+
**確信度**: 中
**最終更新**: 2026-10-20

---

### 4. `paths` エイリアスで絶対インポートを整理し、`baseUrl` の非推奨化（TS 6.0）に対応する

相対パスの深いインポート（`../../../components/Button`）を避けるため、`paths` でエイリアスを設定する。
`baseUrl` は TypeScript 6.0 で非推奨化され、**TypeScript 7.0（7.0.2 が 2026-07-08 にリリース済み）では実際に削除された**ため、`paths` 内にディレクトリを直接埋め込む方式へ移行する。

**根拠**:
- ファイル移動時のインポートパス修正が不要になる
- コードの可読性が向上する
- `@/` プレフィックスは Next.js や Vite の標準的な慣習
- `baseUrl` は「`paths` プレフィックス」と「未マッチ bare specifier のフォールバック探索」の2役を暗黙に担っており、意図しない解決（例: node_modules にないモジュールを `./src` から探す）が発生していた。TypeScript 6.0 でこの副作用ごと非推奨化された

**コード例**:
```json
// Good: baseUrl なし — paths に ./src を直接埋め込む（TS 6.0 推奨移行先）
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@lib/*": ["./src/lib/*"]
    }
  }
}
```

```json
// Bad: baseUrl 使用（TS 6.0 非推奨 / TS 7.0 で削除）
{
  "compilerOptions": {
    "baseUrl": "./src",
    "paths": {
      "@/*": ["*"]
    }
  }
}
```

```json
// 移行猶予（TS 6.0 でのみ効くエラー抑制。7.0 では効かない。#9 参照）
{
  "compilerOptions": {
    "baseUrl": "./src",
    "ignoreDeprecations": "6.0"
  }
}
```

```tsx
// Bad: 深い相対パス
import { Button } from '../../../components/ui/Button';

// Good: エイリアスを使用
import { Button } from '@/components/ui/Button';
```

**注意**: `paths` はあくまで TypeScript の型解決にしか効かない。実行時モジュール解決（Vite / webpack / Jest 等）は各ツール側にも同等のエイリアス設定が必要。

**出典**:
- [TypeScript tsconfig reference: paths](https://www.typescriptlang.org/tsconfig#paths) (TypeScript公式)
- [TypeScriptのbaseUrlが非推奨になった！経緯と移行方法](https://zenn.dev/seekseep/articles/typescript-baseurl-deprecated-migration) (Zenn、TS 6.0 非推奨化の背景・移行パターン3種) ※2026-06-09に実際にfetch成功
- [TypeScript 7.0 【新機能まとめ】](https://qiita.com/tsubasa_k0814/items/781a2aab64b0289ca750) (Qiita、7.0 で `baseUrl` が実際に削除され `paths` 単独運用が必須になった点の確認) ※2026-08-28 fetch

> "pathsにマッチしないすべての bare specifier の探索ルートとしても働く副作用が問題でした"
> ([TypeScriptのbaseUrlが非推奨になった！経緯と移行方法](https://zenn.dev/seekseep/articles/typescript-baseurl-deprecated-migration), セクション "非推奨の理由") ※2026-06-09に実際にfetch成功

**バージョン**: TypeScript 6.0+（非推奨）/ 7.0 で削除済み（7.0.2 で確認）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 5. `skipLibCheck: true` でビルド速度を改善する

`skipLibCheck: true` は型定義ファイル（`.d.ts`）のチェックをスキップし、
ビルド速度を改善する。

**根拠**:
- サードパーティの型定義には互換性問題がある場合があり、不要なエラーを抑制できる
- ビルド時間の短縮（大規模プロジェクトで顕著）
- Next.js / Vite のデフォルト設定でも推奨されている

**コード例**:
```json
{
  "compilerOptions": {
    "strict": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "moduleResolution": "bundler",
    "module": "ESNext",
    "target": "ES2017"
  }
}
```

**出典**:
- [TypeScript tsconfig reference: skipLibCheck](https://www.typescriptlang.org/tsconfig#skipLibCheck) (TypeScript公式)

**バージョン**: TypeScript 2.0+（コード例の `moduleResolution: "bundler"` は 5.0+）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 6. `useUnknownInCatchVariables: true` で catch 節の変数を `unknown` にする

`strict: true` に含まれる `useUnknownInCatchVariables`（TS 4.4 以降で `strict` に内包）を確認し、
catch 節のエラー変数が `any` ではなく `unknown` として扱われることを活用する。
エラー処理時に型ガードで安全に絞り込む習慣をチームに定着させる。

**根拠**:
- catch 節の `e` が `any` の場合、`e.message` などへの無検証アクセスが通ってしまう
- `unknown` にすることで型ガードが強制され、エラーハンドリングの品質が上がる
- `instanceof Error` チェックがベストプラクティスとして定着する

**コード例**:
```json
{
  "compilerOptions": {
    "strict": true
    // useUnknownInCatchVariables は strict: true に含まれる（TS4.4+）
  }
}
```

```tsx
// Bad: e が any として扱われ、型チェックなしで .message にアクセス
try {
  await fetchData();
} catch (e) {
  console.error(e.message); // useUnknownInCatchVariables が false だと通る
}

// Good: unknown として正しく型ガードして処理
try {
  await fetchData();
} catch (e) {
  if (e instanceof Error) {
    console.error(e.message); // 安全
  } else {
    console.error('Unknown error:', String(e));
  }
}

// さらに良い: ユーティリティ関数で共通化
function toErrorMessage(e: unknown): string {
  return e instanceof Error ? e.message : String(e);
}

try {
  await fetchData();
} catch (e) {
  reportError(toErrorMessage(e));
}
```

**出典**:
- [TypeScript tsconfig reference: useUnknownInCatchVariables](https://www.typescriptlang.org/tsconfig#useUnknownInCatchVariables) (TypeScript公式 / 2021-09)

**バージョン**: TypeScript 4.4+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 7. `noPropertyAccessFromIndexSignature: true` でインデックスシグネチャのプロパティアクセスを厳格化する

`noPropertyAccessFromIndexSignature: true` を有効にすると、インデックスシグネチャを持つ型に対して
ドット記法（`obj.key`）でのアクセスがエラーになる。
ブラケット記法（`obj['key']`）を強制することで、コードを読む人がそのプロパティが
確定的に存在するものか、インデックスアクセスかを視覚的に区別できる。

**根拠**:
- ドット記法は「確実に存在するプロパティ」、ブラケット記法は「存在するかもしれないキー」という意図を分離できる
- インデックスシグネチャから取得した値が `undefined` になり得ることを明示的に扱わせる
- コードレビュー時にインデックスアクセスのリスク箇所を一目で識別できる

**コード例**:
```json
{
  "compilerOptions": {
    "strict": true,
    "noPropertyAccessFromIndexSignature": true
  }
}
```

```tsx
type Options = {
  timeout: number;  // 明示的なプロパティ
  [key: string]: unknown;  // インデックスシグネチャ
};

declare const opts: Options;

// OK: 明示的なプロパティはドット記法でアクセス可
console.log(opts.timeout);

// エラー: noPropertyAccessFromIndexSignature が true の場合
console.log(opts.someFlag); // ドット記法は不可

// OK: インデックスシグネチャ経由はブラケット記法を使う
console.log(opts['someFlag']); // 型は unknown
```

**出典**:
- [TypeScript tsconfig reference: noPropertyAccessFromIndexSignature](https://www.typescriptlang.org/tsconfig#noPropertyAccessFromIndexSignature) (TypeScript公式 / 2021-08)

**バージョン**: TypeScript 4.2+
**確信度**: 中
**最終更新**: 2026-05-06

---

#### 追加根拠 (2026-05-06) — ルール6「`useUnknownInCatchVariables: true` で catch 節の変数を `unknown` にする」

新たに以下の記事で `unknown` の適用範囲を catch 節の外（関数パラメータ・API レスポンス等）に広げるプラクティスが推奨された:
- [Why `unknown` is Safer Than `any` in TypeScript: How Type Narrowing Makes It Practical](https://medium.com/@najmul.myself/why-unknown-is-safer-than-any-in-typescript-how-type-narrowing-makes-it-practical-25c67a6bd0c8) (Medium najmul.myself / 2026-05) ※2026-05-06に実際にfetch成功

`unknown` はシステム境界での防御的型付けとして catch 節以外にも有効: (1) **API レスポンスの型付け** — `const data: unknown = await res.json()` として受け取り、型ガード関数で絞り込む。`any` で受け取ると型チェックが無効化され、実行時エラーを招く。(2) **汎用関数パラメータ** — 受け入れる値の型が不明な場合は `any` ではなく `unknown` を使い、型ガードによる絞り込みを関数内で強制する。型ガード関数は `is` 型述語（type predicate）を返す独立した純粋関数として定義すると再利用性が高い。

```typescript
// unknown を catch 節の外でも活用するパターン

// 1. API レスポンスを unknown で受け取り型ガードで絞り込む
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value &&
    typeof (value as Record<string, unknown>).id === 'string' &&
    typeof (value as Record<string, unknown>).name === 'string'
  );
}

async function fetchUser(id: string): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  const data: unknown = await res.json();  // any ではなく unknown
  if (!isUser(data)) throw new Error('Invalid user response shape');
  return data;  // ここで User 型として安全に扱える
}

// 2. 汎用関数パラメータに unknown を使う
function processInput(value: unknown): string {
  if (typeof value === 'string') return value.toUpperCase();
  if (typeof value === 'number') return value.toFixed(2);
  if (value instanceof Date) return value.toISOString();
  return String(value);
}
```

**確信度**: 既存（高）→ 高（catch 節外への適用拡大が Medium 実証記事で確認済み）

---

### 8. `strict: true` を段階的に導入する際は内包フラグを難易度順に有効化する

既存のコードベースに `strict: true` を一括で適用するのではなく、
内包されるフラグ（TS 5.6 以降は 9 個、それ以前は 8 個）を難易度（発生エラー数）が低い順に個別に有効化する。
`strictNullChecks` は最後に適用する（`strictPropertyInitialization` は `strictNullChecks` なしでは指定できないため、同時に有効化する）。
TS 6.0 以降は `strict` の既定値が `true` なので、段階導入中は `"strict": false` を明示してから個別のフラグを足す（書かないと最初から全フラグが有効になる）。

**根拠**:
- `strict: true` は実際には独立したフラグの束（`alwaysStrict` / `strictNullChecks` / `strictBindCallApply` / `strictBuiltinIteratorReturn` / `strictFunctionTypes` / `strictPropertyInitialization` / `noImplicitAny` / `noImplicitThis` / `useUnknownInCatchVariables`。`strictBuiltinIteratorReturn` は TS 5.6 で追加）であり、一括適用すると数千件のエラーが一度に発生する
- フラグを難易度順に有効化することで、段階的なPRで進められ、レビューが可能になる
- `strictNullChecks` だけで全エラーの60〜80%を占めるため（30kライン換算で1000〜4000件）、最後に予算を確保して臨む
- 既存プロジェクトで `strict` を一括有効化すると大量のエラーが同時発生するため、個別フラグを分けて段階導入する方針は複数の実務記事でも共通して推奨されている

**有効化推奨順序**（エラー影響が少ない順）:
1. `alwaysStrict` — ほぼコストゼロ（`"use strict"` 付与のみ。TS 6.0 以降は `false` 自体が非推奨で、常に strict mode として扱われる）
2. `noImplicitThis` — 少数（`this` パラメータ宣言で修正）
3. `useUnknownInCatchVariables` — 少数（catch節のe型ガード追加）
4. `strictBuiltinIteratorReturn` — 少数（TS 5.6+。組み込みイテレータの戻り値型が `any` から `undefined` になる）
5. `strictBindCallApply` — 少数〜中（bind/call/apply の引数型修正）
6. `strictFunctionTypes` — 中（関数パラメータの反変性）
7. `noImplicitAny` — 中〜多（型アノテーション追加）
8. `strictNullChecks` + `strictPropertyInitialization` — **最多**（全体の60〜80%、複数週分の作業。`strictPropertyInitialization` を単独で指定すると TS5052 エラーになるので、`strictNullChecks` と同時かそれ以降に有効化する）

**コード例**:
```json
// 段階1: まず低コストのフラグだけ有効化（TS 6.0 以降は "strict": false の明示が必要）
{
  "compilerOptions": {
    "strict": false,
    "alwaysStrict": true,
    "noImplicitThis": true,
    "useUnknownInCatchVariables": true
  }
}

// 最終段階: strictNullChecks を含む全フラグを有効化
{
  "compilerOptions": {
    "strict": true
  }
}
```

```typescript
// ディレクトリ単位のマイグレーション（tsconfig でスコープ分割）
// tsconfig.auth.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "strictNullChecks": true  // このディレクトリのみ先行有効化
  },
  "include": ["./src/features/auth/**/*"]
}
```

**出典**:
- [TypeScript strict Mode Is 8 Flags. Turn strictNullChecks On Last.](https://dev.to/gabrielanhaia/typescript-strict-mode-is-8-flags-turn-strictnullchecks-on-last-52mj) (dev.to gabrielanhaia / 2026-05-07) ※2026-05-07に実際にfetch成功
- [TypeScriptのstrictを段階的に有効にするためのtsconfigの設定順番](https://qiita.com/felix-jp-studio/items/6246cd224e77def4f845) (Qiita、段階導入方針の独立した裏付けとコード例) ※2026-08-05に実際にfetch成功
- [TypeScript tsconfig reference: strict](https://www.typescriptlang.org/tsconfig#strict) (TypeScript公式、strict に含まれる 9 フラグ。`strictBuiltinIteratorReturn` は 5.6 で追加) ※2026-10-25 確認

**バージョン**: TypeScript 4.0+（9 フラグ構成は 5.6+。`"strict": false` の明示が必要なのは 6.0+）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 9. TypeScript 7.0（ネイティブ Go コンパイラ）移行時は削除された `target` / `moduleResolution` オプションを事前に置き換える（6.0 時点で既にビルドが止まる点に注意）

TypeScript 7.0 系のネイティブ（Go 移植）コンパイラでは `target: "es5"` と `moduleResolution: "node"` / `"classic"` が廃止される。
移行前に `tsconfig.json` の対象オプションを確認し、`target: "ES2015"` 以上に上げる。`moduleResolution` は用途で移行先が分かれ、バンドラー（や Bun）を使うなら `module: "preserve"` + `moduleResolution: "bundler"`、Node.js で直接実行するなら `module: "nodenext"`（`moduleResolution` も `nodenext`）にする。
高速化を謳う宣伝文句（「10倍高速」等）はソースによって数値が大きく異なるため、鵜呑みにせず自プロジェクトで実測する。
**この非推奨化は 7.0 を待たず、6.0 の時点で既に `error`（終了コード2）としてビルドを止める。** `ignoreDeprecations: "6.0"` で 6.0 では黙らせられるが、7.0 ではこの設定を書いてもエラーにも警告にもならず、単に効かない（削除されたオプション自体が個別にエラーになる）。
7.0 は 7.0.2 が 2026-07-08 にリリース済み（npm の公開日時。公式ブログの発表も同日）で、削除対象は `target: "es5"` / `moduleResolution` だけではない。`baseUrl`・`downlevelIteration`・`module` の `"amd"` / `"umd"` / `"systemjs"` / `"none"`・`esModuleInterop: false` / `allowSyntheticDefaultImports: false`・namespace の `module` キーワード・import の `assert` キーワードも同時に落ちるため、**アップグレード前に tsconfig 全体を棚卸しする**。
既定値の変更は 7.0 ではなく 6.0 で入っている（`strict: true` / `module: "esnext"` / `target` は最新の ES（6.0 時点で `es2025`）/ `noUncheckedSideEffectImports: true` / `libReplacement: false` / `rootDir` は `tsconfig.json` のあるディレクトリ / `types: []`）。7.0 はこれを引き継ぎ、さらに `stableTypeOrdering` が常に有効（無効化不可）になる。特に `types` の既定が「見えている `@types` をすべて含める」から `[]` になるため、`@types/node` 等を暗黙に拾っていたプロジェクトは明示列挙が必要になる（`["*"]` で以前の挙動に戻せる）。

**根拠**:
- `target: "es5"` を指定したままアップグレードすると `error TS5023: Option 'target' cannot be 'es5'. It must be 'ES2015' or higher.` でビルドが失敗する
- `moduleResolution` の `"node"`（`"node10"`）は 6.0 で非推奨、`"classic"` は 6.0 で削除され、7.0 ではどちらも使えない。公式の移行先は、Node.js で直接実行するなら `nodenext`、バンドラーや Bun を使うなら `bundler`（Node.js で動かすコードに `bundler` は向かない）。本ファイル Rule #5 のコード例の `"bundler"` はバンドラーを使うプロジェクトの例
- ベンダー側は「10倍高速」を謳うが、独自ベンチマーク記事では型チェックのみで実測 3.3〜4.1倍にとどまったと報告されており、公称値と実測値に乖離がある。マーケティング数値をそのまま採用せず自プロジェクトで計測する
- 別の独立ベンチマーク（約10.5万行の実プロジェクト）でも tsc 6.0.3 の 2,457ms に対し tsc 7.0.2 は 535ms（4.6倍）、Go バイナリを直接叩く `tsgo` は 524ms（4.7倍、Node.js 起動オーバーヘッド約86ms を除く）と、複数ソースで「公称10倍」と「実測4〜5倍」の乖離が再現している
- 並列型チェック用の `--checkers` フラグが新設され、ワーカー数は CPU コア数に合わせるのが目安（4コア機で `--checkers 4` 相当）。既定値は 4 で、Project References のビルド並列度は別途 `--builders` が制御する（両者は掛け算で効く）。デバッグやリソース制約環境では `--singleThreaded` で並列化を切る
- `--builders` は `tsc --build` のときだけ使える。`tsc --noEmit --builders 4` は `error TS5093` になる（7.1.2 で確認）
- CI では、時間だけでなくメモリも移行の前後で測る（`tsc --extendedDiagnostics`）。並列度を上げるとメモリも増え、runner のメモリ不足で落ちた例が報告されている
- エラーが 0 件のままでは、検査の見落としに気づけない。`--noUncheckedIndexedAccess` などを一時的に足してわざとエラーを出し、新旧の出力を `sort` して `diff` で比べてから切り替える
- 削除される compilerOptions は `target: "es5"` / `moduleResolution: "node"` / `"node10"` / `"classic"` に加えて `baseUrl`・`downlevelIteration`・`module` の `"amd"` / `"umd"` / `"systemjs"` / `"none"`・`esModuleInterop: false` / `allowSyntheticDefaultImports: false`・namespace の `module` キーワード・import の `assert` キーワードにも及ぶ（いずれもハードエラー）
- 既定値の変更（6.0 から）のうち実害が出やすいのは `types`（`[]` になる）と `rootDir`（`tsconfig.json` のあるディレクトリになる）。前者は `@types/*` を暗黙に拾っていたプロジェクトで型が一斉に消えるため、`"types": ["node", "jest"]` のように明示列挙する
- テンプレートリテラル型がサロゲートペアを 1 文字として扱うようになり、`HeadTail<"😀abc">` が 6.x の `["\ud83d", "\ude00abc"]` から `["😀", "abc"]` に変わる。文字列型を 1 文字ずつ分解する型ユーティリティは挙動差分を確認する
- 7.0 系のリリース実績は 7.0.2（2026-07-08、npm の公開日時）。移行は「まず 6.0 で既定値・非推奨オプションを片付け、その後 7.0 に上げる」順が安全
- TypeScript 7.0 は API を同梱しておらず（新しい API は 7.1 以降の予定）、`require('typescript')` エントリポイントは `version` / `versionMajorMinor` のみを公開する。`typescript-eslint` はこれを検知して起動時に明示的にエラーを投げるため、素直にバージョンを上げると ESLint が1件も走らなくなる。影響するのは lint だけではない: テストコード内で `ts.createSourceFile()` などを呼んで構文木を検査している場合も、7.0 では呼び出し先が無くなる。Dependabot などのメジャー更新 PR を受ける前に、`rg -n "['\"]typescript['\"]|\\b(createSourceFile|createProgram|transpileModule)\\b" .` でテストを含めて Compiler API の利用箇所を洗い出す（型だけの import やコメントも拾い、依存ツール内部の呼び出しは拾えない）。報告された事例では、5.9.3 → 7.0.2 の更新 PR が 3 リポジトリ中 1 つでビルドが Node の型を見つけられないエラー（TS2591）で止まり、そのリポジトリはテストで Compiler API も使っていたため更新を見送った。公式も npm エイリアスで `typescript` を `@typescript/typescript6`（6.0 の API を再エクスポートし、`tsc6` を提供する）に向け、7.0 本体は `@typescript/native` などの別名で入れる構成を案内している
- TypeScript 7.1 では新しいプログラマティック API が `typescript/sync`・`typescript/async`・`typescript/ast` などの役割別エントリポイントで入ったが、6 系までの `import ts from "typescript"` とは互換ではないと報告されている。typescript-eslint の実験的バックエンド（`projectService.EXPERIMENTAL_backend`）も `typescript@^6` の併存が前提で、`parserOptions.project` や `projectService` の `allowDefaultProject` などは未対応とされる（2026-12 時点の記事の調査）。7.1 が出ても、エイリアス構成を外して `typescript` を 7 系単独にしない
- Next.js 公式 docs も「TypeScript 7 では `eslint-config-next` が typescript-eslint のために TypeScript 6 の Compiler API を必要とし、TypeScript 7 を直接 `typescript` として入れると ESLint の設定読み込みに失敗する」と明記し、同じ npm エイリアス構成を案内している
- 6.0.3 / 6.0.beta の実測検証では、非推奨オプションは「警告」ではなく error として即座にビルドを止める（`baseUrl` なら `error TS5101: Option 'baseUrl' is deprecated and will stop functioning in TypeScript 7.0.`、終了コード 2）。`ignoreDeprecations: "6.0"` を指定すれば 6.0 では抑制できるが、7.0.2 では指定しても怒られもせず単に効かない。削除されたオプションはそれぞれ `error TS5102: Option 'baseUrl' has been removed. Please remove it from your configuration.` のようにエラーになる。「7.0 が来るまでは 6.0 で猶予がある」という前提は成立しない
- TypeScript公式チームが2026年3月に公開した初期ベンチマークでは、VS Code 10.4倍・Playwright 10.1倍・TypeORM 13.5倍・date-fns 9.5倍・tRPC 9.1倍・rxjs 11.0倍と、プロジェクトごとに8〜13倍台で実測差がある。アーキテクチャは「書き直し」ではなく既存ロジック構造を保った「移植」であるため、コミュニティの再測定値（3〜5倍）との乖離は対象プロジェクトの違いや「型チェックのみ」か「emit込みフルビルド」かという測定条件差に起因する可能性が高い

**コード例**:
```jsonc
// tsconfig.json - TypeScript 7.0 で削除されたオプションを置き換える（バンドラーを使うプロジェクトの例）
{
  "compilerOptions": {
    // NG: "target": "es5" → TS 7.0 では build エラー (TS5023)
    "target": "ES2015",
    // NG: "moduleResolution": "node" / "classic" は削除済み
    // Node.js で直接実行するなら、この 2 行の代わりに "module": "nodenext" を使う
    "module": "preserve",
    "moduleResolution": "bundler",
    // TS 6.0 以降は既定が [] なので、暗黙に拾っていた型定義は明示列挙する
    "types": ["node", "jest"],
    // TS 6.0 以降の既定は tsconfig.json のあるディレクトリ。出力先の想定が違うなら明示する
    "rootDir": "./src"
  }
}
```
```bash
# 並列型チェックのワーカー数を明示する（CPUコア数を目安に）
tsc --noEmit --checkers 4
# Project References のビルドでは、プロジェクトの並列度も指定できる
tsc --build --builders 2 --checkers 4
```
typescript-eslint が TS 7.0 を拒否する場合は、公式が案内する npm エイリアスで、Compiler API が必要なツールには `typescript` として TS 6 系（`@typescript/typescript6`）を渡し、TS 7 ネイティブコンパイラは別名で入れる（package.json にはコメントを書けないので説明はここに書く）。

```json
{
  "devDependencies": {
    "@typescript/native": "npm:typescript@^7.0.2",
    "typescript": "npm:@typescript/typescript6@^6.0.2"
  }
}
```

**出典引用**:
> "error TS5023: Option 'target' cannot be 'es5'. It must be 'ES2015' or higher."
> ([TypeScript 7.0移行ガイド](https://zenn.dev/fd_ai_teacher/articles/tech-20260720094013-1), セクション "破壊的変更") ※2026-07-22に実際にfetch成功

> "TypeScript 7 was not 10x faster in my test. It was roughly 3–4x faster."
> ([TypeScript 7 Is "10x Faster."](https://medium.com/@yesimnoh/typescript-7-is-10x-faster-b6357bd60de5), セクション ベンチマーク結果) ※2026-07-22に実際にfetch成功

> "This transition ... allows the compiler to operate as compiled machine code rather than interpreted JavaScript."
> ([TypeScript 7.0 Go-Native Compiler: What SaaS Founders Need to Know](https://medium.com/@Bhalli.dev/typescript-7-0-go-native-compiler-what-saas-founders-need-to-know-ffbe2326582e), セクション本文) ※2026-07-22に実際にfetch成功

> "10倍はemitまで含むフルビルドを、VS Codeのような巨大な実アプリで測った値"
> ([TypeScript 7が来たので、自分のプロジェクトで型チェック時間を測ってみた](https://zenn.dev/var/articles/typescript-7-tsgo-benchmark), セクション "公式の10倍と、実測4.6倍の差はどこから来るか") ※2026-07-24に実際にfetch成功

> "typescript-eslint does not support TS 7.0. Please see https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-6.0"
> ([TypeScript 7に上げたらeslintが1件も走らなくなった話と、公式のalias構成](https://zenn.dev/clopy/articles/typescript7-alias-tsc6), セクション "エラー確認") ※2026-08-18に実際にfetch成功

> "6.0 は警告ではなく `error` を出して終了コード2で落ちます。TypeScript 7 を待たずに、6.0 の時点でもうビルドが止まっていました。"
> ([TypeScript 6.0 は「警告」ではなく落ちる](https://zenn.dev/clopy/articles/typescript6-deprecated-tsconfig-already-error), セクション "TypeScript 6.0 は「警告」ではなく落ちる") ※2026-08-19に実際にfetch成功

> "既存のTypeScript実装の構造やロジックをできるだけ保ったまま、Goへ忠実に移植されています"
> ([TypeScript 7は本当に10倍速い？ 公式ベンチマークからGo移植の効果を見てみる](https://zenn.dev/pug/articles/typescript-7-native-go), セクション "「書き直し」ではなく「移植」なのも重要") ※2026-08-30に実際にfetch成功

**出典**:
- [TypeScript 6.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) (TypeScript公式、既定値の変更・非推奨オプションの一覧・`ignoreDeprecations: "6.0"`・`moduleResolution` の移行先（`nodenext` / `bundler`）) ※2026-10-25 確認
- [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) (TypeScript公式ブログ、2026-07-08。6.0 の非推奨はすべてハードエラー・API 非同梱・`@typescript/typescript6` を使った併用構成・`--checkers` の既定 4) ※2026-10-25 確認
- [ESLint Plugin - Next.js Docs](https://nextjs.org/docs/app/api-reference/config/eslint) (Next.js 公式 docs、"With TypeScript 7": `eslint-config-next` は TS 6 の Compiler API が必要で、`@typescript/native` + `@typescript/typescript6` のエイリアス構成を案内) ※2026-12-20に実際にfetch成功
  > "When using TypeScript 7, eslint-config-next still needs the TypeScript 6 compiler API for typescript-eslint."
  > (セクション "With TypeScript 7")
- [ESLint を使っていると TypeScript 7 に上げられない？一次情報で追った原因と2026年12月時点の現在地](https://zenn.dev/aoken/articles/6246d9b09403ab) (Zenn aoken、TS 7.1 の新 API が役割別エントリポイントで 6 系と非互換・typescript-eslint の `EXPERIMENTAL_backend` も TS 6 の併存が必須) ※2026-12-20に実際にfetch成功
  > "TypeScript 6 の併存が引き続き必須"
  > (セクション "ブロッカー③：実験的対応（EXPERIMENTAL_backend）に残る制約")
- [TypeScript 7に上げたらeslintが1件も走らなくなった話と、公式のalias構成](https://zenn.dev/clopy/articles/typescript7-alias-tsc6) (Zenn、`typescript-eslint` の TS7.0拒否と package alias による回避策の実機検証) ※2026-08-18 fetch
- [TypeScript 6.0 は「警告」ではなく落ちる](https://zenn.dev/clopy/articles/typescript6-deprecated-tsconfig-already-error) (Zenn、5.9.3/6.0.3/7.0.2 の実機検証で `ignoreDeprecations: "6.0"` が7.0で無効になる点と、TS5101 / TS5102 の出力を確認) ※2026-08-19 fetch、2026-10-25 再確認
- [TypeScript 7.0 【新機能まとめ】](https://qiita.com/tsubasa_k0814/items/781a2aab64b0289ca750) (Qiita、削除オプションの全量・既定値変更（`types: []` / `rootDir`）・`--builders` / `--singleThreaded`・テンプレートリテラル型の Unicode 対応という追加観点) ※2026-08-28 fetch
- [Hono RPCの型チェックがメモリ不足？〜TypeScript 7 × モノレポ環境でメモリ使用量を抑える方法〜](https://tech.findy.co.jp/entry/2026/12/22/070000) (Findy Tech Blog、6.0.2 / 7.0.2 のメモリと時間の計測、並列実行での CI のメモリ不足) ※2026-12-22に実際にfetch成功
- [型チェック・Lint・整形をRust製に替えたら、検査時間が6分から1分半になった話（tsrs・Oxlint・Oxfmt）](https://zenn.dev/zozotech/articles/015c191f0ae8b8) (Zenn ZOZO、わざとエラーを出して新旧の結果を比べる方法) ※2026-12-22に実際にfetch成功
- [microsoft/TypeScript Releases](https://github.com/microsoft/TypeScript/releases) (GitHub、7.0.2 がリリース済みであることを確認。公開日時は npm で 2026-07-08) ※2026-08-28に実際にfetch成功
- [TypeScript 7.0への更新を、2つのOSSでマージして1つで見送った理由](https://zenn.dev/yusuke_shiki/articles/typescript-7-compiler-api-in-tests) (Zenn yusuke_shiki、テスト内の `ts.createSourceFile()` 利用と更新 PR 前の検索コマンド) ※2026-12-15 fetch
  > "TypeScript 7.0には、これまでのJavaScript向けコンパイラAPIが同梱されていません。"
  > (セクション "テストの中でTypeScriptを呼んでいた")
- [TypeScript 7は本当に10倍速い？ 公式ベンチマークからGo移植の効果を見てみる](https://zenn.dev/pug/articles/typescript-7-native-go) (Zenn、公式初期ベンチマークのプロジェクト別内訳（VS Code 10.4倍〜TypeORM 13.5倍）と「書き直しでなく移植」という設計意図の整理) ※2026-08-30に実際にfetch成功

> "コンパイラと言語サービスが Go にネイティブ移植され、フルビルドが 6.0 比でおおむね 8〜12倍高速に"
> ([TypeScript 7.0 【新機能まとめ】](https://qiita.com/tsubasa_k0814/items/781a2aab64b0289ca750), セクション "パフォーマンス") ※2026-08-28に実際にfetch成功

> "⑧【重要】7.0 には API がない"
> ([TypeScript 7.0 【新機能まとめ】](https://qiita.com/tsubasa_k0814/items/781a2aab64b0289ca750), セクション "⑧【重要】7.0 には API がない") ※2026-08-28に実際にfetch成功

**バージョン**: TypeScript 6.0+（非推奨オプションが即エラー化・既定値の変更）/ 7.0（2026-07-08 公式発表。`ignoreDeprecations` は効かない。7.0.2 が同日に npm で公開）
**確信度**: 高（削除・非推奨オプション、既定値の変更、エイリアス構成は公式リリースノートとブログで確認）/ 高速化の数値と診断コードは 中（情報源間で 3〜4倍・4〜5倍・8〜12倍・8〜13倍・10倍と食い違い、診断コードは 1 記事の実測）
**最終更新**: 2026-12-30

---

### 10. JSON などのモジュールを型付きで import するときは `with { type: "json" }`（Import attributes）で書き、`assert` を使わない

`import pkg from "./package.json" assert { type: "json" }` の `assert` 構文（Import assertions）は、仕様上 `with` を使う Import attributes に置き換わった。TypeScript は 5.8 の `--module nodenext` でこれをエラーにし、6.0 ではモジュール設定に関係なく非推奨としてエラーにする。Node.js 22 も `assert` を受け付けない。既存コードの `assert {` を `with {` に一括置換し、新規コードでは `with` だけを使う。

> "Thus, the asserts syntax is now deprecated in TypeScript 6.0, and using it will lead to an error"
> ([TypeScript 6.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html), セクション "Deprecated: asserts Keyword on Imports")

**根拠**:
- TypeScript 5.8 は `--module nodenext` のとき import assertion をエラーにする（`Import assertions have been replaced by import attributes. Use 'with' instead of 'assert'`）。`node18` ではまだ許可される（公式）
- TypeScript 6.0 では `asserts` キーワードの import 構文自体が非推奨になり、使うとエラーになる（公式）
- Node.js 22 は `assert` 構文の import assertion を受け付けない（TypeScript 5.8 リリースノートの記述）
- `assert` は TC39 で Stage 3 まで進んだ後、ブラウザが JSON を取りに行くリクエストの種類（`Sec-Fetch-Dest` や CSP の判定）を変えられない設計だったため、2023 年に Stage 2 へ差し戻され、`with` を使う Import attributes として作り直されたと整理されている（Findy Tech Blog）。Chrome は 126 で `assert` を削除したと報告されている
- Stage 3 の提案は「実装して試す段階」で、構文が変わるとランタイム・型チェッカー・リンター・バンドラーのすべてに影響し、ツールごとに対応時期もずれる（Node.js 22 から TypeScript 5.8 まで 10 か月の開き）。プロダクションコードで Stage 3 の構文を先取りするのは避け、使う場合は 1 か所にまとめて一括置換できるようにする（Findy Tech Blog）

**コード例**:
```ts
// Bad: Import assertions（TS 5.8 nodenext / TS 6.0 でエラー、Node.js 22 で SyntaxError）
import pkg from "./package.json" assert { type: "json" };

// Good: Import attributes（ES2025）
import pkg from "./package.json" with { type: "json" };

// Good: 動的 import でも with を使う
const { default: data } = await import("./data.json", { with: { type: "json" } });
```

**アンチパターン**:
- `assert` を残したまま `tsconfig.json` の `module` を `node18` に固定してエラーを回避する（ランタイム側の Node.js 22+ で動かなくなる問題は残る）
- Stage 3 の構文をプロダクションコードの全域に直接書く（仕様が覆ったときにツールチェーン全体の更新と全箇所の書き換えが必要になる）

**出典引用**:
> "Node.js 22 no longer accepts import assertions using the assert syntax."
> ([TypeScript 5.8 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-8.html), セクション "Restrictions on Import Assertions Under --module nodenext") ※2026-11-22に実際にfetch成功

> "Thus, the asserts syntax is now deprecated in TypeScript 6.0, and using it will lead to an error"
> ([TypeScript 6.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html), セクション "Deprecated: asserts Keyword on Imports") ※2026-11-22に実際にfetch成功

> "つまりStage 3は「確定」ではなく「実装して試す段階」です。"
> ([Stage 3でも仕様は変わる。それでもTC39のプロポーザルをJavaScriptで先取りするための判断基準](https://tech.findy.co.jp/entry/2026/11/22/070000), セクション "Stage 3は「必要な変更」が起こりうる段階") ※2026-11-22に実際にfetch成功

**出典**:
- [TypeScript 5.8 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-8.html) (TypeScript 公式、`--module nodenext` での import assertion のエラー化と Node.js 22 の非対応) ※2026-11-22 fetch
- [TypeScript 6.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) (TypeScript 公式、`asserts` キーワードの非推奨化) ※2026-11-22 fetch
- [Stage 3でも仕様は変わる。それでもTC39のプロポーザルをJavaScriptで先取りするための判断基準](https://tech.findy.co.jp/entry/2026/11/22/070000) (Findy Tech Blog、Import assertions が Stage 2 に差し戻された経緯と Stage 3 の先取り判断) ※2026-11-22 fetch

**バージョン**: TypeScript 5.8+（`--module nodenext` でエラー）/ 6.0+（全般でエラー）、Node.js 22+
**確信度**: 高
**最終更新**: 2026-11-22

---
