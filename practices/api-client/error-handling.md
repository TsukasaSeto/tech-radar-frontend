# API エラー処理のベストプラクティス

> HTTP / API 層のエラー（分類、再試行の判断）を扱う。画面での表示と回復は [`architecture/error-handling.md`](../architecture/error-handling.md)、監視への送信は [`observability/error-tracking.md`](../observability/error-tracking.md) を参照。

## ルール

### 1. HTTP の失敗は、共通の `ApiError` に変換して throw する

状態コード、エラーの種類を表すコード、再試行までの待ち時間を 1 つの型にまとめる。画面に出す文言への変換は、UI の側で行う（[`architecture/error-handling.md`](../architecture/error-handling.md) #5）。

**根拠**:
- `fetch` は、4xx / 5xx でも reject しない。変換する場所が散らばると、確認の漏れが起きる
- 成否は `response.ok` で判断する。本文の有無や中身では判断しない
- 失敗したときの本文は、JSON とは限らない。プロキシの HTML や空の本文、`null` でも、状態コードを失わないようにする
- `Retry-After` は、秒数か日時のどちらかで届く。別のオリジンの API では、サーバーが `Access-Control-Expose-Headers` に加えないと読めない

**コード例**:
```ts
// Good: lib/api-error.ts
import { z } from 'zod';

export class ApiError extends Error {
  override readonly name = 'ApiError';
  readonly status: number;
  readonly code: string;
  readonly retryAfterMs: number | undefined;

  constructor(status: number, code: string, message: string, retryAfterMs?: number) {
    super(message);
    this.status = status;
    this.code = code;
    this.retryAfterMs = retryAfterMs;
  }

  get isServerError() {
    return this.status >= 500;
  }
}

const errorBody = z.object({ code: z.string(), message: z.string() }).partial().catch({});

export function toApiError(res: Response, body: unknown): ApiError {
  const { code = 'UNKNOWN', message = `HTTP ${res.status}` } = errorBody.parse(body);
  return new ApiError(res.status, code, message, parseRetryAfter(res.headers.get('Retry-After')));
}

export function parseRetryAfter(value: string | null): number | undefined {
  if (!value) return undefined;
  if (/^\d+$/.test(value)) return Number(value) * 1000;
  const date = / GMT$/.test(value) ? Date.parse(value) : Number.NaN;
  return Number.isNaN(date) ? undefined : Math.max(0, date - Date.now());
}

export async function assertOk(res: Response): Promise<void> {
  if (res.ok) return;
  throw toApiError(res, await res.json().catch(() => undefined));
}
```

```ts
// Bad: 本文が HTML だと SyntaxError になり、502 だったことが分からなくなる
const body = await res.json();
if (!res.ok) throw new Error(body.message);
```

**出典**:
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-15) (IETF、状態コード) ※2026-12-31 確認
- [RFC 9110: Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3) (IETF、秒数と日時の 2 形式) ※2026-12-31 確認
- [Access-Control-Expose-Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Expose-Headers) (MDN、別のオリジンから読めるヘッダー) ※2026-12-31 確認

**バージョン**: 全バージョン（コード例は Zod 4+）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. 応答が届かない失敗は、中断・時間切れ・通信の失敗に分ける

`fetch` の reject には、違う原因が混ざる。画面を離れたことによる中断は失敗として扱わず、時間切れと通信の失敗だけを利用者に伝える。

**根拠**:
- 中断は `AbortError`、`AbortSignal.timeout()` の時間切れは `TimeoutError` になる。どちらも `DOMException`
- 通信の失敗は `TypeError` になるが、URL の誤りや CSP による拒否も同じ型で届く。原因を断定する文言にしない
- `try` で囲むのは `fetch` だけにする。JSON の解析の失敗まで含めると、通信の失敗と区別できない
- `navigator.onLine` が `true` でも、インターネットにつながるとは限らない。文言の補助に使い、再試行の判断には使わない

**コード例**:
```ts
// Good: 通信の失敗だけを NetworkError に変え、中断と時間切れはそのまま投げる
import { assertOk } from '@/lib/api-error'; // #1

export class NetworkError extends Error {
  override readonly name = 'NetworkError';
}

export async function send(input: string, init: RequestInit = {}): Promise<Response> {
  let res: Response;
  try {
    res = await fetch(input, init);
  } catch (error) {
    if (init.signal?.aborted) throw error; // AbortError か TimeoutError
    throw new NetworkError('応答を受け取れませんでした', { cause: error });
  }
  await assertOk(res);
  return res;
}

export const isCanceled = (error: unknown) =>
  error instanceof DOMException && error.name === 'AbortError';
```

```ts
// Bad: 利用者が画面を離れただけでも、エラーを表示する
try {
  await send('/api/users', { signal });
} catch {
  showError('インターネット接続を確認してください');
}
```

**出典**:
- [Window: fetch() - Exceptions](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch#exceptions) (MDN、reject する条件) ※2026-12-31 確認
- [AbortSignal: timeout()](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static) (MDN、`TimeoutError` と `AbortError` の違い) ※2026-12-31 確認
- [Navigator: onLine](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/onLine) (MDN、`true` は接続を保証しない) ※2026-12-31 確認

**バージョン**: 全モダンブラウザ（`TimeoutError` の区別は Chrome 124+）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. 再試行は 1 つの層だけで行い、重ねて実行しても安全なリクエストに限る

再試行してよいかは、「失敗が一時的か」と「2 回実行されても結果が変わらないか」の両方で決める。間隔は指数バックオフにばらつき（ジッター）を加え、回数に上限を付ける。

| 失敗 | GET / HEAD / PUT / DELETE | POST / PATCH |
|---|---|---|
| 429、503 | `Retry-After` を待って再試行 | サーバーが重複を防ぐ場合だけ |
| 408、500、502、504、通信の失敗、時間切れ | 回数を絞って再試行 | サーバーが重複を防ぐ場合だけ |
| 401 | トークンを更新して 1 回だけ（[`security/auth-token-storage.md`](../security/auth-token-storage.md) #5） | 同左 |
| 409 | 最新の状態を取得し、利用者かアプリが競合を解決してから | 同左 |
| 400、403、404、422 | しない | しない |

**根拠**:
- 通信ライブラリと TanStack Query の両方で再試行すると、回数が掛け算になる。どちらかを 0 にする
- 失敗の応答でも、サーバーでは処理が終わっていることがある。POST の再試行には、サーバーが重複を防ぐ仕組み（`Idempotency-Key` など）が要る。ヘッダーを付けるだけでは防げない
- 重複を防ぐキーは、利用者の 1 回の操作につき 1 つ作り、再試行でも同じ値と同じ本文を送る。結果が分からないまま失敗したら、次に押されたときも同じキーを使う
- 間隔をそろえると、障害から戻ったサーバーに全員が同時に再送する
- `Retry-After` が待てる長さを超えたら、短く切り詰めて送らず、失敗として扱う
- 時間切れの `signal` は使い回せない。試すたびに作る（[`rest.md`](./rest.md) #1）

**コード例**:
```ts
// Good: 再試行は TanStack Query に任せ、ky 側は retry: 0 にする
import { ApiError } from '@/lib/api-error'; // #1
import { NetworkError } from '@/lib/send'; // #2

const RETRYABLE = new Set([408, 429, 500, 502, 503, 504]);
const MAX_WAIT_MS = 30_000;

export function shouldRetry(failureCount: number, error: Error): boolean {
  if (failureCount >= 2) return false;
  if (error instanceof ApiError) {
    return RETRYABLE.has(error.status) && (error.retryAfterMs ?? 0) <= MAX_WAIT_MS;
  }
  return error instanceof NetworkError || error.name === 'TimeoutError';
}

export function retryDelay(failureCount: number, error: Error): number {
  if (error instanceof ApiError && error.retryAfterMs !== undefined) return error.retryAfterMs;
  return Math.random() * Math.min(1000 * 2 ** failureCount, MAX_WAIT_MS);
}

// new QueryClient({ defaultOptions: { queries: { retry: shouldRetry, retryDelay } } }) として使う
// 更新（useMutation）は、既定では再試行しない
```

```ts
// Good: 重複を防ぐ API だけ、更新も再試行する。キーは variables に入れ、再試行でも変えない
export const usePurchase = () =>
  useMutation({
    mutationFn: ({ order, idempotencyKey }: { order: Order; idempotencyKey: string }) =>
      postOrder(order, { 'Idempotency-Key': idempotencyKey }),
    retry: shouldRetry,
    retryDelay,
  });
```

```ts
// Bad: 試すたびにキーが変わるので、二重に購入される
mutationFn: (order: Order) => postOrder(order, { 'Idempotency-Key': crypto.randomUUID() }),
```

**出典**:
- [RFC 9110: Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2) (IETF、自動で再送してよいメソッド) ※2026-12-31 確認
- [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) (AWS Architecture Blog、ばらつきを加える理由) ※2026-12-31 確認
- [Stripe API: Idempotent requests](https://docs.stripe.com/api/idempotent_requests) (Stripe公式、同じキーと同じ本文で送る) ※2026-12-31 確認
- [TanStack Query: Query Retries](https://tanstack.com/query/latest/docs/framework/react/guides/query-retries) (TanStack公式、`retry` と `retryDelay`) ※2026-12-31 確認

**バージョン**: TanStack Query 5+（コード例）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. GraphQL は HTTP 200 でも失敗を含むので、`errors` と `data` の両方を確かめる

GraphQL の応答は、`data` と `errors` を同時に持てる。部分的に成功した結果を使うかどうかを、クエリごとに決める。

**根拠**:
- 失敗した項目は `null` になり、理由は `data` と同じ階層の `errors` に入る。`errors` を見ないと、「データがない」のか「取得に失敗した」のか区別できない
- 新しい形式（`application/graphql-response+json`）では、4xx / 5xx でも本文に `errors` が入る。HTML のエラー画面と、`Content-Type` で見分ける
- Apollo Client は、既定（`errorPolicy: 'none'`）では部分的なデータを捨てる。使うなら `'all'` を指定する
- urql は、`data` と `error` の両方を返す。`error` があるだけで画面全体をエラーにしない

**コード例**:
```tsx
// Good: 取得できた部分は表示し、失敗したことも伝える（Apollo Client）
import { useQuery } from '@apollo/client/react';

export function Dashboard() {
  const { data, error, loading } = useQuery(DashboardQuery, { errorPolicy: 'all' });
  if (loading) return <p>読み込み中です</p>;
  return (
    <>
      {error && <p role="alert">一部の情報を読み込めませんでした</p>}
      {data?.sales && <SalesChart sales={data.sales} />}
    </>
  );
}
```

```ts
// Good: 素の fetch で呼ぶ場合
export async function graphqlRequest(query: string, variables: Record<string, unknown>) {
  const res = await fetch('/api/graphql', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Accept: 'application/graphql-response+json, application/json;q=0.9',
    },
    body: JSON.stringify({ query, variables }),
  });
  const isGraphQL = res.headers.get('Content-Type')?.startsWith('application/graphql-response+json');
  if (!isGraphQL) await assertOk(res); // #1
  const { data, errors } = responseSchema.parse(await res.json());
  if (errors?.length) throw new Error(errors.map((error) => error.message).join('\n'));
  return data;
}
```

```ts
// Bad: 200 なら成功とみなす
if (res.ok) return (await res.json()).data;
```

**出典**:
- [GraphQL Specification: Response](https://spec.graphql.org/September2025/#sec-Response) (GraphQL仕様、`data` と `errors`) ※2026-12-31 確認
- [GraphQL over HTTP](https://graphql.github.io/graphql-over-http/draft/) (GraphQL の草案、`Content-Type` と状態コード) ※2026-12-31 確認
- [Apollo Client: Handling operation errors](https://www.apollographql.com/docs/react/data/error-handling) (Apollo公式、`errorPolicy`) ※2026-12-31 確認

**バージョン**: Apollo Client 4+、urql 5+
**確信度**: 高
**最終更新**: 2026-12-31

---
