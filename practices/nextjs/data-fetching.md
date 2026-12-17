# データフェッチのベストプラクティス

## ルール

### 1. Server Components でデータを取得し、依存のない取得は並列化する（ウォーターフォール回避）

データはサーバー側の Server Components で取得し、必要なコンポーネントの近くで取得する（コロケーション。ページで全部取って props で配るより、各コンポーネントで取得して `<Suspense>` で分ける形を主にする。#3）。
1 つのコンポーネントが互いに依存しない複数のデータを必要とする場合は、逐次 `await` せず `Promise.all` で並列に取得する。

**根拠**:
- サーバー側のデータ取得は、クライアントからの往復によるウォーターフォールを削減する
- 依存のない取得を逐次 `await` すると、前の取得の完了を待ってから次が始まるので、合計時間が足し算になる。`Promise.all` なら最も遅い取得の時間で済む
- 同一 URL・同一オプションの `fetch` は Request Memoization で同一レンダー内の重複が 1 回にまとまるので、コロケーションしても実 fetch は増えない。v15 以降、`fetch` はデフォルトではキャッシュされない（Data Cache への保存は明示が必要。`caching.md`）

**コード例**:
```tsx
// Good: 1 つのコンポーネントが必要とする、互いに依存しないデータを並列に取得する
async function ProfileHeader({ userId }: { userId: string }) {
  const [user, stats] = await Promise.all([getUser(userId), getUserStats(userId)]);
  return <Header user={user} stats={stats} />;
}

// Bad: 依存関係がないのに逐次 await してウォーターフォールにする
async function ProfileHeaderSlow({ userId }: { userId: string }) {
  const user = await getUser(userId);
  const stats = await getUserStats(userId); // user の取得完了を待ってから始まる
  return <Header user={user} stats={stats} />;
}
```

**出典**:
- [Next.js Docs: Data Fetching Patterns](https://nextjs.org/docs/app/building-your-application/data-fetching/patterns) (Next.js公式)
- [Next.js Docs: Caching and Revalidating (Previous Model)](https://nextjs.org/docs/app/guides/caching-without-cache-components) (Next.js 公式、`fetch` はデフォルトではキャッシュされない。`fetch` は自動でメモ化される) ※2026-10-25 確認

**バージョン**: Next.js 13+（`fetch` がデフォルトでキャッシュされないのは 15+）
**確信度**: 高
**最終更新**: 2026-10-25

#### 追加根拠 (2026-05-16) — 手動取り込み

新たに sstf-5461-admin-app チームドキュメント（原典: akfm_sato 氏 Zenn book）から以下の知見を追加:

**Request Memoization が効く条件は「同一 URL・同一オプションの `fetch`」のみ**:
コロケーション（必要なデータを必要なコンポーネントで取る）は Request Memoization により実 fetch が 1 回に集約される前提で成立する。ただし Memoization は同一 URL・同一オプションの `fetch` 呼び出しでしか効かない。引数やオプションを微妙に変えた呼び出しを各コンポーネントで散在させると Memoization が無効化されるため、**データアクセスは DAL（Data Access Layer）の関数として共通化**しておくことが前提条件となる。

**preload パターンによる並行化の補助**:
依存のないデータフェッチを並行化する際、データフェッチ単位でのコンポーネント分割（兄弟並行レンダリング）と `Promise.all` に加えて、親で `void getX()` を先に呼んでおく **preload パターン**が有効。Memoization により実 fetch は 1 回に集約される。使われなくなった preload は無駄な fetch が残るため必ず削除する。

**コード例**:
```ts
// app/_lib/dal/user.ts
import "server-only";

// 同一 URL・同一オプションで呼ぶことで Memoization が効く
export async function getCurrentUser() {
  const res = await fetch(`${API}/me`, { headers: authHeaders() });
  return toUserDTO(await res.json());
}

// preload: 親で fire-and-forget → 子で await
export const preloadCurrentUser = () => {
  void getCurrentUser();
};
```

**出典**:
- [Next.jsの考え方 / 1.2 コロケーション・1.3 並行データフェッチ](https://zenn.dev/akfm/books/nextjs-basic-principle)

**取り込み元**: 別プロジェクト sstf-5461-admin-app チームドキュメント (2026-05-16 手動取り込み、akfm_sato 氏の Zenn book を原典として参照)

**確信度**: 既存（高）→ 高

---

### 2. `fetch` のキャッシュオプションを明示的に指定する

Next.js の `fetch` のデフォルト挙動はバージョンで変わったため、意図を明示的に指定する。

**コード例**:
```tsx
// 静的データ（ビルド時にフェッチ、長期キャッシュ）
const staticData = await fetch('https://api.example.com/products', {
  cache: 'force-cache',
});

// 動的データ（キャッシュなし）
const dynamicData = await fetch('https://api.example.com/live-data', {
  cache: 'no-store',
});

// 一定時間で再検証（ISR）
const revalidatedData = await fetch('https://api.example.com/posts', {
  next: { revalidate: 3600, tags: ['posts'] },
});
```

**出典**:
- [Next.js Docs: Fetching Data on the Server](https://nextjs.org/docs/app/building-your-application/data-fetching/fetching) (Next.js公式)

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 3. コンポーネント境界でデータフェッチを分散させる（並列フェッチ + Streaming）

各コンポーネントが独立してデータを取得し、Suspense と組み合わせてストリーミングレスポンスを活用する。

**根拠**:
- 最も遅いデータがページ全体の表示を妨げなくなる
- ユーザーは部分的なコンテンツを先に見られる。サーバーは HTML を段階的にストリーミングし、ブラウザは受け取り次第レンダリングできる
- `loading.tsx` はルート全体に Suspense を張るショートカット。コンポーネント単位で `<Suspense>` を張れば、どこまでを先に出すかを細かく制御できる
- ページで全データを `Promise.all` してから描画すると、すべての取得が終わるまで何も表示されない（依存のない取得を 1 コンポーネント内で並列化するのは #1）
- **LCP 要素（ヒーロー画像・主要見出し等）は Suspense 境界の外側（初期シェル）に置く**。スローデータを待つ Suspense 内に LCP 要素があると、シェルが届いてもレンダリングが遅延し LCP が最大 400ms 悪化するケースが観測されている

**コード例**:
```tsx
// app/dashboard/page.tsx — LCP要素を初期シェルに、スローデータをSuspense境界内に分離
import { Suspense } from 'react';

export default function DashboardPage() {
  return (
    <div>
      {/* 初期シェル: LCP対象要素（ヒーロー画像等）はここに置く */}
      <HeroImage />  {/* ← LCP要素: Suspenseの外側 */}
      <PageHeader />
      {/* スローデータ: Suspenseで遅延 */}
      <Suspense fallback={<StatsSkeleton />}>
        <StatsPanel />
      </Suspense>
      <Suspense fallback={<FeedSkeleton />}>
        <ActivityFeed />
      </Suspense>
    </div>
  );
}

// components/StatsPanel.tsx (Server Component) — 自分が必要なデータを自分で取得する
export async function StatsPanel() {
  const stats = await getStats(); // DAL 経由
  return <div>{/* stats を表示 */}</div>;
}

// Bad: ページ全体を一つの async Server Component にまとめて全データを待つ
export default async function DashboardPage() {
  const [stats, feed] = await Promise.all([getStats(), getActivityFeed()]);
  // 両方の取得が完了するまでユーザーは何も見えない
  return <div>...</div>;
}
```

**出典**:
- [Next.js Docs: Streaming with Suspense](https://nextjs.org/docs/app/building-your-application/routing/loading-ui-and-streaming) (Next.js公式)
- [Next.js Docs: Data Fetching Patterns](https://nextjs.org/docs/app/building-your-application/data-fetching/patterns) (Next.js公式 / 2024)
- [Streaming SSR Is Not a Free LCP Win](https://dev.to/nosyos/streaming-ssr-is-not-a-free-lcp-win-5b8l) (dev.to、LCP配置の実測データ) ※2026-05-26に実際にfetch成功

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 4. N+1 を避けるため DataLoader でバッチ化し、`React.cache()` でリクエスト単位に閉じる

配列要素ごとに fetch する設計（一覧 → 各要素の詳細取得など）は N+1 を引き起こすため、**DataLoader** でバッチ化する。インスタンスは **`React.cache()` でリクエスト単位**に閉じて、ユーザー間でローダー内のキャッシュが漏れないようにする。DataLoader の配置は DAL の中。

**根拠**:
- 配列の各要素ごとに個別 fetch を投げると N+1 になり、サーバー間通信であってもレイテンシが累積する
- DataLoader は同一 tick 内のキーを集約し、バッチエンドポイント（`?id=1&id=2&id=3` 等）に 1 回でリクエストする
- DataLoader 自体のキャッシュをモジュールスコープ singleton にすると、別ユーザーのリクエストにキャッシュ済みデータが漏れる。`React.cache()` でラップすることで「同一リクエスト内では同一インスタンス、リクエストを跨ぐと別インスタンス」になり、安全に共有できる
- Lazy Loading（DataLoader でのバッチ集約）が辛いケース（関連が深いツリー構造など）では Eager Loading（最初の 1 回で関連を全取得）も検討する

**コード例**:
```ts
// Good: app/_lib/dal/user.ts
import "server-only";
import DataLoader from "dataloader";
import * as React from "react";

// React.cache() でリクエスト単位に閉じる（ユーザー間で漏れない）
const getUserLoader = React.cache(
  () => new DataLoader((keys: readonly number[]) => batchGetUser(keys)),
);

export async function getUser(id: number) {
  return getUserLoader().load(id);
}

// Bad: モジュールスコープ singleton はリクエスト間で共有されてしまう
const userLoader = new DataLoader((keys: readonly number[]) => batchGetUser(keys));
export async function getUserUnsafe(id: number) {
  return userLoader.load(id); // 別ユーザーにキャッシュ済み結果が漏れるリスク
}
```

**アンチパターン**:
- `posts.map(p => fetch(`/api/users/${p.authorId}`))` のように配列内で個別 fetch を投げる
- DataLoader をモジュールトップレベルで `new` して singleton として共有する（リクエスト間でキャッシュが漏れる）
- DataLoader をコンポーネント内に直接置く（DAL を経由しないと認可・DTO 変換が抜ける）

**出典**:
- [Next.jsの考え方 / 1.4 N+1 と DataLoader](https://zenn.dev/akfm/books/nextjs-basic-principle)

**取り込み元**: 別プロジェクト sstf-5461-admin-app チームドキュメント (2026-05-16 手動取り込み、akfm_sato 氏の Zenn book を原典として参照)

**バージョン**: Next.js 16+
**確信度**: 中（Zenn book 1 冊が根拠。DataLoader と `React.cache()` の組み合わせは Next.js 公式ドキュメントの記載ではない）
**最終更新**: 2026-10-25

---

### 5. 接続断時は `useOffline` フックで自動リトライ中の UI を出す（実験的機能）

Next.js 16.3 の実験的機能 `experimental.useOffline` を有効にすると、RSC フェッチ・prefetch・Server Actions がオフライン/接続断で失敗した際に自動的にリトライされる。アプリ側は `next/offline` の `useOffline` フックの戻り値を見て「再接続中」等のフィードバック UI を出す責務だけを持てばよい。本番運用は非推奨の実験的機能である点に注意する。

**根拠**:
- 接続断のハンドリングを各 fetch 呼び出し側で個別に実装せず、フレームワーク側の自動リトライに委譲できる
- `useOffline` はリトライの実施有無ではなく「現在オフライン状態かどうか」の可視化に専念させる設計になっている。UI 側の責務を再接続中インジケータの表示だけに絞れる
- `useOffline()` は引数を取らず `boolean` を返す。`true` はリクエストの失敗かブラウザの `offline` イベントでオフラインと判定された状態。サーバーでのレンダリング中とハイドレーション前は `false`。`experimental.useOffline` を有効にしていないと常に `false` を返す

**コード例**:
```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  experimental: {
    useOffline: true,
  },
};

export default nextConfig;
```
```tsx
// Good: useOffline で再接続中のフィードバックのみを担当する
'use client';
import { useOffline } from 'next/offline';

export function ReconnectingBanner() {
  const isOffline = useOffline();
  if (!isOffline) return null;
  return <div role="status">再接続しています…</div>;
}
```

**出典引用**:
> "Offline support is currently experimental and subject to change, and is not recommended for production."
> ([Building App-like Experiences with Next.js 16.3](https://nextjs.org/blog/building-app-like-experiences-with-nextjs-16-3), セクション "Handling connection drops") ※2026-08-18に実際にfetch成功

**出典**:
- [Building App-like Experiences with Next.js 16.3](https://nextjs.org/blog/building-app-like-experiences-with-nextjs-16-3) (Next.js 公式ブログ、`useOffline` フックと `experimental.useOffline` 設定の解説) ※2026-08-18 fetch
- [Next.js Docs: useOffline](https://nextjs.org/docs/app/api-reference/functions/use-offline) (Next.js 公式、`import { useOffline } from 'next/offline'`、引数なしで `boolean` を返す、フラグなしでは常に `false`) ※2026-10-25 確認
  > "Without the flag, this hook always returns `false`."
- [Next.js Docs: experimental.useOffline](https://nextjs.org/docs/app/api-reference/config/next-config-js/useOffline) (Next.js 公式、接続断の検出とリトライの仕組み。フックは `next/offline` から使える) ※2026-10-25 確認
  > "Make the `useOffline` hook available from `next/offline`."

**バージョン**: Next.js 16.3+（`experimental.useOffline`、本番非推奨）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 6. Server Component / Route Handler で `fs` から読むファイルは `outputFileTracingIncludes` で明示し、ビルド後に `.nft.json` で含まれていることを確認する

Next.js は `next build` 時に `import` / `require` / `fs` の使い方を静的解析し、各ルートの Serverless Function に含めるファイルを決める（Output File Tracing）。パスを変数で受け取る共通関数経由で `fs.readFile` すると解析で追えず、ファイルが Function に入らないことがある。ビルド時の静的生成ではビルド環境にファイルがあるので正しく描画され、記事の事例ではデプロイ後の ISR 再生成で初めて空になった。実行時に読むデータファイルは `next.config.ts` の `outputFileTracingIncludes` に glob で列挙し、`.next/server/app/**/*.nft.json` の `files` に載っていることを確認する。

**根拠**:
- 公式 docs（`output`）は、Next.js が必要なファイルを含め損ねる・不要なファイルを含めるケースがあり、そのときは `outputFileTracingIncludes` / `outputFileTracingExcludes` を使うと明記している。キーはルートパス（picomatch でマッチ）、値はプロジェクトルートからの glob
- 両オプションはサーバーのトレースにだけ効き、Edge Runtime のルートと完全に静的なページには影響しない（公式 docs）。モノレポでの「プロジェクトルート」は `next.config` のあるフォルダ
- Zenn の記事は、`readJson(relativePath)` 形式の共通化で `data/resume.json` が Function から抜け、ISR（`revalidate = 3600`）の再生成後に経歴が 0 件になった事例を報告している。ローカルの `next start` ではプロジェクトにファイルがあるため再現せず、読み込み失敗時に空データを返す作りだったためエラー画面にもならなかった
- 記事の対策は、呼び出し側で `path.join(process.cwd(), 'data', 'resume.json')` をリテラルで組み立てて解析に乗せることと、`outputFileTracingIncludes` での明示の併用。公式 docs はパターンをできるだけ狭くする（リポジトリルートで `**/*` を避ける）よう勧めている

**コード例**:
```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  // Good: 実行時（ISR 再生成など）に fs で読むファイルを明示する
  outputFileTracingIncludes: {
    '/*': ['./data/*.json'],
  },
}

export default nextConfig
```

```ts
// lib/resume.ts
import fs from 'node:fs/promises'
import path from 'node:path'

// Bad: パスを変数で受け取って中で組み立てる — トレースがファイルを特定できない
async function readJsonBad<T>(relativePath: string): Promise<T> {
  return JSON.parse(await fs.readFile(path.join(process.cwd(), relativePath), 'utf8'))
}

// Good: 読むファイルは呼び出し側でリテラルとして組み立てて渡す
async function readJson<T>(absolutePath: string): Promise<T> {
  return JSON.parse(await fs.readFile(absolutePath, 'utf8'))
}
export const getResume = () => readJson(path.join(process.cwd(), 'data', 'resume.json'))
```

```bash
# ビルド後にトレース結果を確認する（App Router のトップページの例）
next build
cat .next/server/app/page.js.nft.json   # files に data/*.json が含まれていること
```

**アンチパターン**:
- 読み込み失敗時に黙って空データを返し、ログにしか手がかりを残さない（Function にファイルが無い状態に気付けない）
- ローカルの `next build && next start` で表示できたことを、デプロイ先でも読める根拠にする
- 漏れを恐れて `outputFileTracingIncludes` にリポジトリルートの `**/*` を書き、トレースを肥大化させる

**出典引用**:
> "There are some cases in which Next.js might fail to include required files, or might incorrectly include unused files."
> ([next.config.js: output](https://nextjs.org/docs/app/api-reference/config/next-config-js/output), セクション "Caveats") ※2026-11-10に実際にfetch成功

> "fs.readFile の引数が変数だと、どのファイルを読むのかを解析で判断できないため、JSON ファイルが Function に含まれません。"
> ([Next.js で fs を使ったら、Vercel 上だけデータが空になった ― Output File Tracing の落とし穴](https://zenn.dev/megrou/articles/5076edcd6e1251), セクション "原因：変数で渡したパスはトレースされない") ※2026-11-10に実際にfetch成功

**出典**:
- [next.config.js: output](https://nextjs.org/docs/app/api-reference/config/next-config-js/output) (Next.js 公式 docs、静的解析の対象・`outputFileTracingIncludes` / `Excludes` の書式・Edge / 静的ページは対象外) ※2026-11-10に実際にfetch成功
- [Next.js で fs を使ったら、Vercel 上だけデータが空になった ― Output File Tracing の落とし穴](https://zenn.dev/megrou/articles/5076edcd6e1251) (Zenn megrou、ISR 再生成後にだけ空になる事例と `.nft.json` での確認手順) ※2026-11-10に実際にfetch成功

**バージョン**: Next.js 16 系の公式 docs（2026-09-18 更新版）で確認したトップレベルの `outputFileTracingIncludes`
**確信度**: 高（`outputFileTracingIncludes` の要否と書式は公式。「変数パスはトレースされない」という発生条件は 1 記事の報告）
**最終更新**: 2026-11-10

---

### 7. Server Component の描画中に「書く → 同じ GET で読み直す」場合は、読み直しの `fetch` に `AbortController` の `signal` を渡して Request Memoization から外す — `cache: 'no-store'` では外れない

Server Component の描画 1 回の中で、同じ URL・同じオプションの GET の `fetch` は自動でメモ化され、2 回目以降は 1 回目の結果が返る。描画中に POST / PATCH で書き込んでから同じ GET で読み直すと、書く前の結果が返る。公式 docs が示すオプトアウトは `fetch` に `AbortController` の `signal` を渡すことで、`cache: 'no-store'` は Data Cache に保存しない指定であってメモ化を止める指定ではない。SDK（supabase-js など）が内部で GET の `fetch` を使う場合は、サーバー用クライアントに `signal` を付ける `fetch` を差し込む。

**根拠**:
- 公式 docs によると、メモ化は永続キャッシュとは別物で、1 回の描画のあいだだけ同じ GET を 1 回にまとめる。オプトアウトの方法として `AbortController` の `signal` を渡す形が示されている。Route Handler は React のコンポーネントツリーの外なのでメモ化されない
- Qiita の検証記事（Next.js 16.4.3）では、描画中に「GET → POST → GET」を流すと、指定なしと `cache: 'no-store'` の 2 回目の GET が 1 回目と同じ値を返し、`signal` を渡した場合だけ書き込み後の値を読めた。`next/dist/server/lib/dedupe-fetch.js` を読むと、まとめる判定に使うキーに `cache` は含まれていないと報告されている
- 画面では「保存したのに表示が変わらない」と見え、Data Cache（`caching.md` #1）や Router Cache を疑って遠回りしやすい
- メモ化自体はコロケーション（#1・#3）を成り立たせる前提なので、全体で切らない。書き込み直後の読み直しという限られた経路だけで外す

**コード例**:
```tsx
// Good: 書き込み直後の読み直しだけ signal を渡してメモ化から外す（検証記事の再現コードを簡略化したもの）
export default async function Page() {
  const before = await (await fetch(COUNTER_URL)).json();
  await fetch(COUNTER_URL, { method: 'POST' });
  const after = await (
    await fetch(COUNTER_URL, { signal: new AbortController().signal })
  ).json();
  return <p>{before.n} → {after.n}</p>;
}
```

```ts
// Good: SDK が内部で GET の fetch を使う場合は、サーバー専用クライアントに signal 付きの fetch を渡す
import 'server-only';
import { createClient } from '@supabase/supabase-js';

const noMemoFetch: typeof fetch = (input, init) =>
  fetch(input, { ...init, signal: init?.signal ?? new AbortController().signal });

export const adminClient = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!,
  { auth: { persistSession: false }, global: { fetch: noMemoFetch } },
);
```

```tsx
// Bad: cache: 'no-store' を付ければ読み直せると考える（同じ描画の中では 1 回目の結果が返る）
const before = await (await fetch(COUNTER_URL, { cache: 'no-store' })).json();
await fetch(COUNTER_URL, { method: 'POST' });
const after = await (await fetch(COUNTER_URL, { cache: 'no-store' })).json(); // before と同じ
```

**アンチパターン**:
- 書き込み直後に古い値が表示される原因を Data Cache だと決めつけ、`revalidatePath` / `revalidateTag` を足して直そうとする
- メモ化を避けるために、全ての `fetch` に `signal` を付けてコロケーションの重複排除まで止める

**出典引用**:
> "To opt out, pass an AbortController signal to fetch:"
> ([Functions: fetch | Next.js](https://nextjs.org/docs/app/api-reference/functions/fetch), セクション "Memoization") ※2026-12-17に実際にfetch成功

> "Memoization does not apply in Route Handlers, since they are not part of the React component tree."
> ([Functions: fetch | Next.js](https://nextjs.org/docs/app/api-reference/functions/fetch), セクション "Memoization") ※2026-12-17に実際にfetch成功

> "そのため cache: 'no-store' は「Next.js のデータキャッシュに残さない」指定にはなっても、「同じ描画の中でまとめない」指定にはなりません。"
> ([Next.js の Server Component で「書いた直後に読むと古い」：cache: 'no-store' でも GET はまとめられる](https://qiita.com/SBGGCSAIX/items/751d71874f10fd430277), セクション "原因：描画1回の中で、同じ GET は1回にまとめられる") ※2026-12-17に実際にfetch成功

**バージョン**: Next.js App Router（検証記事は Next.js 16.4.3 / React 19.3.1 / @supabase/supabase-js 2.118.0）
**確信度**: 高（`signal` によるオプトアウトと Route Handler の扱いは公式 docs。`cache` がメモ化のキーに入らない点は 1 記事のソース読解と実測の報告）
**最終更新**: 2026-12-17

---
