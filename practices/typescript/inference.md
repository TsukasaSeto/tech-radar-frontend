# 型推論のベストプラクティス

## ルール

### 1. 関数の引数と公開する関数の戻り値に型を書き、それ以外は推論に任せる

関数の引数には型を書く。`export` する関数は、戻り値の型も書く。
初期値のある変数、モジュール内だけで使う関数の戻り値、型が文脈から決まるコールバックの引数には書かない。

**根拠**:
- 引数の型は、初期値がある場合と、コールバックのように文脈から決まる場合を除いて推論されない
- 公開する関数の戻り値を書いておくと、実装を変えたときの意図しない型の変化に気づける。これは公式の必須事項ではなく、このリポジトリの規約
- 推論できる場所に型を書くと、変更のたびに直す場所が増える

**コード例**:
```ts
// Good: 公開する関数は、引数と戻り値の型を書く
export function formatPrice(amount: number, currency = 'JPY'): string {
  return new Intl.NumberFormat('ja-JP', { style: 'currency', currency }).format(amount);
}

// Good: 変数とコールバックの引数は推論に任せる
const prices = [1200, 980];
const labels = prices.map((price) => formatPrice(price));
```

```ts
// Bad: 推論できる場所にも型を書いている
const prices: number[] = [1200, 980];
const labels: string[] = prices.map((price: number): string => `${price}円`);
```

**出典**:
- [TypeScript Handbook: Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) (TypeScript公式、型注釈と文脈からの型付け) ※2026-12-30 確認
- [TypeScript Handbook: More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html) (TypeScript公式) ※2026-12-30 確認

**バージョン**: TypeScript 4.0+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 2. 既存の関数の型は `ReturnType` / `Parameters` / `Awaited` で取り出す

関数の戻り値や引数と同じ型が必要なときは、手で書き写さず、関数から取り出す。非同期関数の戻り値は `Awaited<ReturnType<typeof fn>>` にする。

**根拠**:
- 関数を変えると、取り出した型も変わる
- `ReturnType` だけでは `Promise<T>` のままになる。`Awaited` は入れ子の `Promise` も外す
- 型を公開していないライブラリの関数にも使える
- 取り出した型の正しさは、元の関数の型で決まる。`res.json() as User` のような確かめていない型は、そのまま広がる。API の応答の検証は [`api-client/type-safety.md`](../api-client/type-safety.md) #2 を参照

**コード例**:
```ts
async function loadProfile(id: string) {
  return { id, name: 'Alice', loadedAt: new Date() };
}

// Good: 解決後の型と引数の型を、関数から取り出す
type Profile = Awaited<ReturnType<typeof loadProfile>>; // { id: string; name: string; loadedAt: Date }
type ProfileId = Parameters<typeof loadProfile>[0]; // string
```

```ts
// Bad: 手で書き写すと、関数を変えたときにずれる
type Profile = { id: string; name: string };
```

**出典**:
- [TypeScript Handbook: Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html) (TypeScript公式、`Awaited` / `Parameters` / `ReturnType`) ※2026-12-30 確認

**バージョン**: TypeScript 4.5+（`Awaited`。`ReturnType` は 2.8+、`Parameters` は 3.1+）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. 型の分からない値は `unknown` で受け取り、確かめてから使う

外部から来た値と `catch` した値は `unknown` として扱う。`typeof`、`instanceof`、`in` で必要な形まで確かめてから使い、`any` と `as` で済ませない。
API の応答のような複雑な値は、型ガードを手で書かず、スキーマで検証する（[`api-client/type-safety.md`](../api-client/type-safety.md) #2）。

**根拠**:
- `any` は型の検査を止め、代入した先にも広がる。`unknown` は、確かめるまで使えない
- `strict` が止めるのは、型を書き忘れた暗黙の `any` だけ。明示的な `any` は、lint の `@typescript-eslint/no-explicit-any` で止める
- `x is T` を返す関数の中身が正しいかどうかは、型検査では分からない。プロパティの有無だけでなく、値の型まで確かめる
- `typeof null` は `'object'` なので、`null` を別に除く
- `strict` で `unknown` になるのは `try...catch` の変数だけ。`promise.catch()` の引数は `any` のままなので、`unknown` と書く

**コード例**:
```ts
type Point = { x: number; y: number };

// Good: null を除き、値の型まで確かめる
function isPoint(value: unknown): value is Point {
  return (
    typeof value === 'object' &&
    value !== null &&
    'x' in value &&
    'y' in value &&
    typeof value.x === 'number' &&
    typeof value.y === 'number'
  );
}

// Good: Error かどうかを確かめてから message を使う
function toErrorMessage(error: unknown): string {
  return error instanceof Error ? error.message : '不明なエラー';
}

export async function run(task: () => Promise<void>) {
  try {
    await task();
  } catch (error) {
    console.error(toErrorMessage(error));
  }
  task().catch((error: unknown) => console.error(toErrorMessage(error)));
}
```

```ts
// Bad: 確かめずに型を決めている
function readX(value: any): number {
  return (value as { x: number }).x;
}
```

**出典**:
- [TypeScript Handbook: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) (TypeScript公式) ※2026-12-30 確認
- [TSConfig: useUnknownInCatchVariables](https://www.typescriptlang.org/tsconfig/useUnknownInCatchVariables.html) (TypeScript公式) ※2026-12-30 確認
- [no-explicit-any](https://typescript-eslint.io/rules/no-explicit-any/) (typescript-eslint 公式) ※2026-12-30 確認
- [use-unknown-in-catch-callback-variable](https://typescript-eslint.io/rules/use-unknown-in-catch-callback-variable/) (typescript-eslint 公式、`promise.catch()` の引数を `unknown` にさせる規則) ※2026-12-30 確認

**バージョン**: TypeScript 4.9+（`in` で確かめた後に `value.x` を参照する書き方）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 4. `filter` では、除きたい値を明示して比べる

`null` と `undefined` を除くときは `x != null` と書く。`Boolean` や `!!x` は、`0` と空文字も除くので使わない。

**根拠**:
- 単純な比較なら、絞り込んだ後の型は推論される。型述語（`x is T`）を書く必要はない
- `!!x` で型が絞り込まれるかどうかは、値の型で変わる。オブジェクトと `null` の配列なら絞り込まれるが、数値や文字列では `0` と `''` も偽になるため絞り込まれない
- 戻り値を `boolean` と書いた関数や、`return` が複数ある関数では推論されない

**コード例**:
```ts
const scores = [0, 80, undefined];

// Good: 0 が残り、型は number[] になる
const valid: number[] = scores.filter((score) => score != null); // [0, 80]
```

```ts
const scores = [0, 80, undefined];

// Bad: 0 も除かれ、型も絞り込まれない
const truthy = scores.filter((score) => !!score); // 値は [80]、型は (number | undefined)[]
```

**出典**:
- [TypeScript 5.5: Inferred Type Predicates](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html#inferred-type-predicates) (TypeScript公式、推論の条件と truthiness の例) ※2026-12-30 確認

**バージョン**: TypeScript 5.5+（型述語の推論）
**確信度**: 高
**最終更新**: 2026-12-30

---
