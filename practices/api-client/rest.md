# REST API クライアントのベストプラクティス

## ルール

### 1. 不要になった通信は `AbortSignal` で止め、待ち時間の上限も決める

画面の移動や条件の変更で不要になった `fetch` は、signal を渡して止める。応答を待つ時間には `AbortSignal.timeout()` で上限を付ける。

**根拠**:
- 止めないと、あとから届いた古い結果が新しい表示を上書きすることがある
- 一度止めた signal は使い回せない。渡した `fetch` はすぐ失敗するので、リクエストごとに作る
- 止まるのは signal を受け取る処理だけ。サーバーで始まった更新は取り消せない
- Route Handler では `request.signal` を上流の `fetch` に渡す。利用者の切断が伝わるかは実行環境によるので、実際に起動したサーバーへ HTTP で送って確かめる
- Server Component の `fetch` に signal を渡すと、同じ描画の中で重複をまとめる働きがなくなる。何度も呼ぶ関数は `cache()` で包む

**コード例**:
```ts
// Good: 呼び出し側の中断と、5 秒の上限を両方効かせる
export const withTimeout = (ms: number, signal?: AbortSignal | null): AbortSignal =>
  signal ? AbortSignal.any([signal, AbortSignal.timeout(ms)]) : AbortSignal.timeout(ms);

export async function fetchUser(id: string, signal?: AbortSignal): Promise<User> {
  const res = await send(`/api/users/${encodeURIComponent(id)}`, { signal: withTimeout(5_000, signal) });
  return userSchema.parse(await res.json());
}

// Good: キャッシュライブラリが渡す signal をそのまま使う
export const userQuery = (id: string) =>
  queryOptions({ queryKey: userKeys.detail(id), queryFn: ({ signal }) => fetchUser(id, signal) });
```

```ts
// Good: app/api/data/route.ts — 利用者が切断したら、上流も止める
export async function GET(request: Request) {
  const res = await fetch('https://api.example.com/data', {
    signal: withTimeout(5_000, request.signal),
  });
  if (!res.ok) return Response.json({ error: 'upstream_error' }, { status: 502 });
  return Response.json(await res.json());
}
```

```ts
// Bad: 上限がなく、不要になっても止められない
const res = await fetch(`/api/users/${id}`);
```

`send` は [`error-handling.md`](./error-handling.md) #2 の関数。React のコンポーネントから取得する方法の選び方は [`react/hooks.md`](../react/hooks.md) #1 を参照。

**出典**:
- [AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) (MDN、`timeout()` と `any()`) ※2026-12-31 確認
- [Next.js: fetch](https://nextjs.org/docs/app/api-reference/functions/fetch) (Next.js公式、signal を渡すと重複をまとめない) ※2026-12-31 確認
- [Does Stop Reach the Model? Test Cancellation Through a Real Next.js Route](https://dev.to/gde/does-stop-reach-the-model-test-cancellation-through-a-real-nextjs-route-30bg) (dev.to Google Developer Experts、切断の伝わり方を実際のサーバーで確かめる) ※2026-12-06 fetch

**バージョン**: `AbortSignal.timeout()` は Chrome 124+ / Firefox 100+ / Safari 16+、`AbortSignal.any()` は Chrome 116+ / Firefox 124+ / Safari 17.4+。Node.js 20.3+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. API の呼び出しは共通のクライアントにまとめ、アクセストークンはサーバー側だけで付ける

接続先、上限時間、エラーの変換を 1 か所に置く。外部の API のトークンは、サーバーだけで動くクライアントで付け、ブラウザからは自分のサイトの API を Cookie で呼ぶ（[`security/auth-token-storage.md`](../security/auth-token-storage.md) #1）。

**根拠**:
- 呼び出しごとに書くと、`response.ok` の確認や上限時間が漏れる
- ブラウザにトークンを渡すと、XSS で盗まれる
- トークンは、リクエストのたびにログイン中のセッションから取り出す。モジュールの変数に置くと、別のユーザーに使い回される
- トークンを付けるクライアントには、パスだけを渡す。`Request` や、利用者が入力した URL を渡すと、別のホストにトークンを送ることがある
- 401 での更新と再送のまとめ方は [`security/auth-token-storage.md`](../security/auth-token-storage.md) #5、再試行の方針は [`error-handling.md`](./error-handling.md) #3 に従う
- 必要なのが上限時間とエラーの変換だけなら、`fetch` を包む関数（[`error-handling.md`](./error-handling.md) #2）で足りる。ky は、フックや応答の検証もまとめたいときに使う

**コード例**:
```ts
// Good: lib/api.server.ts — サーバー専用。呼び出すたびに、今のユーザーのトークンを取り出す
import 'server-only';
import ky, { isHTTPError } from 'ky';
import { toApiError } from '@/lib/api-error';
import { getAccessToken } from '@/app/_lib/session';

export const api = ky.create({
  prefix: 'https://api.example.com',
  timeout: 5_000,
  retry: 0, // 再試行する層は 1 つに決める
  hooks: {
    beforeRequest: [
      async ({ request }) => {
        request.headers.set('Authorization', `Bearer ${await getAccessToken()}`);
      },
    ],
    beforeError: [
      ({ error }) => (isHTTPError(error) ? toApiError(error.response, error.data) : error),
    ],
  },
});

// Good: json() にスキーマを渡すと、応答も検証される
export const getUser = (id: string) => api.get(`users/${encodeURIComponent(id)}`).json(userSchema);
```

```ts
// Bad: ブラウザでトークンを読み、型だけを付ける
const http = ky.create({
  prefix: process.env.NEXT_PUBLIC_API_BASE_URL,
  headers: { Authorization: `Bearer ${localStorage.getItem('token')}` },
});
const user = await http.get('users/1').json<User>();
```

**出典**:
- [ky README](https://github.com/sindresorhus/ky) (sindresorhus/ky、`prefix`、フック、`json()` での検証) ※2026-12-31 確認

**バージョン**: ky 2.0+（1.x では `prefixUrl` で、フックの引数の形も違う）、Zod 3.24+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. OpenAPI があるなら呼び出しコードを生成し、新しく選ぶなら Orval を使う

型、呼び出し関数、応答の検証を、OpenAPI の定義から生成する。`openapi-typescript` と `openapi-fetch` は更新が終わったので、新しいプロジェクトでは選ばない。

**根拠**:
- 手書きの型は、API が変わっても型エラーにならない
- `openapi-typescript` / `openapi-fetch` は 2026-09 に更新の終了が告知された。生成は TypeScript 7 では動かず、6 を別に入れる必要がある。公開済みの版は使い続けられるので、急いで移行しなくてよい
- `@hey-api/openapi-ts` 0.99.0 も、TypeScript 7 では起動しない
- 生成した型だけでは、実行時の応答は検証されない。Orval は `schemas` の `type: 'zod'` と `runtimeValidation` で、検証も生成する
- Orval の fetch は、既定では 4xx / 5xx を値として返し、パスの値をエンコードしない。`forceSuccessResponse` と `urlEncodeParameters` を有効にする
- Orval が投げるのは、`status` と `info`（失敗の本文）を持つ通常の `Error`。再試行の判断や画面の文言を共通にするなら、受け取った側で `ApiError` に変換する
- `openapi-fetch` の `error` は、本文が空の 404 では `undefined`、本文が `null` の 500 では `null` になる。成否は `response.ok` で判断する

**コード例**:
```ts
// Good: orval.config.ts
import { defineConfig } from 'orval';

export default defineConfig({
  api: {
    input: './openapi.yaml',
    output: {
      clean: true,
      target: './src/gen/api.ts',
      schemas: { path: './src/gen/model', type: 'zod' },
      client: 'fetch',
      baseUrl: '/api',
      urlEncodeParameters: true,
      override: {
        fetch: {
          runtimeValidation: true, // 応答を Zod で検証する
          forceSuccessResponse: true, // 4xx / 5xx で throw する
          includeHttpResponseReturnType: false, // 本文だけを返す
        },
      },
    },
  },
});
```

```ts
// Good: 既存の openapi-fetch を使い続ける場合は、response.ok で判断して throw する
export async function getUser(id: string): Promise<User> {
  const { data, error, response } = await client.GET('/users/{id}', { params: { path: { id } } });
  if (!response.ok) throw toApiError(response, error); // error-handling.md #1
  return userSchema.parse(data);
}
```

```ts
// Bad: 本文が空の 404 で error が undefined になり、成功として扱われる
const { data, error } = await client.GET('/users/{id}', { params: { path: { id } } });
if (error) throw new Error('取得に失敗しました');
return data;
```

生成したファイルの管理と CI での確認は [`type-safety.md`](./type-safety.md) #3 を参照。

**出典**:
- [openapi-typescript in maintenance mode](https://github.com/openapi-ts/openapi-typescript/issues/2874) (公式リポジトリ、更新の終了) ※2026-12-31 確認
- [openapi-typescript doesn't work with Typescript 7](https://github.com/openapi-ts/openapi-typescript/issues/2841) (公式リポジトリ) ※2026-12-31 確認
- [Orval: Fetch](https://orval.dev/docs/guides/fetch) (Orval公式、fetch クライアントの生成) ※2026-12-31 確認
- [Orval: Output configuration](https://orval.dev/docs/reference/configuration/output) (Orval公式、`runtimeValidation`、`forceSuccessResponse`、`urlEncodeParameters` の既定値) ※2026-12-31 確認

**バージョン**: Orval 8+（Node.js 22.19+）、openapi-fetch 0.17
**確信度**: 高
**最終更新**: 2026-12-31

---
