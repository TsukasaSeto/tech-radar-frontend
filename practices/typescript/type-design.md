# 型設計のベストプラクティス

## ルール

### 1. `type` を基本とし、宣言をマージするときだけ `interface` を使う

これはこのリポジトリの規約で、公式の推奨ではない。公式は、好みで選んでよく、迷ったら `interface` から始めるとしている。
どちらを基本にする場合も、プロジェクトの中でそろえる。

**根拠**:
- `type` は Union 型や条件型も書けるので、書き方を 1 つにそろえやすい
- `Window` のような既存の型に項目を足せるのは `interface` だけ
- `import` や `export` のあるファイルでは、`declare global` で囲まないと既存の型に足されない

**コード例**:
```ts
// Good: 通常は type
type ButtonProps = {
  label: string;
  onClick: () => void;
};

// Good: 既存の型に足すときは interface
declare global {
  interface Window {
    analyticsId?: string;
  }
}

export type { ButtonProps };
```

```ts
// Bad: モジュールの中では、別の Window 型を作るだけになる
export {};
interface Window {
  analyticsId?: string;
}
```

**出典**:
- [TypeScript Handbook: Differences Between Type Aliases and Interfaces](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces) (TypeScript公式) ※2026-12-30 確認
- [TypeScript Handbook: Global augmentation](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#global-augmentation) (TypeScript公式) ※2026-12-30 確認

**バージョン**: TypeScript 4.0+
**確信度**: 中
**最終更新**: 2026-12-30

---

### 2. 起こりうる状態を判別できる Union 型で表し、`never` で処理漏れを見つける

複数の真偽値を並べず、`status` のような判別用のプロパティを持つ Union 型で状態を表す。`switch` の `default` で `never` に代入し、分岐の漏れを型エラーにする。

**根拠**:
- `isLoading` と `error` を並べると、起こらないはずの組み合わせも表せてしまう
- Union 型にするだけでは、分岐の漏れは必ずしも見つからない。`never` への代入が必要
- どの組み合わせを許すかは画面で決める。再取得中に前のデータを出すなら、`loading` にも `data` を持たせる

**コード例**:
```tsx
type AsyncState<T> =
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };

// Good: 状態を足すと、処理漏れがエラーになる
function UserPanel({ state }: { state: AsyncState<{ name: string }> }) {
  switch (state.status) {
    case 'loading':
      return <p>読み込み中</p>;
    case 'success':
      return <p>{state.data.name}</p>;
    case 'error':
      return <p role="alert">{state.message}</p>;
    default: {
      const unhandled: never = state;
      throw new Error(`未対応の状態: ${JSON.stringify(unhandled)}`);
    }
  }
}
```

```ts
// Bad: isLoading が true で data もある、という状態も作れる
type State = { isLoading: boolean; error: Error | null; data: { name: string } | null };
```

一緒に渡せない props は `?: never` で表す。`undefined` を渡すことまで禁止するには、`exactOptionalPropertyTypes` も有効にする。

```ts
// value（制御）と defaultValue（非制御）は、どちらか一方だけ渡せる
type InputProps =
  | { value: string; onChange: (value: string) => void; defaultValue?: never }
  | { defaultValue?: string; onChange?: (value: string) => void; value?: never };
```

**出典**:
- [TypeScript Handbook: Discriminated Unions](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions) (TypeScript公式、網羅性の検査も含む) ※2026-12-30 確認

**バージョン**: TypeScript 4.0+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. 値がない場合を型に含め、`!` で消さない

値がないことがあるなら、`null` か `undefined` を型に含める。使う側は `?.`、`??`、早めの `return` で処理する。
値がない理由によって処理が変わるなら、`null` ではなく結果の型で返す（[`architecture/error-handling.md`](../architecture/error-handling.md) #2）。

**根拠**:
- `!` は `null` と `undefined` を型から消すだけで、実行時には何も確かめない
- `??` は `null` と `undefined` のときだけ既定値を使う。`||` は `0` と空文字でも既定値になる

**コード例**:
```ts
type User = { name: string; age?: number };

// Good: 早めに return すると、その後は User として扱える
function describe(user: User | null): string {
  if (!user) return 'ゲスト';
  return `${user.name}（${user.age ?? '年齢未登録'}）`;
}
```

```ts
type User = { name: string };

// Bad: user が null なら実行時に例外になる
function describe(user: User | null): string {
  return user!.name;
}
```

**出典**:
- [TypeScript Handbook: null and undefined](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#null-and-undefined) (TypeScript公式、`!` は実行時に確かめないこと) ※2026-12-30 確認

**バージョン**: TypeScript 3.7+（`?.` / `??`）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 4. 関数や入力の型は、使う項目だけを `Pick` で選ぶ

関数には、使う項目だけを受け取る型を付ける。フォームや公開用の型も、`Omit` で除くのではなく、`Pick` で必要な項目を選ぶ。

**根拠**:
- 使う項目だけを求める関数は、テストのデータが小さくなり、関係のない項目の変更に影響されない
- `Omit` では、元の型に項目を足したとき、派生した型にも入ってしまう。`passwordHash` のような項目が、気づかないうちに含まれる
- 型を絞っても、実行時の値からは消えない。外部に返すときは、返す項目だけのオブジェクトを組み立てる（[`architecture/data-access-layer.md`](../architecture/data-access-layer.md) #3）

**コード例**:
```ts
type User = { id: string; name: string; email: string; avatarUrl: string; passwordHash: string };

// Good: 使う項目だけを受け取る
function toBadgeLabel(user: Pick<User, 'name' | 'email'>): string {
  return `${user.name} <${user.email}>`;
}

// Good: 入力を許す項目を選ぶ
type CreateUserInput = Pick<User, 'name' | 'email'> & { password: string };
type UpdateUserInput = Partial<Pick<User, 'name' | 'email'>>;
```

```ts
type User = { id: string; name: string; email: string; passwordHash: string };

// Bad: passwordHash も入力の項目に残る
type CreateUserInput = Omit<User, 'id'>;
```

**出典**:
- [TypeScript Handbook: Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html) (TypeScript公式、`Pick` / `Omit` / `Partial`) ※2026-12-30 確認

**バージョン**: TypeScript 3.5+（`Omit`）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 5. 定数と設定は `as const satisfies` で定義し、型を値から作る

選択肢の一覧は `as const` で書き、Union 型を値から作る。キーが決まっている設定は、`satisfies Record<Union, V>` でキーの過不足を確かめる。

**根拠**:
- `as const` がないと、`['admin', 'viewer']` は `string[]` になり、値の情報が消える
- 型注釈（`: Record<...>`）では、値の型が広がる。`satisfies` は、型に合うことを確かめるだけで、推論した型を残す
- `satisfies` だけでは、文字列は `string` になることがある。値そのものを型に残すには `as const` と組み合わせる
- 過不足が分かるのは、キーが Union 型の場合だけ。`Record<string, V>` では、必要なキーがそろっているか分からない
- どちらもコンパイル時の検査なので、環境変数や API の値は確かめられない。実行時に検証する
- 新しいコードでは、enum より `as const` を選ぶ。enum は実行時のコードを作るので、型を消すだけの変換（Node.js の標準の実行や `erasableSyntaxOnly`）で使えない。既に enum でそろっているなら、無理に置き換えない

**コード例**:
```ts
// Good: 一覧から Union 型を作る
const ROLES = ['admin', 'editor', 'viewer'] as const;
type Role = (typeof ROLES)[number]; // 'admin' | 'editor' | 'viewer'

// Good: Role を足すと、書き忘れがエラーになる。値の型も残る
const ROLE_LABELS = {
  admin: '管理者',
  editor: '編集者',
  viewer: '閲覧者',
} as const satisfies Record<Role, string>;
```

```ts
type Role = 'admin' | 'editor' | 'viewer';

// Bad: viewer がなくてもエラーにならない
const ROLE_LABELS: Record<string, string> = { admin: '管理者', editor: '編集者' };
```

**出典**:
- [TypeScript 4.9: The satisfies Operator](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html#the-satisfies-operator) (TypeScript公式) ※2026-12-30 確認
- [TypeScript 3.4: const assertions](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#const-assertions) (TypeScript公式) ※2026-12-30 確認

**バージョン**: TypeScript 4.9+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 6. 取り違えやすい ID は Branded Types で区別する

`UserId` と `OrgId` のように、同じ `string` で取り違えると困る値に、目印の型を付ける。目印を付けるのは、値を検証する関数の中だけにする。
すべての文字列に付けると変換が増えるので、実際に取り違えやすいものに絞る。

**根拠**:
- 型の別名だけでは、どちらも `string` なので、引数の順番を間違えても型検査を通る
- 目印は型の上だけのもので、実行時の値には残らない
- `as UserId` をあちこちに書くと、検証していない値にも目印が付く

**コード例**:
```ts
type Brand<T, Name extends string> = T & { readonly __brand: Name };
type UserId = Brand<string, 'UserId'>;
type OrgId = Brand<string, 'OrgId'>;

// Good: 形式を確かめた値にだけ目印を付ける
function toUserId(value: string): UserId {
  if (!/^u-\d+$/.test(value)) throw new Error('UserId の形式ではありません');
  return value as UserId;
}
function toOrgId(value: string): OrgId {
  if (!/^o-\d+$/.test(value)) throw new Error('OrgId の形式ではありません');
  return value as OrgId;
}

function addMember(orgId: OrgId, userId: UserId): void {}

addMember(toOrgId('o-1'), toUserId('u-1'));
// @ts-expect-error 順番を間違えるとエラーになる
addMember(toUserId('u-1'), toOrgId('o-1'));
```

```ts
// Bad: 別名を付けただけでは区別されない
type UserId = string;
type OrgId = string;
```

**出典**:
- [Opaque Types Without unique symbol: A Lighter Branded Types Pattern](https://dev.to/gabrielanhaia/opaque-types-without-unique-symbol-a-lighter-branded-types-pattern-2ohf) (dev.to gabrielanhaia) ※2026-05-07 fetch

**バージョン**: TypeScript 4.0+
**確信度**: 中
**最終更新**: 2026-12-30

---
