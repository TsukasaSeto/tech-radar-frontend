# ジェネリクスのベストプラクティス

## ルール

### 1. 型パラメータの制約は、必要なプロパティだけにする

型パラメータのプロパティを使うときは、`extends` で必要な形だけを求める。引数どうしの関係は `K extends keyof T` で表す。

**根拠**:
- 制約がないと、型パラメータのプロパティは参照できない
- 制約が広すぎると、使える型が減る。`User` 全体ではなく `{ id: string }` を求める
- `keyof` は、辞書型（`Record<string, V>`）ではキーがあることを保証しない。`noUncheckedIndexedAccess` を有効にしても、関数の戻り値に `undefined` は付かない。辞書には `V | undefined` を返す関数か `Map` を使う

**コード例**:
```ts
// Good: id があればどの型でも使える
function findById<T extends { id: string }>(items: readonly T[], id: string): T | undefined {
  return items.find((item) => item.id === id);
}

// Good: キーと戻り値の型が結び付く
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const age = getProperty({ name: 'Alice', age: 30 }, 'age'); // number

// Good: 辞書では、キーがない場合を戻り値に含める
function lookup<V>(dict: Record<string, V>, key: string): V | undefined {
  return Object.hasOwn(dict, key) ? dict[key] : undefined;
}
```

```ts
// Bad: 型は string だが、実行時は undefined になる
declare function getProperty<T, K extends keyof T>(obj: T, key: K): T[K];
const dict: Record<string, string> = {};
getProperty(dict, 'missing').trim();
```

**出典**:
- [TypeScript Handbook: Generic Constraints](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-constraints) (TypeScript公式) ※2026-12-30 確認

**バージョン**: TypeScript 2.1+（`Object.hasOwn` は `lib` に ES2022 以降が必要）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 2. ジェネリクスは、型どうしを結び付けるときだけ使う

型パラメータは、引数と戻り値、または引数どうしの型を連動させるために使う。連動させるものがなければ、Union 型か `unknown` で書く。
呼び出し方が複数ある関数も、戻り値の型が同じなら Union 型の引数にする。

**根拠**:
- 公式の指針は、型パラメータはできるだけ少なくし、2 か所以上で使うこと。戻り値の型が推論される場合は、その戻り値も 1 か所に数える
- 公式は、可能ならオーバーロードより Union 型の引数を優先するとしている。オーバーロードした関数では、`Parameters` と `ReturnType` が最後のシグネチャだけを見る点にも注意する
- 入力によって戻り値の型が変わるなら、関数を分けるか、オーバーロードを使う。条件型の戻り値を `as` で合わせると、分岐ごとの返し間違いを型検査で見つけられない

**コード例**:
```ts
// Good: 連動させる型がないので Union 型で足りる
function format(value: string | number): string {
  return String(value);
}

// Good: 引数と戻り値の型が結び付く
function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}

// Good: 呼び出し方は複数あるが、戻り値の型は同じ
type UserQuery = { kind: 'byIds'; ids: string[] } | { kind: 'byRole'; role: string };
function buildQuery(query: UserQuery): string {
  switch (query.kind) {
    case 'byIds':
      return new URLSearchParams(query.ids.map((id) => ['id', id])).toString();
    case 'byRole':
      return new URLSearchParams({ role: query.role }).toString();
  }
}
```

```ts
// Bad: T は 1 か所にしか出てこない
function format<T extends string | number>(value: T): string {
  return String(value);
}

// Bad: as が、分岐ごとの返し間違いを隠す
type User = { id: string };
type Result<K extends 'one' | 'many'> = K extends 'one' ? User : User[];
function query<K extends 'one' | 'many'>(kind: K): Result<K> {
  return [{ id: 'u-1' }] as Result<K>; // 'one' でも配列を返してしまう
}
```

**出典**:
- [TypeScript Handbook: Guidelines for Writing Good Generic Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html#guidelines-for-writing-good-generic-functions) (TypeScript公式、型パラメータの数と使う回数) ※2026-12-30 確認
- [TypeScript Handbook: Writing Good Overloads](https://www.typescriptlang.org/docs/handbook/2/functions.html#writing-good-overloads) (TypeScript公式、オーバーロードより Union 型の引数) ※2026-12-30 確認
- [TypeScript Handbook: Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html) (TypeScript公式、オーバーロードでは最後のシグネチャを使う) ※2026-12-30 確認

**バージョン**: TypeScript 4.0+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. 条件型は標準の型で足りないときだけ書き、分配に注意する

まず `Awaited`、`NonNullable`、`Extract` などの標準の型で書けないかを確かめる。自作する場合は、意味ごとに名前を付けて分ける。
Union 型を渡すと、条件型はメンバーごとに適用される（分配）。まとめて判定したい場合は `[T]` で包む。

**根拠**:
- 標準の型は広く知られており、読む人に意図が伝わりやすい
- 名前のない分岐を入れ子にすると、何を判定しているか読み取りにくく、エラーの表示も長くなる
- 分配が起きるのは、`T extends ...` のように、型パラメータをそのまま判定する場合だけ

**コード例**:
```ts
type User = { id: string };

// Good: 標準の型で足りる
type Loaded = Awaited<Promise<User[]>>; // User[]

// Good: 自作する型は、意味ごとに名前を付けて組み合わせる
type ElementOf<T> = T extends readonly (infer U)[] ? U : never;
type Item = ElementOf<Loaded>; // User

// 分配される: string[] | number[]
type ToArray<T> = T extends unknown ? T[] : never;
type A = ToArray<string | number>;

// 分配されない: (string | number)[]
type ToArrayTogether<T> = [T] extends [unknown] ? T[] : never;
type B = ToArrayTogether<string | number>;
```

```ts
// Bad: 何を判定しているか読み取りにくく、標準の Awaited も作り直している
type Unwrap<T> = T extends Promise<infer U>
  ? U extends (infer V)[] ? (V extends object ? Readonly<V> : V) : U
  : T;
```

**出典**:
- [TypeScript Handbook: Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html) (TypeScript公式、`infer` と分配) ※2026-12-30 確認
- [TypeScript Handbook: Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html) (TypeScript公式) ※2026-12-30 確認

**バージョン**: TypeScript 4.5+（`Awaited`）
**確信度**: 高
**最終更新**: 2026-12-30

---
