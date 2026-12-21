# API レスポンスキャッシュ戦略のベストプラクティス

> **層の役割**: このファイルは **Client 層**（TanStack Query / SWR / 楽観的更新 / Hydration Boundary 受け取り側）を扱う。
> **Server 層**（Next.js の 4 層キャッシュ、`"use cache"`、`revalidateTag`）は [`nextjs/caching.md`](../nextjs/caching.md) を参照。
> RSC で取得して Client にハイドレートする境界では、**取得側ロジックは Server 層、再フェッチ / 楽観更新は Client 層** という分担を基本にする。

## ルール

### 1. TanStack Query と SWR の使い分けを理解する

クライアントサイドのデータフェッチライブラリとして TanStack Query と SWR は
どちらも優れているが、プロジェクトの要件に応じて使い分ける。

**根拠**:
- TanStack Query は高度なキャッシュ制御、無限スクロール、楽観的更新、DevTools が充実しており、データ量の多いアプリに向いている
- SWR はシンプルな API と小さなバンドルサイズが特徴で、シンプルなユースケースに向いている
- どちらも Next.js App Router と Server Components に対応している
- RTK Query は既に Redux を使っているプロジェクトでの採用が合理的

**コード例**:
```tsx
// TanStack Query（推奨: 複雑なキャッシュ要件がある場合）
// app/providers.tsx
'use client';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { useState } from 'react';

export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() =>
    new QueryClient({
      defaultOptions: {
        queries: {
          staleTime: 60 * 1000,     // 1分間はfreshとみなす
          gcTime: 5 * 60 * 1000,   // 5分間キャッシュを保持（旧 cacheTime）
          retry: 1,
          refetchOnWindowFocus: false,
        },
      },
    }),
  );

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}

// SWR（推奨: シンプルなユースケース）
import useSWR from 'swr';

// SWR は fetcher が throw したときだけ error に入れる。fetch は 4xx / 5xx で reject しないので自分で throw する
const fetcher = async (url: string) => {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
};

function useUser(id: string) {
  const { data, error, isLoading } = useSWR<User>(
    `/api/users/${id}`,
    fetcher,
    {
      revalidateOnFocus: false,
      dedupingInterval: 60_000,  // 60秒以内の重複リクエストをデデュープ
    },
  );
  return { user: data, error, isLoading };
}
```

**出典**:
- [TanStack Query Docs](https://tanstack.com/query/latest/docs/framework/react/overview) (TanStack公式)
- [SWR Docs](https://swr.vercel.app/docs/getting-started) (Vercel公式)
- [SWR Docs: Error Handling](https://swr.vercel.app/docs/error-handling) (Vercel公式、fetcher 内で throw したエラーが `error` として返る) ※2026-10-25 確認
- [TanStack Query: Important Defaults](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults) (TanStack公式、inactive なクエリは既定 5 分で GC される) ※2026-10-25 確認

**バージョン**: TanStack Query 5+, SWR 2+
**確信度**: 高
**最終更新**: 2026-10-25

---

#### 追加根拠 (2026-05-15) — ルール1「TanStack Query と SWR の使い分けを理解する」

新たに以下の記事で `QueryClient` を `useState` で初期化することの必要性が実例で示された:
- [自前キャッシュをTanStack Queryに移行したらコードが半分になった](https://zenn.dev/hiroki0304/articles/tanstack-query-migration-custom-cache) (Zenn / 2026-05-15) ※2026-05-15に実際にfetch成功

**出典引用**:
> "サーバーサイドではこのインスタンスが全リクエストで共有されるため、ユーザーAのキャッシュがユーザーBのレスポンスに混入するデータ漏えいが起こります"
> ([自前キャッシュをTanStack Queryに移行したらコードが半分になった], セクション "QueryClient の初期化")

Next.js App Router（SSR）では `QueryClient` をモジュールスコープ（ファイルトップレベル）で定義すると全リクエスト間でインスタンスが共有され、ユーザー間でキャッシュが漏洩する。`useState(() => new QueryClient(...))` でリクエストごとに新しいインスタンスを生成することで漏洩を防ぐ（既存のコード例はこの正しいパターンを採用済み）。

また、`staleTime` はデータの揮発性に応じて設定する。ホテル詳細のような比較的安定したデータでは5分（300,000ms）が実用的とされており、`staleTime: 0`（デフォルト）のまま放置すると不要なリフェッチが多発する。この記事の移行事例では、手動キャッシュ管理コード176行がTanStack Query採用により82行に削減された（53%削減）。

**確信度**: 既存（高）→ 高（Next.js SSR でのデータ漏洩リスクを具体例で明示化）

---

### 2. staleTime と gcTime（cacheTime）を意図的に設計する

TanStack Query のデフォルト値はほとんどのユースケースに適していないため、
データの性質に合わせて `staleTime` と `gcTime` を明示的に設定する。

**根拠**:
- `staleTime: 0`（デフォルト）はウィンドウフォーカス時に毎回リフェッチする（多くの場合過剰）
- ユーザープロフィールや設定データは数分〜数時間 stale でも問題ないケースが多い
- `gcTime`（旧 `cacheTime`）はキャッシュのメモリ保持時間であり、画面を戻った時のスピード感に影響する
- 例外: キャッシュの値で別リクエストのキーを組む場合。キャッシュに値があれば先に返して裏で再検証する動き（SWR も同じ）は表示には有利だが、画面を離れている間にサーバー側で変わりうる値（別画面で保存した設定など）から子のクエリキーを組むと、戻った直後に古い値でリクエストが飛ぶ。SWR の既定や `staleTime: 0` では再検証が終わる前に 1 回飛び、TanStack Query で staleTime 内のデータは再マウントしても取り直さないため、古い値のキーが staleTime の間使われ続ける。SWR では再マウント直後の最初のレンダリングで `isValidating` が前回の `false` のまま返り待ち条件に使えないと報告されている（swr 2.3.8 / React 18.3・19.1 での検証）。対処は、保存時に `invalidateQueries` / `setQueryData`（SWR なら `mutate`）でキーの元になる値を更新するのを第一にする。戻ってくる側で待つ場合は、その親クエリに `refetchOnMount: 'always'` を付けたうえで `isFetchedAfterMount` が true になるまで子をレンダリングせず、`isError` のときはスピナーではなくエラー表示に分岐する（`refetchOnMount` が既定の `true` のままだと staleTime 内では取り直さず、`isFetchedAfterMount` が false のまま子が表示されない）

**コード例**:
```ts
// データ種別ごとの staleTime 設計例

// ユーザープロフィール（更新頻度低）: 5分
const { data: profile } = useQuery({
  queryKey: ['profile', userId],
  queryFn: () => fetchProfile(userId),
  staleTime: 5 * 60 * 1000,   // 5分間はリフェッチしない
  gcTime: 30 * 60 * 1000,     // 30分キャッシュ保持
});

// ダッシュボード統計（更新頻度中）: 1分
const { data: stats } = useQuery({
  queryKey: ['dashboard', 'stats'],
  queryFn: fetchDashboardStats,
  staleTime: 60 * 1000,        // 1分
  refetchInterval: 60 * 1000,  // バックグラウンドで1分毎にリフェッチ
});

// 在庫数（リアルタイム性が高い）: キャッシュしない
const { data: inventory } = useQuery({
  queryKey: ['inventory', productId],
  queryFn: () => fetchInventory(productId),
  staleTime: 0,                // 常にfetchするが、ローディング中はキャッシュを表示
  refetchOnWindowFocus: true,  // フォーカス時にリフェッチ
});

// 静的なマスターデータ（都道府県リスト等）: Infinity
const { data: prefectures } = useQuery({
  queryKey: ['prefectures'],
  queryFn: fetchPrefectures,
  staleTime: Infinity,  // 自動ではリフェッチしない（invalidateQueries を呼べば再取得される）
  gcTime: Infinity,     // メモリに永続
});
```

**出典**:
- [TanStack Query: Important Defaults](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults) (TanStack公式)
- [TanStack Query: Caching](https://tanstack.com/query/latest/docs/framework/react/guides/caching) (TanStack公式)
- [TanStack Query: Important Defaults](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults) (TanStack公式、`staleTime: Infinity` のクエリも `invalidateQueries()` で無効化できる) ※2026-10-25 確認
- [たまに出るサーバーエラーを追ったら、SWR が古いキャッシュを返していた話](https://zenn.dev/loglass/articles/7b94cb6e64c5d8) (ログラス テックブログ、キャッシュの古い値から依存リクエストのキーを組む不具合と `isValidating` が待ち条件にならない検証) ※2026-11-13に実際にfetch成功
  > "isValidating の false は「いま通信していない」という意味で、「再検証が終わった」という意味ではありませんでした。"
  > (セクション "試したこと 2: isValidating で待つ（防げなかった）")
- [TanStack Query: useQuery](https://tanstack.com/query/latest/docs/framework/react/reference/functions/useQuery) (TanStack 公式、`refetchOnMount: true` はデータが stale のときだけ再取得し `'always'` は常に再取得する・`isFetchedAfterMount` はマウント後に取得したら true) ※2026-11-22 確認（routine-followup マージ時の追加）

**バージョン**: TanStack Query 5+（注: v4 では `cacheTime`、v5 では `gcTime`）
**確信度**: 高
**最終更新**: 2026-11-13

---

### 3. クエリキーはファクトリ関数で構造化する

クエリキーを文字列リテラルで散在させず、
クエリキーファクトリ関数でプロジェクト全体の命名を統一する。

**根拠**:
- クエリキーはキャッシュの識別子であり、命名が重要
- ファクトリ関数で型安全にクエリキーを生成できる
- `queryClient.invalidateQueries` での無効化範囲を正確に制御できる
- キー構造の変更が1箇所に集約される
- ファクトリは機能（REST ならリソース）ごとに 1 つ作り、その機能のクエリの近くに置く。全キーを 1 つのグローバルなファイルにまとめる必要はない（REST での階層のそろえ方は `practices/api-client/rest.md` #6）

**コード例**:
```ts
// features/users/query-keys.ts（機能ごとに 1 つ）
export const userKeys = {
  all: ['users'] as const,
  lists: () => [...userKeys.all, 'list'] as const,
  list: (filters: UserFilters) => [...userKeys.lists(), { filters }] as const,
  details: () => [...userKeys.all, 'detail'] as const,
  detail: (id: string) => [...userKeys.details(), id] as const,
};

// 使用例
const { data: users } = useQuery({
  queryKey: userKeys.list({ role: 'admin' }),
  queryFn: () => fetchUsers({ role: 'admin' }),
});

const { data: user } = useQuery({
  queryKey: userKeys.detail(userId),
  queryFn: () => fetchUser(userId),
});

// Mutation 後の無効化（user.list 系を全て無効化）
const queryClient = useQueryClient();
await queryClient.invalidateQueries({ queryKey: userKeys.lists() });

// 特定ユーザーのキャッシュだけ無効化
await queryClient.invalidateQueries({ queryKey: userKeys.detail(userId) });

// Bad: 文字列リテラルをコード全体に散在させる
useQuery({ queryKey: ['user', id] });  // どこかで ['users', id] と書いてキャッシュが分離
```

**出典**:
- [TanStack Query: Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys) (TanStack公式)
- [Effective React Query Keys](https://tkdodo.eu/blog/effective-react-query-keys) (TkDodo's Blog、TanStack Query のメンテナー。「one Query Key factory per feature」とキーをクエリの近くに置く方針) ※2026-10-25 確認

**バージョン**: TanStack Query 5+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 4. 楽観的更新（Optimistic Updates）でUIの体感速度を向上させる

ユーザーの操作結果をサーバーレスポンス前に先行反映し、
エラー時にロールバックする楽観的更新パターンを採用する。

**根拠**:
- いいね・チェックアウト・タスク完了など即時フィードバックが重要な操作に有効
- ネットワーク遅延をユーザーが体感しにくくなる
- エラー時のロールバックで一貫性を保つ
- TanStack Query の `onMutate` / `onError` / `onSettled` で実装できる
  - `onMutate`: 先に `cancelQueries` で進行中の再フェッチを止め（古いレスポンスが楽観的更新を上書きしないように）、現在のキャッシュをスナップショットしてから先行更新し、スナップショットを返す
  - `onError`: `onMutate` が返したスナップショットでロールバックする
  - `onSettled`: 成功・失敗に関わらず実行されるので、ここで `invalidateQueries` してサーバーの値に合わせる
- `mutationFn` は失敗時に必ず reject させる。openapi-fetch は 4xx / 5xx でも reject しないので、`error` を throw に変換する（`practices/api-client/rest.md` #3）。変換しないと `onError` のロールバックが走らない
- 楽観的な結果を表示する場所が 1 か所だけなら、キャッシュを書き換えずに `useMutation` が返す `variables` を描画する方法のほうが単純で、ロールバックも要らない。画面の複数箇所に反映する場合はキャッシュを書き換える
- 同じ一覧の別々の行を続けて更新できる画面では、一覧のスナップショットをまるごと戻すと後から送った行の変更まで消え、各 mutation の `onSettled` で取り直すと送信中の行が一瞬元に戻ると報告されている。対策として、失敗した 1 件だけを変更前の値に戻し、`mutationKey` を付けて `queryClient.isMutating({ mutationKey }) === 1`（自分が最後の 1 件）のときだけ `invalidateQueries` する書き方が示されている。`isMutating` は条件に合う pending の mutation の数を返す（TanStack 公式 reference）
- ライブラリを使わず React の state だけで書く場合は、一覧全体のスナップショットを戻さず、サーバーで確定した値（`confirmed`）と送信中の変更（`pending`: id → 値）を分けて持ち、表示は 2 つから導出する。失敗時はその id の `pending` を消すだけなので、先に成功した別の行を巻き戻さない。同じ行を続けて更新できる画面では、別途リクエストの競合対策が要る

**コード例**:
```tsx
// features/todos/components/TodoItem.tsx
'use client';
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { apiClient } from '@/lib/api-client';
import { ApiError } from '@/lib/api-error';
import { showErrorToast } from '@/lib/toast';
import type { Todo } from '@/features/todos/types';

// TanStack Query での楽観的更新
export function TodoItem({ todo }: { todo: Todo }) {
  const queryClient = useQueryClient();

  const { mutate: toggleTodo } = useMutation({
    mutationFn: async (id: string) => {
      const { data, error, response } = await apiClient.PATCH('/todos/{id}', {
        params: { path: { id } },
        body: { completed: !todo.completed },
      });
      // openapi-fetch は 4xx / 5xx でも reject しないので、throw しないと onError が走らない
      if (error) throw new ApiError(response.status, 'TODO_UPDATE_FAILED', `HTTP ${response.status}`);
      return data;
    },

    onMutate: async (id) => {
      // 進行中のクエリをキャンセル（競合を防ぐ）
      await queryClient.cancelQueries({ queryKey: ['todos'] });

      // 現在のキャッシュをスナップショット
      const previousTodos = queryClient.getQueryData<Todo[]>(['todos']);

      // 楽観的にキャッシュを更新
      queryClient.setQueryData<Todo[]>(['todos'], old =>
        old?.map(t => t.id === id ? { ...t, completed: !t.completed } : t) ?? [],
      );

      // ロールバック用にスナップショットを返す
      return { previousTodos };
    },

    onError: (_err, _id, onMutateResult) => {
      // エラー時にスナップショットに戻す
      queryClient.setQueryData(['todos'], onMutateResult?.previousTodos);
      showErrorToast('更新に失敗しました');
    },

    onSettled: () => {
      // 成功・失敗に関わらず最新データを取得
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });

  return (
    <li onClick={() => toggleTodo(todo.id)}>
      {todo.completed ? '✅' : '⬜'} {todo.title}
    </li>
  );
}
```

**出典**:
- [TanStack Query: Optimistic Updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates) (TanStack公式、キャッシュを書き換える方法と `variables` で UI を更新する方法の使い分け・各コールバックの引数) ※2026-10-25 確認
- [openapi-fetch Docs](https://openapi-ts.dev/openapi-fetch/) (openapi-ts.dev、`error` は 4xx / 5xx のときに返り値として入る) ※2026-10-25 確認
- [React Query の楽観的更新：失敗したら戻し、最後にサーバーとそろえる](https://zenn.dev/takahkok0812/articles/7903e7ac97a414) (Zenn、連続更新時に失敗した 1 件だけ戻し、最後の mutation でだけ取り直す書き方) ※2026-11-23 fetch
  > 「ほかの変更がまだ送信中なら取り直さない。最後の1件が終わったときにまとめて取り直す」（セクション "useMutation の3つのタイミング"）
- [QueryClient reference](https://tanstack.com/query/latest/docs/reference/QueryClient) (TanStack 公式、`isMutating(filters)` は条件に合う pending の mutation 数を返す) ※2026-11-23 fetch
- [楽観的更新はどこまで楽観的でいられるのか？](https://qiita.com/acc1io/items/985170740fe269129594) (Qiita acc1io、別の行の成功が失敗時のロールバックで消える再現と、`confirmed` / `pending` に分ける `useReducer` の実装) ※2026-12-21に実際にfetch成功
  > "つまり、失敗したAだけを戻したかったはずなのに、一覧全体を過去の状態に戻してしまっています。"
  > (セクション "ロールバックの落とし穴")

**バージョン**: TanStack Query 5+
**確信度**: 高
**最終更新**: 2026-12-21

---

### 5. Next.js App Router では HydrationBoundary でサーバーサイドプリフェッチを実装する

Server Component でデータをプリフェッチし、`HydrationBoundary` と `dehydrate()` でクライアントに
キャッシュを引き渡す。初期ローディング状態を排除し、サーバーサイドのデータをクライアントに継承できる。

**根拠**:
- Server Component でプリフェッチすることで、クライアントに届いた段階でデータがキャッシュ済みになり初期ローディングを排除できる
- `React.cache()` で `QueryClient` の再生成を防ぎ、同一リクエスト内で1インスタンスを保証する
- `useSuspenseQuery` と組み合わせるとローディング/エラー管理を `<Suspense>` / `<ErrorBoundary>` に委譲できる（v5 では `useQuery` の `suspense: true` は廃止済み）
- `QueryClient` はリクエストごとに生成し、ユーザー・リクエスト間で共有しない。共有すると個人情報が別ユーザーへ漏れうる。サーバー側で API 待ちを減らしたい場合は `QueryClient` を共有せず、リクエスト関数側に SWR 方式のキャッシュを足す（LINEスキマニの事例では SSR 導入後に TTFB の大半が API 待ちとなり、キャッシュヒット時の待ちは約403ms→約1ms。開発環境・単一リクエストの計測）
- 検索条件が URL に載る一覧では、プリフェッチ側とクライアント側で `queryKey` が一致しないとキャッシュが効かない。表示に影響しないパラメータの除外・重複除去・整列・既定値の省略で正規化してから `queryKey` に使う

**コード例**:
```tsx
// app/posts/page.tsx（Server Component）
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query';
import { cache } from 'react';
import { PostList } from '@/features/posts';

// React.cache() で同一リクエスト内で QueryClient を再利用（新規生成を防ぐ）
const getQueryClient = cache(
  () => new QueryClient({ defaultOptions: { queries: { staleTime: 60 * 1000 } } })
);

export default async function PostsPage() {
  const queryClient = getQueryClient();

  // サーバーサイドでプリフェッチ
  await queryClient.prefetchQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
  });

  // dehydrate() でシリアライズ → HydrationBoundary でクライアントに注入
  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <PostList />
    </HydrationBoundary>
  );
}

// features/posts/components/PostList.tsx（Client Component）
'use client';
import { useSuspenseQuery } from '@tanstack/react-query';  // v5: suspense: true は廃止

function PostList() {
  // HydrationBoundary のキャッシュが存在するので初期ローディングが発生しない
  const { data: posts } = useSuspenseQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
  });

  return <ul>{posts.map(post => <li key={post.id}>{post.title}</li>)}</ul>;
}
// → ローディング管理は親の <Suspense fallback={<Skeleton />}> に委譲
```

**出典**:
- [TanStack Query実践パターン ： キャッシュ・楽観的更新・無限スクロール](https://zenn.dev/correlate_dev/articles/react-query-patterns) (Zenn correlate_dev / 2026) ※2026-05-06に実際にfetch成功
- [LINEスキマニのトップページにおけるパフォーマンス改善（インターンレポート）](https://techblog.lycorp.co.jp/ja/20261013a) (LINEヤフー Tech Blog、SSR プリフェッチ時の `QueryClient` リクエスト単位生成・`queryKey` 用パラメータ正規化・サーバー側 SWR キャッシュ) ※2026-10-13 fetch

**バージョン**: TanStack Query 5+, Next.js 13+
**確信度**: 高
**最終更新**: 2026-10-13

---

## 関連プラクティス

- [`api-client/error-handling.md`](./error-handling.md) - キャッシュ更新失敗時のエラー処理
- [`nextjs/caching.md`](../nextjs/caching.md) - Next.js のサーバーサイドキャッシュ

---

#### 追加根拠 (2026-05-06) — ルール1「TanStack Query と SWR の使い分けを理解する」

新たに以下の記事でTanStack Query v5の重要な変更点が示された:
- [TanStack Query実践パターン ： キャッシュ・楽観的更新・無限スクロール](https://zenn.dev/correlate_dev/articles/react-query-patterns) (Zenn correlate_dev / 2026) ※2026-05-06に実際にfetch成功

TanStack Query v5 の破壊的変更: `useQuery` の `suspense: true` オプションが廃止され、`useSuspenseQuery` フックが正式な Suspense 統合手段になった。`useSuspenseQuery` を使うとローディング/エラー状態の管理が `<Suspense>` と `<ErrorBoundary>` に委譲され、コンポーネント内でのステータスチェックが不要になる。また `useInfiniteQuery` v5 では `initialPageParam` が必須になった（v4 からの破壊的変更）。gcTime は、どのコンポーネントからも使われなくなった（inactive な）クエリをキャッシュに残す時間で、既定は 5 分。使用中のクエリは stale になっても gcTime では消えないので、staleTime との比率で決めるものではない。

**確信度**: 既存（高）→ 高（v5破壊的変更を実例で確認）

---

#### 追加根拠 (2026-05-06) — ルール3「クエリキーはファクトリ関数で構造化する」

新たに以下のドキュメントでクエリキーの挙動の細則が公式確認された:
- [TanStack Query: Query Keys](https://raw.githubusercontent.com/TanStack/query/main/docs/framework/react/guides/query-keys.md) (TanStack / mainブランチ) ※2026-05-06に実際にfetch成功

公式ドキュメントが2点を明示: (1) **オブジェクト内のプロパティ順序は関係ない** — `{ status, page }` と `{ page, status }` は同一キーとして扱われる（決定論的ハッシュ）。(2) **配列内の要素順序は関係ある** — `['todos', status, page]` と `['todos', page, status]` は別のキーになる。クエリキーファクトリパターンはこれらの挙動を意識したうえで一貫した構造を定義することで、予期しないキャッシュ分離を防ぐ。

**確信度**: 既存（高）→ 高（公式ドキュメントで細則確認済み）
