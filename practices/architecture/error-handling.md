# エラーハンドリングのベストプラクティス

> **層責任**: エラー処理は 3 レイヤーで分担する。このファイルは **UI 層**（Error Boundary、`error.tsx`、Result 型、回復 UI）を扱う。
> - **HTTP / API 層**（4xx・5xx 分類、リトライ判定、認証エラー処理）→ [`api-client/error-handling.md`](../api-client/error-handling.md)
> - **観測 / 集計層**（Sentry でのキャプチャ、フィルタ、ノイズ削減、PII スクラブ）→ [`observability/error-tracking.md`](../observability/error-tracking.md)
>
> 流れは `HTTP エラー検知 → 分類 → 回復 UI / Error Boundary → ログ・Sentry 通知` の方向。

## ルール

### 1. Next.js の `error.tsx` と `not-found.tsx` でエラー境界を設定する

ルートセグメントに `error.tsx` と `not-found.tsx` を配置し、
エラー発生時のUIをルート単位で制御する。

**根拠**:
- `error.tsx` は ErrorBoundary を自動的にラップし、サーバーコンポーネントのエラーをキャッチする
- ルート単位でエラーを封じ込めることで、一部のエラーがページ全体を壊さない
- `notFound()` 関数と組み合わせて、存在しないリソースへの適切なレスポンスが可能

**コード例**:
```tsx
// app/error.tsx（ルートレベルのエラーキャッチ）
'use client';

import { useEffect } from 'react';

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    reportError(error);
  }, [error]);

  return (
    <div role="alert">
      <h2>問題が発生しました</h2>
      <p>しばらく経ってから再試行してください。</p>
      <button onClick={reset}>再試行</button>
    </div>
  );
}

// app/dashboard/error.tsx
'use client';

export default function DashboardError({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div>
      <h2>ダッシュボードの読み込みに失敗しました</h2>
      <button onClick={reset}>再読み込み</button>
    </div>
  );
}

// app/users/[id]/page.tsx
import { notFound } from 'next/navigation';
import { getUser } from '@/app/_lib/dal/user'; // DAL 経由で取得する（data-access-layer.md #1）

export default async function UserPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params; // Next.js 15 以降の params は Promise（v16 で同期アクセスは削除）
  const user = await getUser(id);
  if (!user) notFound();
  return <UserProfile user={user} />;
}

// app/users/[id]/not-found.tsx
export default function UserNotFound() {
  return <div>ユーザーが見つかりません</div>;
}
```

**出典**:
- [Next.js Docs: Error Handling](https://nextjs.org/docs/app/building-your-application/routing/error-handling) (Next.js公式)
- [Next.js Docs: How to upgrade to version 16 — Async Request APIs](https://nextjs.org/docs/app/guides/upgrading/version-16#async-request-apis-breaking-change) (Next.js公式、v16 で `params` の同期アクセスが削除された) ※2026-10-25 確認

**バージョン**: Next.js 13+（コード例の `await params` は 15+）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. Result 型パターンでエラーを値として扱う

例外のスロー（throw/catch）の代わりに Result 型でエラーを戻り値として表現する。
Server Actions や API 呼び出しで特に有効。

**根拠**:
- 例外は型システムに現れないため、エラーケースの処理が見えなくなる
- Result 型と `never` による網羅性チェックを組み合わせると、エラーケースの処理漏れを TypeScript が検出できる（Result 型にするだけでは、呼び出し側が `ok` を確かめずに使うことは防げない）
- `try/catch` ブロックの乱用を防ぎ、エラー処理の一貫性が保てる

**コード例**:
```ts
// shared/types/result.ts
export type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

export function ok<T>(value: T): Result<T, never> {
  return { ok: true, value };
}

export function err<E>(error: E): Result<never, E> {
  return { ok: false, error };
}

// features/auth/actions/login.ts
'use server';

import { ok, err, Result } from '@/shared/types/result';
import { logger } from '@/shared/lib/logger';

type LoginError =
  | { type: 'invalid_credentials' }
  | { type: 'account_locked'; until: Date }
  | { type: 'unexpected' }; // 内部例外の詳細はクライアントに返さない

export async function login(
  email: string,
  password: string
): Promise<Result<{ userId: string }, LoginError>> {
  try {
    const user = await db.user.findUnique({ where: { email } });

    if (!user || !verifyPassword(password, user.passwordHash)) {
      return err({ type: 'invalid_credentials' });
    }

    if (user.lockedUntil && user.lockedUntil > new Date()) {
      return err({ type: 'account_locked', until: user.lockedUntil });
    }

    return ok({ userId: user.id });
  } catch (e) {
    // DB 接続情報などを含みうる例外の詳細はサーバーログにだけ残す（#5 の情報漏洩防止）
    logger.error({ err: e }, 'login failed');
    return err({ type: 'unexpected' });
  }
}

// 呼び出し側
const result = await login(email, password);
if (!result.ok) {
  switch (result.error.type) {
    case 'invalid_credentials':
      showError('メールアドレスまたはパスワードが間違っています');
      break;
    case 'account_locked':
      showError(`アカウントは ${result.error.until.toLocaleString()} までロックされています`);
      break;
    case 'unexpected':
      showError('通信エラーが発生しました');
      break;
    default: {
      const unhandled: never = result.error;
      throw new Error(`Unhandled login error: ${JSON.stringify(unhandled)}`);
    }
  }
} else {
  redirectToDashboard(result.value.userId);
}
```

**Throw / Result / Promise.reject の判断フロー**:

3 つのエラー伝達方法は排他ではなく、**境界ごとに使い分ける**。判断の核心は「呼び出し元が回復可能か」と「エラーが型システムに表れる必要があるか」。

```dot
digraph error_strategy {
    "エラー発生" [shape=doublecircle];
    "回復可能？" [shape=diamond];
    "呼び出し元が分岐したい？" [shape=diamond];
    "境界を越える？\n(Server Action / API / Worker)" [shape=diamond];

    "Use Result<T, E>" [shape=box, style=filled, fillcolor="#d1fae5"];
    "Throw + Error Boundary" [shape=box, style=filled, fillcolor="#fef3c7"];
    "Throw + 共通ハンドラ" [shape=box, style=filled, fillcolor="#fee2e2"];

    "エラー発生" -> "回復可能？";
    "回復可能？" -> "Throw + Error Boundary" [label="No (バグ・不変条件違反)"];
    "回復可能？" -> "呼び出し元が分岐したい？" [label="Yes"];
    "呼び出し元が分岐したい？" -> "境界を越える？\n(Server Action / API / Worker)" [label="Yes"];
    "呼び出し元が分岐したい？" -> "Throw + 共通ハンドラ" [label="No (たまたまリトライ等)"];
    "境界を越える？\n(Server Action / API / Worker)" -> "Use Result<T, E>" [label="Yes"];
    "境界を越える？\n(Server Action / API / Worker)" -> "Use Result<T, E>" [label="No"];
}
```

**判断マトリクス**:

| シチュエーション | 手段 | 理由 |
|---|---|---|
| Server Action / API レスポンス | **Result 型** | 呼び出し元が UI 分岐したい・型で網羅性確認 |
| ユーザー入力のバリデーション失敗 | **Result 型**（zod の `safeParse`） | 全エラーを集約してフォームに表示 |
| 検索結果が見つからない（404 相当の業務ロジック） | **Result 型** または `null`/`Option` | 「失敗」ではなく「正常な結果の 1 つ」 |
| 認証・認可失敗（DAL・page） | **Throw**（`unauthorized()` / `forbidden()` / `redirect()`） | DAL は最後の砦として処理を止める（[`data-access-layer.md`](./data-access-layer.md) #2） |
| 認証・認可失敗（UI から呼ぶ Server Action が分岐用に返す場合） | **Result 型** | UI で異なる扱いが必要（ログインモーダル等）。DAL が throw した場合はそのまま伝播させる |
| ネットワーク・DB 接続失敗 | **Throw** → グローバルハンドラ | 局所で扱えず、全体で対処 |
| プログラミングエラー（assertion 失敗・型保証違反） | **Throw** | バグ。クラッシュさせて Sentry で観測 |
| サードパーティ SDK の例外伝播 | **Throw** → Result 変換層 | 境界で `tryCatch` して Result 化 |
| 競合状態（race condition） | **Throw** + Error Boundary | レンダリング途中の予期せぬ状態。Suspense 再試行 |

**「常に Result 型」が破綻するケース**:

```ts
// Bad: 深い呼び出しチェーンで全関数が Result を返す → ノイズが多い
function deeplyNested(): Result<Data, AllErrors> {
  const a = stepA();
  if (!a.ok) return err(a.error);
  const b = stepB(a.value);
  if (!b.ok) return err(b.error);
  const c = stepC(b.value);
  if (!c.ok) return err(c.error);
  return c;
}

// Good: 境界では Result、内部では throw して境界で catch する
async function performTransaction(input: Input): Promise<Result<Output, TxError>> {
  try {
    const validated = validate(input);       // throw on validation failure
    const fetched = await fetchData(validated);  // throw on network error
    const processed = process(fetched);      // throw on logic error
    return ok(processed);
  } catch (e) {
    return err(classifyError(e));            // 境界で Result に変換
  }
}
```

**Promise.reject はいつ使うか**:

`Promise.reject` は本質的には async コンテキストでの `throw` と同等。明示的に使う場面は限られる:

- TanStack Query の `queryFn` が「リトライさせたい」エラーを返す時（Query は throw を期待する）
- React の `use()` フックが Promise を解決する文脈（reject → ErrorBoundary に伝播）
- 既存の Promise ベース API（fetch、IndexedDB 等）との互換性

```ts
// Good: TanStack Query が throw されたエラーを必要とする
useQuery({
  queryKey: ['user', id],
  queryFn: async () => {
    const result = await loginAction(); // Result 型を返す内部
    if (!result.ok) {
      throw new Error(result.error.message); // Query 用に throw に変換
    }
    return result.value;
  },
});
```

**ライブラリ選定（neverthrow / fp-ts / Effect）**:

- **手書きの Result 型**（推奨デフォルト）: 上記コード例の形。学習コストゼロ、依存追加なし
- **neverthrow**: `Result<T, E>` + `.map()` / `.andThen()` チェーン。関数型に親しめるチーム向け
- **fp-ts**: Either / TaskEither など本格関数型。チームに既存知識がなければ過剰
- **Effect**: エラー・依存・副作用を統合した次世代型。新規プロジェクトでチーム合意があれば

選定原則: **言語標準の機能で書ける範囲なら自前で書く**。チームのスキルセットと相談。

**出典**:
- [TypeScript Docs: Discriminated Unions](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions) (TypeScript公式)
- [Joel Spolsky: Exceptions](https://www.joelonsoftware.com/2003/10/13/13/) (Joel on Software, 2003)
- [neverthrow](https://github.com/supermacro/neverthrow) (supermacro)
- [Effect documentation](https://effect.website/) (Effect TS)

**バージョン**: TypeScript 5+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 3. エラー境界とローディング状態を Suspense で統合管理する

React の ErrorBoundary と Suspense を組み合わせて、
ローディング・エラー・成功の状態を宣言的に管理する。

**根拠**:
- `loading.tsx` / `error.tsx` が ErrorBoundary と Suspense を自動的に設定する
- ローディング・エラー状態の管理ロジックをコンポーネントから分離できる
- Suspense が反応するのは、Suspense 対応のデータ源（Server Component、`use` で読む Promise、`useSuspenseQuery` など）だけ。Effect やイベントハンドラーで始めた取得には反応しない
- Error Boundary はレンダー中のエラーを捕まえる。イベントハンドラーや `setTimeout` などの非同期コールバック、SSR 中のエラーは対象外なので、個別に処理する（`useTransition` の `startTransition` に渡した処理のエラーは捕まえられる）

**コード例**:
```tsx
// app/dashboard/loading.tsx
export default function DashboardLoading() {
  return (
    <div>
      <div className="h-8 w-48 animate-pulse rounded bg-gray-200" />
      <div className="mt-4 grid grid-cols-3 gap-4">
        {Array.from({ length: 3 }).map((_, i) => (
          <div key={i} className="h-32 animate-pulse rounded bg-gray-200" />
        ))}
      </div>
    </div>
  );
}

// app/dashboard/page.tsx
import { Suspense } from 'react';
import { ErrorBoundary } from 'react-error-boundary';

export default function DashboardPage() {
  return (
    <div>
      <h1>ダッシュボード</h1>

      <ErrorBoundary fallback={<StatsError />}>
        <Suspense fallback={<StatsSkeleton />}>
          <StatsPanel />
        </Suspense>
      </ErrorBoundary>

      <ErrorBoundary fallback={<FeedError />}>
        <Suspense fallback={<FeedSkeleton />}>
          <ActivityFeed />
        </Suspense>
      </ErrorBoundary>
    </div>
  );
}
```

**出典**:
- [Next.js Docs: Error Handling with Suspense](https://nextjs.org/docs/app/building-your-application/routing/error-handling) (Next.js公式)
- [React Docs: Suspense](https://react.dev/reference/react/Suspense) (React公式)
- [React Docs: Error Boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary) (React公式、捕捉できないエラーの一覧) ※2026-12-29 確認

**バージョン**: Next.js 13+, React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. Error Boundary にフォールバック UI とリカバリー手段を必ず設ける

クライアントコンポーネントのランタイムエラーを `react-error-boundary` でキャッチし、
ユーザーが操作を継続できるフォールバック UI（再試行ボタン・ホームへの導線）を提供する。
エラーの種類に応じて「再試行で回復できるか」「ページリロードが必要か」を区別して設計する。

**根拠**:
- React の Error Boundary は render 中の例外のみキャッチし、イベントハンドラ内の例外はキャッチしない（別途処理が必要）
- フォールバックなしでは画面が空白になりユーザー体験を著しく損なう
- Error Boundary を置いていない SPA では、`lazy` import したルートのモジュールトップレベルで例外が出ると、レイアウトごとツリーが外れて画面全体が白くなると報告されている（zod 4.3 以降の `.pick()` が refine 済みスキーマで例外を投げた事例。型チェック・lint・ビルドは通っていた）。ルート単位の境界を置けば影響を該当画面に閉じ込められる
- `react-error-boundary` の `onError` コールバックで Sentry 等への報告を一元化できる。Sentry だけを使うなら `Sentry.ErrorBoundary` でもよく、`beforeCapture` で機能名のタグを付けられる。どちらも関数の props を受け取るので、Client Component のラッパーに包む。両方を重ねると二重に報告される

**コード例**:
```tsx
// shared/components/AppErrorBoundary.tsx
// 関数 props（FallbackComponent / onError / onReset）を扱うので Client Component にする。
// これで Server Component の layout などからも <AppErrorBoundary> として使える
'use client';

import { ErrorBoundary, FallbackProps } from 'react-error-boundary';
import * as Sentry from '@sentry/nextjs';

function ErrorFallback({ error, resetErrorBoundary }: FallbackProps) {
  const isNetworkError = error.message.includes('fetch');

  return (
    <div role="alert" className="rounded border border-red-200 bg-red-50 p-4">
      <h2 className="font-semibold text-red-800">エラーが発生しました</h2>
      <p className="mt-1 text-sm text-red-600">
        {isNetworkError
          ? 'ネットワーク接続を確認して再試行してください。'
          : '予期しないエラーが発生しました。'}
      </p>
      <div className="mt-3 flex gap-2">
        <button
          onClick={resetErrorBoundary}
          className="rounded bg-red-600 px-3 py-1.5 text-sm text-white hover:bg-red-700"
        >
          再試行
        </button>
        <a href="/" className="rounded border px-3 py-1.5 text-sm hover:bg-gray-50">
          ホームに戻る
        </a>
      </div>
    </div>
  );
}

export function AppErrorBoundary({ children }: { children: React.ReactNode }) {
  return (
    <ErrorBoundary
      FallbackComponent={ErrorFallback}
      onError={(error, info) => {
        Sentry.captureException(error, {
          extra: { componentStack: info.componentStack },
        });
      }}
      onReset={() => {
        // 必要に応じてキャッシュや状態をリセット
      }}
    >
      {children}
    </ErrorBoundary>
  );
}

// Bad: フォールバックなし
<ErrorBoundary>
  <RiskyComponent />
</ErrorBoundary>
// → エラー時に空白になる
```

**出典**:
- [react-error-boundary](https://github.com/bvaughn/react-error-boundary) (Brian Vaughn / GitHub)
- [React Docs: Error Boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary) (React公式)
- [zod 4.3 から、refine 済みスキーマの .pick() が例外を投げる](https://zenn.dev/kana001_bit/articles/zod-pick-refined-white-screen) (Zenn個人記事、境界なしで画面全体が白くなる事例) ※2026-11-01に実際にfetch成功
  > "落ちたときにエラー表示ではなく真っ白になるのは、エラー境界（ErrorBoundary）をどこにも置いていなかったからです。"
  > (セクション "画面全体が白くなった理由と、チェックを通っていた理由")

**バージョン**: react-error-boundary 4+, React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. 非同期処理のエラーは API 層で分類した結果から、ユーザー向けの安全なメッセージに変換して表示する

API 呼び出し・データ取得のエラーをそのままユーザーに表示しない。
HTTP ステータスやネットワークエラーの分類は API 層（[`api-client/error-handling.md`](../api-client/error-handling.md) #1 の `ApiError`・#2 のネットワークエラーの区別）で行い、
UI 層では分類済みのエラーを、ユーザーが次に取る行動（再試行・ログイン・入力修正）が分かるメッセージに変換するだけにする。

**根拠**:
- `error.message` をそのまま表示するとスタックトレースや内部情報が漏洩する
- 分類を UI 層で実装し直すと、API 層の分類（リトライ判定など）と食い違う。分類は 1 か所に置き、UI 層は変換だけを持つ
- 変換を 1 つの関数にまとめると、画面ごとに文言がばらつかない
- サーバー側の想定外の失敗では、固定の文言に、失敗ごとに作ったランダムな問い合わせ番号を添えて返し、同じ番号を例外と一緒にログへ残す（OWASP）。利用者は番号を伝えるだけで済み、内部情報を見せずに該当のログを探せる。文言は例外から組み立てない。ログイン・登録・パスワード再設定の検証エラーは、アカウントの有無が分かる書き方をしない

**コード例**:
```ts
// shared/lib/to-user-message.ts
import { ApiError } from '@/lib/api-error'; // 分類は API 層（api-client/error-handling.md #1）

const MESSAGES_BY_STATUS: Partial<Record<number, string>> = {
  401: 'ログインが必要です。再度サインインしてください。',
  403: 'この操作を行う権限がありません。',
  404: 'お探しのページまたはデータが見つかりません。',
  422: '入力内容を確認してください。',
  429: 'しばらく待ってから再試行してください。',
};

export function toUserMessage(error: unknown): string {
  if (error instanceof ApiError) {
    if (error.isServerError) {
      return 'サーバーエラーが発生しました。しばらく経ってから再試行してください。';
    }
    return MESSAGES_BY_STATUS[error.status] ?? '予期しないエラーが発生しました。';
  }
  // ApiError にならなかったもの（fetch の reject など）は詳細を見せず、接続の確認を促す
  return '通信に失敗しました。接続を確認して再試行してください。';
}

// 使用例
try {
  await updateProfile(input);
} catch (e) {
  setError(toUserMessage(e));
}

// Bad: エラーをそのまま表示
catch (e) {
  setError(String(e)); // "TypeError: Failed to fetch" などの内部情報が表示される
}
```

**出典**:
- [MDN: Error handling best practices](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling) (MDN Web Docs)
- [TypeScript Handbook: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) (TypeScript公式)
- [OWASP Error Handling Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Error_Handling_Cheat_Sheet.md) (OWASP CheatSheetSeries 公式、応答に出す情報とログに残す情報の分け方・問い合わせ番号。[2026-12-28 の更新](https://github.com/OWASP/CheatSheetSeries/commit/b6f92c7b16e6ed56c9ea3c337bd9e686e1161042)) ※2026-12-28 fetch
  > "Generate a random identifier for each failure and log it with the exception, so support staff can find the entry."
  > (セクション "Keep Internal Details Out of Responses")

**バージョン**: TypeScript 5+
**確信度**: 高
**最終更新**: 2026-12-28

---

### 6. Vite 製 SPA のデプロイ後に起きるチャンク読み込み失敗は `vite:preloadError` で識別し、新バージョンを確かめてからバージョンごとに 1 回だけリロードする

SPA を開いたまま新しいバージョンがデプロイされると、古い JS が削除済みの古いチャンクを `import()` して失敗する。Vite はこの失敗時に `window` へ `vite:preloadError` を出すので、アプリの描画より前にリスナーを登録し、エラーを文言ではなくイベントで識別する。エラー境界では「チャンク読み込み失敗」だけを専用の回復 UI に切り替え、ビルドごとに変わるバージョン（例: `version.txt`）を `cache: 'no-store'` で取得して、新しいバージョンが出ていればリロード、出ていなければ通信失敗として「再読み込み」ボタンを出す。リロードは目当てのバージョンを `sessionStorage` に記録して同じバージョンでは繰り返さず、HTML には `Cache-Control: no-cache` を付ける。

**根拠**:
- Vite 公式は、動的 import の読み込みに失敗したときに `vite:preloadError` を出し、`event.payload` に元のエラーが入ること、デプロイで旧アセットが消えると以前から開いていた利用者が import エラーになるケースにこのイベントが使えることを説明している。あわせて HTML に `Cache-Control: no-cache` を付けないと古いアセットが参照され続けるとしている
- エラー文言はブラウザごとに異なり（Chrome: `Failed to fetch dynamically imported module` / Safari: `Importing a module script failed.`、リライトで `index.html` が返ると MIME type エラー）、Safari の文言にはチャンク URL が入らない。文言をキーにした自動リロード（TanStack Router の `lazyRouteComponent`）が Safari で効かなかったと GENDA の記事は報告している。同記事は、`vite:preloadError` で受け取ったエラーとエラー境界に届くエラーが同じオブジェクトであることを Vite 8.3 のコードで確かめ、`includes` で識別している
- 公式は、リトライ可能なモジュール読み込みに対応していない古いブラウザでは失敗がモジュールマップにキャッシュされるため、ページのリロードが必要だとしている。回復 UI の「再読み込み」はルーターの再試行ではなく `location.reload()` にする
- `event.preventDefault()` を呼ぶとエラーは投げられない（公式）。GENDA の記事は、止めると画面のコンポーネントが取り出せずに別のエラーになるため止めなかったと報告している
- 既に読み込んだチャンクだけで済む画面を行き来していると失敗が起きず、古いバージョンのまま動き続ける。同記事は、ルーターの遷移前イベント（`onBeforeNavigate`）で、前の遷移までに確かめたバージョンが新しければリロードし、`version.txt` の取得は待たずに裏で行う構成を採っている
- CDN やブラウザのキャッシュで古い `index.html` が返るとリロードが無限に続くため、リロード済みのバージョンを `sessionStorage`（タブごと）に記録して 2 回目を止める。観測層では、リロード後も古いバージョンのままのときだけ Sentry に送る（`beforeSend` で間引く。`observability/error-tracking.md` のフィルタ方針と併用）

**コード例**:
```tsx
// Good: アプリの描画より前に登録し、エラーオブジェクトそのもので識別する
const chunkLoadErrors: unknown[] = [];
window.addEventListener('vite:preloadError', (event) => {
  chunkLoadErrors.push(event.payload); // preventDefault() は呼ばない
});
export const isChunkLoadError = (error: unknown) => chunkLoadErrors.includes(error);

let latestVersion = import.meta.env.VITE_APP_VERSION; // ビルド時に define で埋め込む
export async function checkLatestVersion() {
  try {
    const res = await fetch('/version.txt', { cache: 'no-store' });
    if (res.ok) latestVersion = (await res.text()).trim();
  } catch {
    // 通信失敗時は前に確かめた値のまま
  }
}
export const shouldReload = () =>
  latestVersion !== import.meta.env.VITE_APP_VERSION &&
  latestVersion !== sessionStorage.getItem('reloadedVersion');
export function reload() {
  sessionStorage.setItem('reloadedVersion', latestVersion); // 同じバージョンで繰り返さない
  window.location.reload();
}

// エラー境界のフォールバック（isChunkLoadError のときだけ表示する）
function ChunkLoadErrorFallback() {
  const [checking, setChecking] = useState(true);
  useEffect(() => {
    void (async () => {
      await checkLatestVersion();
      if (shouldReload()) reload();
      else setChecking(false);
    })();
  }, []);
  if (checking) return <Pending />;
  return (
    <>
      <p>通信に失敗しました。通信状態を確認して、再度お試しください。</p>
      <button onClick={() => window.location.reload()}>再読み込み</button>
    </>
  );
}

// Bad: エラー文言で判定し、無条件にリロードする
window.addEventListener('error', (e) => {
  if (/dynamically imported module/.test(e.message)) location.reload();
  // Safari の文言に一致しない / 古い index.html が返ると無限リロードになる
});
```

**アンチパターン**:
- `vite:preloadError` で `event.preventDefault()` して握りつぶす（`import()` の結果が使えず別のエラーになる）
- チャンク読み込み失敗を汎用の「予期せぬエラー」画面に流し、リロード以外の脱出手段を用意しない
- `index.html` を長期キャッシュさせる（リロードしても古いチャンクを参照し続ける）
- デプロイのたびに必ず起きるチャンク読み込み失敗をすべて Sentry に送り、調べるべきエラーを埋もれさせる

**出典引用**:
> "Vite emits `vite:preloadError` event when it fails to load dynamic imports."
> ([Building for Production](https://vite.dev/guide/build), セクション "Load Error Handling") ※2026-12-09に実際にfetch成功（raw.githubusercontent.com の vitejs/vite `docs/guide/build.md` 経由）

> "同じバージョンでは 2 回目のリロードをしません。"
> ([SPA のデプロイ後に起きるチャンクの読み込み失敗と、新しいバージョンへの切り替え](https://zenn.dev/genda_jp/articles/cfb099b2267541), セクション "リロードをくり返さない") ※2026-12-09に実際にfetch成功

**出典**:
- [Building for Production](https://vite.dev/guide/build) (Vite 公式 docs、`vite:preloadError`・`event.payload`・`preventDefault()`・HTML の `Cache-Control: no-cache`・古いブラウザでのリロード必要性) ※2026-12-09 fetch
  > "make sure to set `Cache-Control: no-cache` on the HTML file, otherwise the old assets will be still referenced."
- [SPA のデプロイ後に起きるチャンクの読み込み失敗と、新しいバージョンへの切り替え](https://zenn.dev/genda_jp/articles/cfb099b2267541) (Zenn GENDA、React / Vite / TanStack Router での実装: エラーオブジェクトでの識別・`version.txt`・遷移時の切り替え・`sessionStorage` での再リロード防止・Sentry の間引き) ※2026-12-09 fetch
  > "すでに読み込んだチャンクで済む画面だけを行き来していると、古いバージョンのまま動き続けます。"
  > (セクション "画面を移るときに切り替える")

**バージョン**: Vite（`vite:preloadError`。記事の検証は Vite 8.3）、React 18+
**確信度**: 高
**最終更新**: 2026-12-09

---

## 関連プラクティス

- [`api-client/error-handling.md`](../api-client/error-handling.md) - HTTP/API エラーの分類・リトライ・ネットワークエラー処理
- [`observability/error-tracking.md`](../observability/error-tracking.md) - Sentry によるエラー追跡とアラート
