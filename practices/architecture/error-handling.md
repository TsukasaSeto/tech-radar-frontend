# エラーハンドリングのベストプラクティス

> エラー処理は 3 つの層で分担する。このファイルは UI 側（エラー境界、結果の型、文言）を扱う。
> 通信のエラーの分類と再試行は [`api-client/error-handling.md`](../api-client/error-handling.md)、監視への送信は [`observability/error-tracking.md`](../observability/error-tracking.md) を参照。

## ルール

### 1. ルートごとに `error.tsx` を置き、再試行には `retry()` を使う

`error.tsx` は、ページの描画中に起きた想定外のエラーを受け止める。再試行ボタンでは `retry()` を呼び、データを取り直す。見つからないだけの場合は `notFound()` と `not-found.tsx` で表す。

**根拠**:
- `reset()` は、データを取り直さずに描画だけをやり直す。取得の失敗では、同じ結果になりやすい
- `error` の型は `unknown`。投げられる値は `Error` とは限らない
- 本番では、Server Component のエラーの文言は伏せられる。`digest` でサーバーのログと照合する
- 同じ階層の `layout.tsx` のエラーは受け止めない。ルートの layout のエラーには `global-error.tsx` を置き、`<html>` と `<body>` も返す
- 送信が始まった後に `notFound()` を呼んでも、ステータスは 200 のままになる（[`nextjs/routing.md`](../nextjs/routing.md) #4）

**コード例**:
```tsx
// Good: app/dashboard/error.tsx
'use client';

import { useEffect } from 'react';
import * as Sentry from '@sentry/nextjs';

export default function DashboardError({ error, retry }: { error: unknown; retry: () => void }) {
  useEffect(() => {
    Sentry.captureException(error);
  }, [error]);

  return (
    <div role="alert">
      <h2>ダッシュボードを表示できませんでした</h2>
      <button type="button" onClick={() => retry()}>
        再試行
      </button>
    </div>
  );
}
```

```tsx
// Bad: 取り直さないので、同じ失敗を繰り返す。内部の文言もそのまま見せている
'use client';

export default function DashboardError({ error, reset }: { error: Error; reset: () => void }) {
  return <button onClick={reset}>{error.message}</button>;
}
```

**出典**:
- [error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error) (Next.js公式、`retry` と `reset`、捕まえる範囲、`global-error`) ※2026-12-31 確認
- [not-found.js](https://nextjs.org/docs/app/api-reference/file-conventions/not-found) (Next.js公式、ステータスの扱い) ※2026-12-31 確認

**バージョン**: Next.js 16.3+（`retry`）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. 想定できる失敗は結果の型で返し、想定外の失敗は throw する

入力の誤りや更新の競合のように、利用者が直せる失敗は、種類を持つ結果として返す。DB の障害やバグは throw し、エラー境界と監視に任せる。

**根拠**:
- 例外は型に現れないので、呼び出し側が処理を忘れても気づけない。種類を持つ Union 型なら、処理の漏れを型で見つけられる（[`typescript/type-design.md`](../typescript/type-design.md) #2）
- 想定外の失敗まで結果に変えると、監視に届かず、呼び出し側も直しようがない
- すべてを囲む `catch` は、`redirect()` や `notFound()` が投げる制御用の値まで捕まえる（[`nextjs/server-actions.md`](../nextjs/server-actions.md) #6）
- TanStack Query の `queryFn` は、throw を失敗とみなす。結果の型を返す関数を使うなら、失敗のときに throw する
- 専用のライブラリは、`map` や `andThen` で処理をつなぐ必要が出てから検討する

**コード例**:
```ts
// Good: 直せる失敗だけを返す。DB の障害はそのまま throw される
type RenameResult =
  | { ok: true; name: string }
  | { ok: false; reason: 'invalid_name' | 'name_taken' };

export async function renameProject(id: string, input: unknown): Promise<RenameResult> {
  const name = z.string().trim().min(1).max(50).safeParse(input);
  if (!name.success) return { ok: false, reason: 'invalid_name' };
  const renamed = await updateProjectName(id, name.data); // 認可は DAL
  return renamed ? { ok: true, name: name.data } : { ok: false, reason: 'name_taken' };
}
```

```ts
// Good: 種類が増えたときに、型エラーで気づける
const messages = {
  invalid_name: '名前は 1〜50 文字で入力してください',
  name_taken: 'その名前はすでに使われています',
} satisfies Record<Extract<RenameResult, { ok: false }>['reason'], string>;
```

```ts
// Bad: 原因が分からなくなり、監視にも残らない
export async function renameProject(id: string, name: string) {
  try {
    await updateProjectName(id, name);
    return { ok: true };
  } catch {
    return { ok: false };
  }
}
```

**出典**:
- [Error Handling](https://nextjs.org/docs/app/getting-started/error-handling) (Next.js公式、想定できる失敗は戻り値で表す) ※2026-12-31 確認
- [Discriminated Unions](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions) (TypeScript公式) ※2026-12-31 確認
- [TanStack Query: Query Functions](https://tanstack.com/query/latest/docs/framework/react/guides/query-functions) (TanStack公式、失敗は throw で伝える) ※2026-12-31 確認

**バージョン**: TypeScript 5+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. 独立した部分ごとにエラー境界と Suspense を置き、回復する手段を用意する

1 つのパネルの失敗で、画面全体を止めない。エラー境界で Suspense を囲み、再試行、再読み込み、別の画面への移動のうち、回復につながるものを出す。

**根拠**:
- Next.js では `next/error` の `catchError` を使う。`retry()` でデータを取り直せて、`redirect()` や `notFound()` を誤って捕まえない
- Next.js 以外では `react-error-boundary` を使う。`resetErrorBoundary()` は表示を戻すだけなので、`onReset` で失敗の原因になったキャッシュを消す
- エラー境界が捕まえるのは、描画中のエラー。イベントハンドラーや `setTimeout` のエラーは捕まえない。React 19 では、`startTransition` に渡した処理のエラーも捕まえる
- `React.lazy` は、読み込みに失敗した結果も覚える。境界を戻しても直らないので、再読み込みを案内する（#5）
- 報告する場所は 1 つに決める。`Sentry.ErrorBoundary` などと重ねない

**コード例**:
```tsx
// Good: app/_components/panel-boundary.tsx（Next.js）
'use client';

import { catchError, type ErrorInfo } from 'next/error';

function PanelFallback({ title }: { title: string }, { retry }: ErrorInfo) {
  return (
    <div role="alert">
      <p>{title}を表示できませんでした</p>
      <button type="button" onClick={() => retry()}>
        再試行
      </button>
    </div>
  );
}

export const PanelBoundary = catchError(PanelFallback);
```

```tsx
// Good: 片方が失敗しても、もう片方は使える
<PanelBoundary title="売上">
  <Suspense fallback={<PanelSkeleton />}>
    <SalesPanel />
  </Suspense>
</PanelBoundary>
<PanelBoundary title="お知らせ">
  <Suspense fallback={<PanelSkeleton />}>
    <NewsPanel />
  </Suspense>
</PanelBoundary>
```

```tsx
// Bad: 値が Error とは限らず、文言で原因を判定している。操作の手段も無い
function Fallback({ error }: { error: any }) {
  return <p>{error.message.includes('fetch') ? '通信エラー' : 'エラー'}</p>;
}
```

**出典**:
- [catchError](https://nextjs.org/docs/app/api-reference/functions/catchError) (Next.js公式、`retry()` と、`redirect()` などの扱い) ※2026-12-31 確認
- [Catching rendering errors with an error boundary](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary) (React公式、捕まえられないエラー) ※2026-12-31 確認
- [lazy](https://react.dev/reference/react/lazy) (React公式、読み込み結果を覚えること) ※2026-12-31 確認
- [react-error-boundary](https://github.com/bvaughn/react-error-boundary) (公式、`onReset` と `error` の型) ※2026-12-31 確認

**バージョン**: Next.js 16.3+、React 19+、react-error-boundary 6+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. エラーは API 層の分類をもとに、利用者が次に取る行動が分かる文言へ変える

通信のエラーの種類は API 層で分ける（[`api-client/error-handling.md`](../api-client/error-handling.md) #1・#2）。UI 側は、分類された結果を文言に変える関数を 1 つだけ持つ。

**根拠**:
- `error.message` をそのまま出すと、内部の情報が漏れる。利用者にも、何をすればよいか分からない
- 利用者が画面を離れたことによる中断は、失敗として表示しない
- 分からないエラーを「通信に失敗しました」と決め付けない。バグの場合に、利用者が接続を調べ続けることになる
- サーバー側の想定外の失敗では、毎回作るランダムな問い合わせ番号を返し、同じ番号をログに残す
- ログイン、登録、パスワード再設定の文言から、アカウントの有無が分からないようにする

**コード例**:
```ts
// Good: lib/to-user-message.ts
import { ApiError } from '@/lib/api-error';
import { isCanceled, NetworkError } from '@/lib/send';

const BY_STATUS: Partial<Record<number, string>> = {
  401: 'もう一度ログインしてください。',
  403: 'この操作を行う権限がありません。',
  404: 'データが見つかりません。',
  429: 'しばらく待ってから、もう一度お試しください。',
};

/** 表示しなくてよいときは null を返す */
export function toUserMessage(error: unknown): string | null {
  if (isCanceled(error)) return null;
  if (error instanceof DOMException && error.name === 'TimeoutError') {
    return '時間内に応答がありませんでした。もう一度お試しください。';
  }
  if (error instanceof NetworkError) {
    return '応答を受け取れませんでした。接続を確かめて、もう一度お試しください。';
  }
  if (error instanceof ApiError) {
    if (error.isServerError) return 'サーバーで問題が起きました。時間をおいてお試しください。';
    return BY_STATUS[error.status] ?? '処理を完了できませんでした。';
  }
  return '問題が発生しました。解決しない場合はお問い合わせください。';
}
```

```ts
// Bad: "TypeError: Failed to fetch" などがそのまま出る
setError(String(error));
```

**出典**:
- [Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) (OWASP公式、応答とログに出す情報の分け方、問い合わせ番号) ※2026-12-31 確認
- [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) (OWASP公式、アカウントの有無が分からない文言) ※2026-12-31 確認

**バージョン**: 全バージョン
**確信度**: 高
**最終更新**: 2026-12-31

---

### 5. Vite の SPA は、デプロイ後のチャンクの読み込み失敗を、新しい版ごとに 1 回だけ再読み込みして直す

開いたままの画面は、デプロイで消えた古い JS を読もうとして失敗する。`vite:preloadError` で失敗を見つけ、配信中の版が変わっていれば再読み込みする。変わっていなければ、再読み込みのボタンを出す。

**根拠**:
- エラーの文言はブラウザごとに違う。文言ではなく、イベントで受け取ったエラーと同じ値かどうかで判定する
- このイベントは、CSS の読み込みや、モジュールの実行中のエラーでも起きる。版が変わったことも確かめてから再読み込みする
- 再読み込みした版を `sessionStorage` に残さないと、CDN が古い HTML を返す間、再読み込みが続く
- 版の確認に失敗したときや、記録できないときは、自動で再読み込みしない
- `version.txt` が無いとき、SPA の設定によっては `index.html` が 200 で返る。値の形も確かめる
- HTML には `Cache-Control: no-cache` を付ける。古い HTML が残ると、再読み込みしても直らない
- `event.preventDefault()` を呼ぶと、エラーが投げられなくなる。読み込めなかった部品を使う場所で別のエラーになるので、呼ばない

**コード例**:
```ts
// Good: chunk-reload.ts（アプリの描画より前に読み込む）
const chunkErrors = new WeakSet<object>();
window.addEventListener('vite:preloadError', (event) => {
  chunkErrors.add(event.payload);
});

export const isChunkError = (error: unknown) =>
  typeof error === 'object' && error !== null && chunkErrors.has(error);

/** 再読み込みを始めたら true。false なら、手動の再読み込みボタンを出す */
export async function reloadIfUpdated(): Promise<boolean> {
  try {
    const res = await fetch('/version.txt', { cache: 'no-store' });
    const deployed = (await res.text()).trim();
    if (!res.ok || !/^[\w.-]{1,64}$/.test(deployed)) return false;
    if (deployed === import.meta.env.VITE_APP_VERSION) return false;
    const key = `reloaded:${deployed}`;
    if (sessionStorage.getItem(key)) return false; // この版では再読み込み済み
    sessionStorage.setItem(key, '1');
  } catch {
    return false;
  }
  window.location.reload();
  return true;
}
```

```ts
// Bad: 文言がブラウザごとに違ううえ、古い HTML が返ると再読み込みが続く
window.addEventListener('error', (event) => {
  if (/dynamically imported module/.test(event.message)) location.reload();
});
```

**出典**:
- [Load Error Handling](https://vite.dev/guide/build#load-error-handling) (Vite公式、イベントの内容、`preventDefault()`、HTML の `no-cache`) ※2026-12-31 確認
- [SPA のデプロイ後に起きるチャンクの読み込み失敗と、新しいバージョンへの切り替え](https://zenn.dev/genda_jp/articles/cfb099b2267541) (Zenn GENDA、版の確認と、再読み込みの繰り返しの防止) ※2026-12-09 fetch

**バージョン**: Vite 5+
**確信度**: 高
**最終更新**: 2026-12-31

---
