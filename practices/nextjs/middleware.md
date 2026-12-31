# Next.js Proxy（旧 Middleware）のベストプラクティス

> nonce 付きの CSP は [`security/csp.md`](../security/csp.md) #3、`next-intl` によるロケールの振り分けは [`i18n/app-router-i18n.md`](../i18n/app-router-i18n.md) #3、Next.js のセキュリティ更新は [`security/dependency-security.md`](../security/dependency-security.md) #7 を参照。

## ルール

### 1. Proxy は早めの振り分けに使い、認可は page・Server Action・DAL で行う

Proxy では、Cookie の有無だけを見てログイン画面へ送る。セッションが有効か、そのデータを見てよいかは、データに近い場所で毎回確かめる。

**根拠**:
- Next.js は Proxy を認可の境界とみなしていない。2026 年 12 月から、Proxy を回避できる不具合は脆弱性ではなく通常のバグとして扱われる
- Server Action は、使われているページへの POST として届く。matcher から外れたパスでは、Proxy を通らない
- Proxy が付けたヘッダー（`x-user-id` など）を下流で信用しない。Proxy を通らない経路では、利用者が同じヘッダーを送れる。署名を検証しない `decodeJwt()` の結果や、hidden フィールドの ID も同じ
- Proxy は先読みでも動く。DB への問い合わせを置くと、すべての遷移が遅くなる
- 判定がずれるとリダイレクトが往復し続ける。Cookie はあるがセッションは切れている状態で、Proxy が `/login` から `/dashboard` へ、ページが `/dashboard` から `/login` へ送る形が典型。ログイン済みの人を `/login` から移す処理は、セッションを検証できるページに置く
- クエリの値で確認を省くかどうかを決めない。必要なら `get()` ではなく `getAll()` ですべての値を見る。`?mode=public&mode=private` のように重ねると、`get()` は最初の値しか返さない

**コード例**:
```ts
// proxy.ts
import { NextResponse, type NextRequest } from 'next/server';

export function proxy(request: NextRequest) {
  if (request.cookies.has('session')) return NextResponse.next(); // 有無だけを見る
  const url = new URL('/login', request.url);
  url.searchParams.set('from', request.nextUrl.pathname);
  return NextResponse.redirect(url);
}

// Good: セグメント単位で一致する（/dashboard-old には一致しない）
export const config = { matcher: ['/dashboard/:path*'] };

// Bad: 前方一致で広がる
// if (pathname.startsWith('/dashboard')) { ... }
```

各層の分担とコード例は [`architecture/data-access-layer.md`](../architecture/data-access-layer.md) #2 を参照。

**出典**:
- [proxy.js](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) (Next.js公式、matcher と Server Function の関係) ※2026-12-29 確認
- [December 2026 Security Release](https://nextjs.org/blog/december-2026-security-release) (Next.js 公式ブログ、Proxy バイパスを脆弱性として分類しない方針と、重複クエリパラメータによる Proxy 認可バイパス) ※2026-12-16 fetch
- [Next.js 16で無限リダイレクト｜認証チェック二重化の罠](https://zenn.dev/miyoki_labs/articles/optimistic-vs-strict-auth-redirect-loop) (Zenn、楽観的チェックと厳密チェックの不一致による無限リダイレクトの実例) ※2026-08-11に実際にfetch成功
- [Proxy はトークンを検証した。ハンドラーはヘッダーを信じた: 検証済みの身元がユーザー入力に戻る 3 つの経路](https://qiita.com/manhnv/items/79483b5815ad8c948a8d) (Qiita manhnv、ヘッダー・デコードだけのトークン・hidden フィールドの 3 経路と修正例) ※2026-12-22に実際にfetch成功
- [URLSearchParams: get()](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/get) (MDN、最初の値だけを返す) ※2026-12-31 確認

**バージョン**: Next.js 16+（v15 以前は `middleware.ts`）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. Vercel で Proxy が本文を読まないなら、`skipMiddlewareRequestBody` で転送を止める

既定では、リクエストの本文が Proxy にも送られる。Cookie やヘッダーしか見ないなら、`vercel.json` で止める。Functions や rewrite 先には、これまでどおり届く。

**根拠**:
- 転送量が減り、大きな本文を持つリクエストの応答が速くなりうる
- Proxy の中で `request.json()` や `request.formData()` を呼んでいるなら、有効にしない
- 大きな本文を受け取る設定（`VERCEL_SUPPORT_LARGE_REQUEST_BODY=1`。最大 20MiB、Public Beta）を有効にすると、この設定に関係なく、プロジェクト全体で Proxy に本文が届かなくなる
- 設定は再デプロイの後に反映される

**コード例**:
```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "skipMiddlewareRequestBody": true
}
```

**出典**:
- [Skip sending request bodies to Routing Middleware](https://vercel.com/changelog/skip-sending-request-bodies-to-routing-middleware) (Vercel Changelog 2026-10-08) ※2026-10-08 fetch
- [Vercel Functions now support request bodies up to 20MiB](https://vercel.com/changelog/vercel-functions-now-support-request-bodies-up-to-20mib) (Vercel Changelog 2026-11-20、大きなボディを有効にすると Middleware にボディが届かない・Edge は 4.5MB 上限のままで、20MiB に載せる手段として `runtime: 'nodejs'` か Next.js の `proxy.ts` を挙げる) ※2026-11-20に実際にfetch成功（Edge と `proxy.ts` の記述は 2026-11-22 確認）

**バージョン**: Vercel（セルフホストには効かない）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. Proxy の対象パスと遷移先は単体テストで固定し、`proxy.ts` への移行後も同じ期待値で通す

`middleware.ts` は非推奨で、Next.js 16 からは `proxy.ts` を使う。移行の前に、どの URL で動き、どこへ送るかをテストで固定する。

**根拠**:
- `proxy.ts` は Node.js で動き、`runtime` を書くとエラーになる。Edge が必要なら `middleware.ts` を残す
- matcher の誤りは、エラーではなく「素通りする」形で現れる。動く URL と動かない URL の両方を書く
- 16.5.3 でも、テスト用の関数の名前は `unstable_doesMiddlewareMatch` のまま。`unstable_doesProxyMatch` は存在しない

**コード例**:
```ts
// proxy.test.ts（Vitest）
import { NextRequest } from 'next/server';
import { getRedirectUrl, unstable_doesMiddlewareMatch } from 'next/experimental/testing/server';
import { expect, test } from 'vitest';
import { config, proxy } from './proxy'; // 移行前は './middleware' から読む

test.each([
  ['/dashboard', true],
  ['/dashboard/settings', true],
  ['/dashboard-old', false],
  ['/_next/static/chunk.js', false],
])('%s で動くか: %s', (url, expected) => {
  expect(unstable_doesMiddlewareMatch({ config, url })).toBe(expected);
});

test('Cookie が無ければログイン画面へ送る', () => {
  const response = proxy(new NextRequest('https://example.com/dashboard'));
  expect(getRedirectUrl(response)).toBe('https://example.com/login?from=%2Fdashboard');
});
```

```bash
npx @next/codemod@latest middleware-to-proxy .
```

**アンチパターン**:
- 移行後の動きに合わせて期待値を書き換える

**出典**:
- [proxy.js](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) (Next.js公式、ランタイム、単体テスト、codemod) ※2026-12-29 確認
- [なぜNext.js 16のproxy移行では、ドキュメントでなく型定義で名前を確かめるのか](https://qiita.com/YujiNaramoto/items/b809ca57c12eae0105cc) (Qiita、16.4.2 での関数名の食い違いと `runtime` 行の消失の報告) ※2026-11-24 fetch

**バージョン**: Next.js 16+（テスト用の関数は 15.1+）
**確信度**: 高
**最終更新**: 2026-12-29

---
