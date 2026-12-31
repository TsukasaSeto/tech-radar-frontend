# API レスポンスキャッシュ戦略のベストプラクティス

> クライアント側のキャッシュ（TanStack Query / SWR）を扱う。Next.js のサーバー側のキャッシュは [`nextjs/caching.md`](../nextjs/caching.md) を参照。

## ルール

### 1. クライアントのキャッシュは、更新処理の複雑さで SWR と TanStack Query を選ぶ

取得が中心で、更新後に取り直せば足りるなら SWR で十分。複数の画面にまたがる無効化、楽観的更新、サーバーでの先読みが要るなら TanStack Query を使う。1 つのアプリで両方を使わない。

**根拠**:
- キャッシュが 2 つあると、片方を更新しても、もう片方は古いまま残る
- 既に Redux Toolkit を使っているなら、RTK Query で足りるかを先に確かめる
- どちらも、取得関数が失敗を throw したときだけエラーとして扱う。`fetch` は 4xx / 5xx でも reject しないので、自分で throw する
- SWR の `dedupingInterval` は、同じキーのリクエストをまとめる時間。データの鮮度を保証するものではない

**コード例**:
```tsx
// Good: 取得が中心の画面は SWR で足りる
import useSWR from 'swr';
import { userSchema } from '@/lib/schemas/user';

async function fetchUser(url: string) {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return userSchema.parse(await res.json());
}

export function useUser(id: string) {
  return useSWR(`/api/users/${encodeURIComponent(id)}`, fetchUser);
}
```

```ts
// Bad: 404 や 500 の本文が data に入り、error は空のままになる
const fetcher = (url: string) => fetch(url).then((res) => res.json());
```

**出典**:
- [SWR: Error Handling](https://swr.vercel.app/docs/error-handling) (SWR公式、throw したエラーが `error` に入る) ※2026-12-31 確認
- [SWR: API](https://swr.vercel.app/docs/api) (SWR公式、`dedupingInterval`) ※2026-12-31 確認
- [TanStack Query: Query Functions](https://tanstack.com/query/latest/docs/framework/react/guides/query-functions) (TanStack公式、`fetch` では自分で throw する) ※2026-12-31 確認

**バージョン**: TanStack Query 5+、SWR 2+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. `staleTime` はデータの変わりやすさで決め、`gcTime` と区別する

`staleTime` は「取り直さなくてよい時間」、`gcTime` は「使われなくなったキャッシュを残す時間」。全体の既定値を決め、違うものだけクエリごとに指定する。

**根拠**:
- 既定の `staleTime: 0` でも、キャッシュは残る。マウント、フォーカス、再接続のたびに、裏で取り直すという意味になる
- `gcTime` の既定は 5 分。画面で使っている間は、古くなっても消えない
- `Infinity` は、`invalidateQueries` を呼べば取り直す。`'static'` は、それでも取り直さない
- `refetchInterval` は、タブが裏にあると止まる。続けるには `refetchIntervalInBackground` が要る
- キャッシュの値で次のリクエストのキーを組むと、古い値のまま送られることがある。元の値を保存したときに、`setQueryData` で新しい値に置き換える。`invalidateQueries` は、画面で使っていないクエリの値をすぐには置き換えない

**コード例**:
```ts
// Good: 全体の既定値を決める
const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 60_000 } },
});

// Good: めったに変わらないものだけ長くする
export const prefecturesQuery = queryOptions({
  queryKey: ['prefectures'],
  queryFn: fetchPrefectures,
  staleTime: Infinity,
});

// Good: 保存した値を、そのままキャッシュに入れる
export function useSaveSettings() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: saveSettings,
    onSuccess: (saved) => queryClient.setQueryData(['settings'], saved),
  });
}
```

```ts
// Bad: 取り直しを減らすつもりで gcTime を延ばす（staleTime は 0 のまま）
useQuery({ queryKey: ['settings'], queryFn: fetchSettings, gcTime: 60 * 60_000 });
```

**出典**:
- [TanStack Query: Important Defaults](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults) (TanStack公式、`staleTime` と `gcTime` の既定値、`Infinity` と `'static'` の違い) ※2026-12-31 確認
- [TanStack Query: Polling](https://tanstack.com/query/latest/docs/framework/react/guides/polling) (TanStack公式、裏のタブでの動作) ※2026-12-31 確認
- [TanStack Query: Query Invalidation](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation) (TanStack公式、画面で使っているクエリだけを取り直す) ※2026-12-31 確認
- [たまに出るサーバーエラーを追ったら、SWR が古いキャッシュを返していた話](https://zenn.dev/loglass/articles/7b94cb6e64c5d8) (ログラス テックブログ、古い値から次のリクエストを組む不具合) ※2026-11-13に実際にfetch成功

**バージョン**: TanStack Query 5+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. クエリキーは、リソースごとのファクトリで作る

キーを文字列で直接書かず、`userKeys` のようなオブジェクトにまとめて、そのリソースのクエリの近くに置く。階層は `all → lists → list(条件) → details → detail(id)` にそろえる。

**根拠**:
- 先頭が一致するキーは、まとめて無効化できる。階層がそろっていれば「一覧だけ」「この 1 件だけ」を同じ書き方で指定できる
- 書き間違えると、同じデータが別のキャッシュに分かれる
- オブジェクトの中の順番は区別されないが、配列の順番は区別される。検索条件はオブジェクトで渡す
- 結果を変える値は、すべてキーに入れる。ログイン中の利用者が替わるときは、キャッシュを消す（`queryClient.clear()`）

**コード例**:
```ts
// Good: features/users/query-keys.ts
export const userKeys = {
  all: ['users'] as const,
  lists: () => [...userKeys.all, 'list'] as const,
  list: (filters: UserFilters) => [...userKeys.lists(), filters] as const,
  details: () => [...userKeys.all, 'detail'] as const,
  detail: (id: string) => [...userKeys.details(), id] as const,
};

// 取得関数とまとめておくと、画面と先読み（#5）で同じ指定を使える
export const userDetailQuery = (id: string) =>
  queryOptions({ queryKey: userKeys.detail(id), queryFn: () => fetchUser(id) });

// 一覧だけを無効化する
export const invalidateUserLists = (queryClient: QueryClient) =>
  queryClient.invalidateQueries({ queryKey: userKeys.lists() });
```

```ts
// Bad: 別の場所で ['users', id] と書くと、キャッシュが分かれる
useQuery({ queryKey: ['user', id], queryFn: () => fetchUser(id) });
```

**出典**:
- [TanStack Query: Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys) (TanStack公式、オブジェクトと配列の順番の扱い) ※2026-12-31 確認
- [Effective React Query Keys](https://tkdodo.eu/blog/effective-react-query-keys) (TkDodo's Blog、TanStack Query のメンテナー。機能ごとのファクトリ) ※2026-10-25 確認

**バージョン**: TanStack Query 5+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. 楽観的更新は、まず `variables` の表示で済ませ、キャッシュを書き換えるなら失敗した 1 件だけを戻す

応答を待てる操作なら、`isPending` の表示と、成功後の無効化で足りる。すぐに反映したい場所が 1 か所なら、`useMutation` が返す `variables` を表示する。複数の場所に反映するときだけ、キャッシュを書き換える。

**根拠**:
- 一覧をまるごと保存して戻すと、同時に成功した別の行の変更まで消える。変更前の値は、その行の分だけ持つ
- 書き換える前に `cancelQueries` を呼ぶ。進行中の取得が、古い値で上書きするのを防ぐ
- 取り直しは、最後の 1 件が終わったときにだけ行う。先に取り直すと、送信中の行が一瞬元に戻る
- 同じ行の更新が重なると、どちらが先に届くか分からない。送信中は、その行の操作を止める
- `mutationFn` は、失敗したら必ず reject させる。4xx を値として返す関数では、`onError` が動かず、元に戻らない（[`rest.md`](./rest.md) #3）
- 1 件だけを更新しても、その項目を含む一覧は古いまま残る。両方のキーを更新の対象にする

**コード例**:
```tsx
// Good: 表示する場所が 1 か所なら、送った値を表示する。失敗すれば自動で元の表示に戻る
export function TodoCheckbox({ todo }: { todo: Todo }) {
  const queryClient = useQueryClient();
  const { mutate, variables, isPending } = useMutation({
    mutationFn: updateTodoDone, // ({ id, done }) => Promise<Todo>。失敗したら reject する
    onSettled: () => queryClient.invalidateQueries({ queryKey: todosKey }),
  });
  return (
    <input
      type="checkbox"
      aria-label={todo.title}
      checked={isPending ? variables.done : todo.done}
      disabled={isPending}
      onChange={(event) => mutate({ id: todo.id, done: event.target.checked })}
    />
  );
}
```

```ts
// Good: キャッシュを書き換えるときは、失敗した 1 件だけを戻す
const setDone = (queryClient: QueryClient, id: string, done: boolean) =>
  queryClient.setQueryData<Todo[]>(todosKey, (todos) =>
    todos?.map((todo) => (todo.id === id ? { ...todo, done } : todo)),
  );

export function useSetTodoDone() {
  const queryClient = useQueryClient();
  const mutationKey = ['todos', 'set-done'];
  return useMutation({
    mutationKey,
    mutationFn: updateTodoDone,
    onMutate: async ({ id, done }) => {
      await queryClient.cancelQueries({ queryKey: todosKey });
      const todos = queryClient.getQueryData<Todo[]>(todosKey);
      setDone(queryClient, id, done);
      return { previous: todos?.find((todo) => todo.id === id)?.done };
    },
    onError: (_error, { id }, context) => {
      if (context?.previous !== undefined) setDone(queryClient, id, context.previous);
    },
    onSettled: async () => {
      if (queryClient.isMutating({ mutationKey }) === 1) {
        await queryClient.invalidateQueries({ queryKey: todosKey });
      }
    },
  });
}
```

```ts
// Bad: 一覧をまるごと戻す。先に成功した別の行の変更も消える
onError: (_error, _variables, context) => {
  queryClient.setQueryData(todosKey, context?.previousTodos);
},
```

Server Action と `useOptimistic` を使う場合は [`nextjs/server-actions.md`](../nextjs/server-actions.md) #3 を参照。

**出典**:
- [TanStack Query: Optimistic Updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates) (TanStack公式、`variables` を表示する方法と、キャッシュを書き換える方法) ※2026-12-31 確認
- [QueryClient](https://tanstack.com/query/latest/docs/reference/QueryClient) (TanStack公式、`isMutating` は進行中の更新の数を返す) ※2026-12-31 確認
- [楽観的更新はどこまで楽観的でいられるのか？](https://qiita.com/acc1io/items/985170740fe269129594) (Qiita、一覧を戻すと別の行の成功が消える再現) ※2026-12-21に実際にfetch成功

**バージョン**: TanStack Query 5+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 5. サーバーで先読みするデータは、`HydrationBoundary` でクライアントのキャッシュに渡す

Server Component で取得して `dehydrate` し、`HydrationBoundary` で渡す。クライアントで取り直しや更新をしないデータは、TanStack Query に入れず、Server Component でそのまま表示する。

**根拠**:
- サーバーの `QueryClient` は、リクエストごとに作る。モジュールの変数に置くと、別のユーザーのデータが混ざる
- ブラウザでは、1 つを使い回す。`useState` の中で作ると、最初の描画が中断したときに作り直されることがある
- `prefetchQuery` は非推奨で、v6 で削除される。`queryClient.query()` を使う。こちらは失敗を throw するので、失敗しても画面を出すなら、そのことを明示する
- 失敗したクエリは、既定ではクライアントに渡らない。クライアントで取り直すので、読み込み中の表示も用意する
- サーバーとクライアントで `queryKey` が違うと、先読みは使われない。検索条件は、両側で同じ関数を通して整える
- `staleTime` はデータと一緒には渡らない。クライアント側でも 0 より長くしないと、表示した直後に取り直す

**コード例**:
```ts
// Good: app/_lib/get-query-client.ts
import { environmentManager, QueryClient } from '@tanstack/react-query';

const makeQueryClient = () =>
  new QueryClient({ defaultOptions: { queries: { staleTime: 60_000 } } });

let browserQueryClient: QueryClient | undefined;

export function getQueryClient(): QueryClient {
  if (environmentManager.isServer()) return makeQueryClient(); // リクエストごとに新しく作る
  return (browserQueryClient ??= makeQueryClient());
}
```

```tsx
// Good: app/posts/page.tsx（Server Component）
import { dehydrate, HydrationBoundary, noop } from '@tanstack/react-query';
import { getQueryClient } from '@/app/_lib/get-query-client';
import { getPosts } from '@/app/_lib/dal/posts';
import { postKeys } from '@/features/posts/query-keys';
import { PostList } from '@/features/posts/components/post-list';

export default async function PostsPage() {
  const queryClient = getQueryClient();
  // 失敗しても画面は出し、クライアントで取り直す
  await queryClient.query({ queryKey: postKeys.lists(), queryFn: getPosts }).catch(noop);

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <PostList />
    </HydrationBoundary>
  );
}
```

```tsx
// features/posts/components/post-list.tsx
'use client';

import { useQuery } from '@tanstack/react-query';
import { postKeys } from '@/features/posts/query-keys';
import { fetchPosts } from '@/features/posts/api';

export function PostList() {
  const { data, isPending, isError } = useQuery({ queryKey: postKeys.lists(), queryFn: fetchPosts });
  if (isPending) return <p>読み込み中です</p>;
  if (isError) return <p role="alert">記事を読み込めませんでした</p>;
  return <ul>{data.map((post) => <li key={post.id}>{post.title}</li>)}</ul>;
}
```

```ts
// Bad: 全員のリクエストで同じキャッシュを使う
export const queryClient = new QueryClient();
```

`QueryClientProvider` は、`'use client'` のコンポーネントで `getQueryClient()` を渡して置く。

**出典**:
- [TanStack Query: Advanced Server Rendering](https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr) (TanStack公式、`QueryClient` の作り方と受け渡し) ※2026-12-31 確認
- [TanStack Query: Migrating to v5 - Imperative QueryClient methods](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5#imperative-queryclient-methods) (TanStack公式、`prefetchQuery` などの非推奨と `query()` への移行) ※2026-12-31 確認

**バージョン**: TanStack Query 5.102+（`queryClient.query`。それより前は `prefetchQuery`）、Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-31

---
