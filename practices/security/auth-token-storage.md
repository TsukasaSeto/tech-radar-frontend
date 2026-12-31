# 認証トークン管理のベストプラクティス

> Server Action の認証と認可は [`nextjs/server-actions.md`](../nextjs/server-actions.md) #4、データごとの認可は [`architecture/data-access-layer.md`](../architecture/data-access-layer.md) #2 を参照。

## ルール

### 1. トークンはブラウザの JavaScript に渡さず、サーバー側に置いて HttpOnly のセッション Cookie だけを使う

API のトークンはサーバー（BFF）が持ち、ブラウザには JavaScript から読めないセッション Cookie を渡す。`localStorage` と `sessionStorage` には置かない。

| 構成 | トークンの置き場所 |
|---|---|
| サーバーを持つ Web アプリ | サーバー側。ブラウザにはセッション Cookie だけを渡す |
| サーバーを持たない SPA | メモリだけ。短命にする。認可サーバーが対応していれば #4 も使う |

**根拠**:
- `localStorage` は、同じオリジンで動くすべてのスクリプトから読める。XSS や侵害された外部スクリプトから、トークンが持ち出される
- HttpOnly でも、XSS が起きている間は本人として API を呼ばれる。XSS の対策は別に要る
- Auth.js の `session()` コールバックで返した値は、`/api/auth/session` からブラウザに届く。上流の API のトークンを入れない
- Cookie の `Domain` は省く。指定すると、管理の違うサブドメインにも送られる。`Path` で分けても、アクセス制御にはならない
- ログイン中の表示に使う名前などは、DAL で必要な項目だけに絞って渡す（[`architecture/data-access-layer.md`](../architecture/data-access-layer.md) #3）。ブラウザ側の値は書き換えられるので、認可には使わない
- ブラウザの WebSocket には、独自のヘッダーを付けられない。同じサイトなら Cookie と `Origin` の検査で、別のサイトなら接続後の最初のメッセージで認証する。URL にトークンを入れるとログに残る
- `Domain` を省いても、別のサブドメインが `Domain=example.com` で同じ名前の Cookie を置くと、両方が届く。`__Host-` で始まる名前なら、ブラウザがその Cookie を拒否する
- ログインに成功したら、セッション ID を作り直す。ログイン前の ID を引き継ぐと、先に仕込まれた ID でログイン状態になる
- `SameSite` は省かずに書く。省いた場合の `Lax` は緩く、発行から 2 分以内なら、別のサイトからの POST にも送られる

**コード例**:
```ts
// app/_lib/session-cookie.ts — Route Handler か Server Action から呼ぶ
import 'server-only';
import { cookies } from 'next/headers';

export async function setSessionCookie(token: string, expires: Date) {
  // Good: __Host- を付けると、Secure・Path=/・Domain なしをブラウザが強制する
  (await cookies()).set('__Host-session', token, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    path: '/',
    expires,
  });
}

// Bad: どのスクリプトからも読める
// localStorage.setItem('access_token', token);
```

**アンチパターン**:
- サブドメイン間のログインの共有のために、`Domain=example.com` の Cookie を配る（信頼の範囲が違うなら、認証サーバーを介した SSO にする）

**出典**:
- [OWASP: Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) (OWASP)
- [Token Storage](https://auth0.com/docs/secure/security-guidance/data-security/token-storage) (Auth0公式、サーバーを持たない SPA ではメモリに置く) ※2026-12-29 確認
- [Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) (MDN、`__Host-` と `Domain` の範囲) ※2026-12-29 確認
- [WebSocket Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html) (OWASP、ブラウザからの認証方法) ※2026-12-29 確認
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) (`__Host-` の条件と、`SameSite` を省いたときの動き) ※2026-12-31 確認
- [Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) (OWASP、ログイン時の ID の作り直し) ※2026-12-31 確認

**バージョン**: 全モダンブラウザ（コード例は Next.js 15+）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. ブラウザで動くクライアントのリフレッシュトークンは使い捨てにし、再利用されたら系列ごと失効させる

使うたびに新しいものへ替える（rotation）。使用済みのものが届いたら、盗まれたとみなして、同じログインから続く系列をすべて無効にする。

**根拠**:
- RFC 9700 は、サーバー側の秘密を持たないクライアント（public client）に、rotation か、鍵への結び付け（#4）を必須としている
- 使用済みにする更新と、次のトークンの発行は、1 つのトランザクションで行う。別々だと、同時に届いた 2 つのリクエストが両方通る
- 失効するのはリフレッシュトークンだけ。サーバーで失効を確かめない限り、発行済みのアクセストークンは期限まで使える。短命にしておく
- 正規の画面が同時に更新しても「再利用」に見える。クライアント側で 1 回にまとめる（#5）
- 使うたびに期限を延ばすだけだと、ログインが終わらない。系列全体の期限も決める

**コード例**:
```ts
// 認証ライブラリや認可サーバーに rotation があれば、それを使う。自作する場合の中心部分
export async function rotate(presented: string) {
  const next = randomBytes(32).toString('base64url');
  const outcome = await db.$transaction(async (tx) => {
    const current = await tx.refreshToken.findUnique({ where: { hash: hashToken(presented) } });
    if (!current || current.familyExpiresAt <= new Date()) return 'invalid';

    // Good: 未使用のときだけ使用済みにする。同時に届いても 1 件しか通らない
    const { count } = await tx.refreshToken.updateMany({
      where: { id: current.id, usedAt: null },
      data: { usedAt: new Date() },
    });
    if (count === 0) {
      await tx.refreshToken.deleteMany({ where: { familyId: current.familyId } });
      return 'reused';
    }
    await tx.refreshToken.create({
      data: { hash: hashToken(next), familyId: current.familyId, familyExpiresAt: current.familyExpiresAt },
    });
    return 'rotated';
  });
  return outcome === 'rotated' ? { ok: true as const, refreshToken: next } : { ok: false as const, reason: outcome };
}

// Bad: 使用済みかどうかを読んでから、別のクエリで更新する
```

DB にはトークンそのものではなく、ハッシュを保存する。

**出典**:
- [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14.2) (IETF、§2.2.2 と §4.14.2) ※2026-12-29 確認
- [Auth0: Refresh Token Rotation](https://auth0.com/docs/secure/tokens/refresh-tokens/refresh-token-rotation) (Auth0、Dashboard での有効化と automatic reuse detection) ※2026-10-25 確認

**バージョン**: OAuth 2.0（RFC 9700）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. Cookie 認証の変更系リクエストは `Sec-Fetch-Site` で同じオリジンからだけに絞り、無ければ `Origin` を調べる

`SameSite=Lax` だけでは、兄弟サブドメインからのリクエストや、GET での変更を防げない。Route Handler の変更系の処理では、送信元も調べる。

| 条件 | 対策 |
|---|---|
| Server Actions | Next.js が `Origin` とホストを比べる。Action の中の認証と認可は別に要る |
| Route Handler で、対象が今のブラウザだけ | `Sec-Fetch-Site` を調べ、無ければ `Origin` を調べる |
| 古いブラウザや、`same-site` からの送信も受ける | 上に加えて、セッションに結び付けた署名付きトークンを使う |

**根拠**:
- OWASP は、対象が今のブラウザだけなら、Fetch Metadata と代替手段の組み合わせを CSRF 対策の中心にしてよいとしている。`SameSite` は追加の守りと位置づけている
- `same-site` には、管理の違うサブドメインも含まれる。信頼できると決めたとき以外は拒否する
- CSRF 対策は、本人のブラウザが送らされたリクエストを止めるだけ。`curl` などからの直接の呼び出しは止めないので、認証と認可は省けない
- GET・HEAD では状態を変えない。`Lax` の Cookie は、外部のリンクからの移動でも送られる

**コード例**:
```ts
// app/_lib/csrf.ts
import 'server-only';

export function isSameOrigin(request: Request): boolean {
  const site = request.headers.get('sec-fetch-site');
  if (site) return site === 'same-origin';
  // Good: ヘッダーが無いことを、安全とみなさない
  return request.headers.get('origin') === process.env.APP_ORIGIN;
}
```

```ts
// app/api/posts/route.ts
export async function POST(request: Request) {
  if (!isSameOrigin(request)) return new Response('Forbidden', { status: 403 });
  const session = await verifySession(); // CSRF とは別に認証する
  if (!session) return new Response('Unauthorized', { status: 401 });
  const input = CreatePost.parse(await request.json());
  return Response.json(await createPost(session.userId, input), { status: 201 });
}

// Bad: Cookie が SameSite=Lax だから、と何も調べない
```

トークンを使う場合は、リフレッシュで変わる値ではなく、ログインの間変わらないセッション ID に結び付ける。

**出典**:
- [Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) (OWASP、Fetch Metadata と代替手段、`same-site` の扱い) ※2026-12-29 確認
- [Sec-Fetch-Site](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Sec-Fetch-Site) (MDN、Baseline Widely available。別サイトからのリクエストでは `cross-site` になり、サーバーが受け入れるか拒否するかを選べる) ※2026-12-16に実際にfetch成功
- [Data Security](https://nextjs.org/docs/app/guides/data-security) (Next.js公式、Server Actions の Origin の比較) ※2026-12-29 確認

**バージョン**: 全モダンブラウザ（`Sec-Fetch-Site` は 2023 年 3 月以降）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. SPA が API を直接呼ぶ構成では、対応したサーバーと DPoP を使い、トークンだけ盗まれても使えないようにする

DPoP は、リクエストごとに秘密鍵の署名を付け、トークンをその鍵に結び付ける仕組み。サーバーを置けるなら #1 の構成を選ぶ。

**根拠**:
- 効くのは、認可サーバーがトークンを鍵に結び付け、API 側が毎回署名を検証するときだけ。ブラウザ側だけで署名しても意味がない
- 鍵は Web Crypto の `extractable: false` で作る。中身を取り出せない `CryptoKey` のまま、IndexedDB に保存できる
- XSS が起きている間は、攻撃者もページの中でその鍵を使える。XSS の対策の代わりにはならない
- リクエストのヘッダーに付ける仕組みなので、ブラウザの WebSocket には使えない（#1）
- 署名の組み立て、`nonce` の要求への応答、鍵の保存を自作すると漏れやすい。対応した OAuth のライブラリに任せる

**コード例**:
```ts
// Good: 秘密鍵を取り出せない形で作る
const keyPair = await crypto.subtle.generateKey(
  { name: 'ECDSA', namedCurve: 'P-256' },
  false, // extractable
  ['sign', 'verify'],
);

// Bad: 取り出せる鍵を文字列にして保存する
// const pair = await crypto.subtle.generateKey(algorithm, true, ['sign', 'verify']);
// localStorage.setItem('key', JSON.stringify(await crypto.subtle.exportKey('jwk', pair.privateKey)));
```

**出典**:
- [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://datatracker.ietf.org/doc/html/rfc9449) (IETF、§4.2 `typ`・`htu`・`ath`、§7.1 DPoP スキーム、§11.4 Untrusted Code in the Client Context) ※2026-10-25 確認
- [MDN: SubtleCrypto.generateKey()](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/generateKey) (MDN Web Docs)

**バージョン**: OAuth 2.0 DPoP（RFC 9449）、全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. トークンの更新は、タブの中では 1 つの Promise に、タブの間では Web Locks でまとめる

複数のリクエストが同時に 401 を受けると、更新が何度も走る。使い捨てのリフレッシュトークン（#2）では、2 回目が盗用とみなされ、ログアウトさせられる。

**根拠**:
- タブごとに JavaScript の環境が違うので、Promise はタブをまたいで共有できない。`navigator.locks` で、同じオリジンのタブの間の順番を決める
- 更新が終わった後に、古いトークンで送ったリクエストの 401 が届くことがある。送信したときの「世代」と比べれば、余分な更新を防げる
- 世代は、更新の応答で、サーバーがトークンと一緒に Cookie に入れる。`localStorage` に書くと、別のタブに届く前に読まれ、更新が重なることがある
- トークンそのものは、`localStorage` や BroadcastChannel に流さない
- 再送は 1 回だけ。本文を読み終えた `Request` は送り直せないので、作り直す。変更系の再送の可否は [`api-client/error-handling.md`](../api-client/error-handling.md) #3 に従う

**コード例**:
```ts
// トークンは HttpOnly Cookie にある前提。/api/auth/refresh は、新しいトークンと一緒に、
// 更新のたびに変わる auth-generation を、JavaScript から読める Cookie で返す（秘密の値は入れない）
const generation = () => document.cookie.match(/(?:^|; )auth-generation=([^;]*)/)?.[1] ?? '';
let refreshing: Promise<void> | null = null;

function refresh(seen: string): Promise<void> {
  refreshing ??= navigator.locks
    .request('auth-refresh', async () => {
      if (generation() !== seen) return; // Good: 待っている間に、ほかのタブが更新した
      const res = await fetch('/api/auth/refresh', { method: 'POST' });
      if (!res.ok) throw new Error('refresh failed');
    })
    .finally(() => {
      refreshing = null;
    });
  return refreshing;
}

// send は毎回リクエストを作り直す関数
export async function withRefresh(send: () => Promise<Response>): Promise<Response> {
  const seen = generation();
  const res = await send();
  if (res.status !== 401) return res;
  if (generation() === seen) await refresh(seen);
  return send();
}

// Bad: 401 を受けたリクエストが、それぞれ /api/auth/refresh を呼ぶ
```

トークンを各タブのメモリに持つ SPA では、ほかのタブの更新が共有されない。この形はそのまま使えないので、認証ライブラリの機能を使う。

**出典**:
- [Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API) (MDN、同じオリジンの中で働く) ※2026-12-29 確認
- [トークン更新の競合を防ぐ：single-flightと世代番号による遅延401対策](https://zenn.dev/itakuradev/articles/token-refresh-single-flight-generation) (Zenn、同一タブ内の競合対策) ※2026-07-25に実際にfetch成功
- [The Multiple Browser Tab Token Trap: Synchronizing JWT Refresh Across Browser Tabs](https://dev.to/nileshcodehub/the-multiple-browser-tab-token-trap-synchronizing-jwt-refresh-across-browser-tabs-45f6) (dev.to、複数タブ間の競合対策) ※2026-07-25に実際にfetch成功

**バージョン**: Web Locks API に対応したブラウザ（Safari 15.4+）
**確信度**: 中（Web Locks の動作は公式。組み合わせ方は 2 記事による）
**最終更新**: 2026-12-29

---

### 6. ログインの管理には、すぐ失効できるサーバー側のセッションを先に検討し、JWT には読まれてよい値だけを入れる

署名付きの JWT は改ざんを防ぐだけで、中身は誰でも読める。ログアウトや権限の変更をすぐ反映するには、結局サーバー側の状態が要る。

**根拠**:
- OWASP は、一般的な Web アプリには、推測できないランダムな ID を使うサーバー側のセッションを勧めている
- 個人情報や内部の値は、JWT に入れない
- JWT を失効させる一覧を作るなら、署名を検証した後の `iss` と `jti` の組をキーにする。トークンの文字列やそのハッシュは、同じ内容のまま別の文字列にできることがあり、すり抜けられる
- `jti` は必須の項目ではない。発行側が一意な値を付けていることを確かめる。一覧には、トークンの期限まで残す

**コード例**:
```ts
import { createRemoteJWKSet, jwtVerify } from 'jose';

const issuer = 'https://issuer.example.com';
const jwks = createRemoteJWKSet(new URL(`${issuer}/.well-known/jwks.json`));

export async function revoke(jwt: string) {
  const { payload } = await jwtVerify(jwt, jwks, {
    issuer,
    audience: 'https://api.example.com',
    requiredClaims: ['jti', 'exp'],
  });
  // Good: 検証した項目をキーにし、トークンの期限まで残す
  await denylist.add(JSON.stringify([payload.iss, payload.jti]), { expiresAt: payload.exp });
}

// Bad: 文字列のハッシュをキーにする
// await denylist.add(sha256(jwt));
```

**出典**:
- [JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html) (OWASP、セッションの選び方、失効の一覧、中身の秘匿) ※2026-12-29 確認

**バージョン**: JWT（RFC 7519）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. OAuth / OIDC のログインは Authorization Code + PKCE で行い、`state` と `code_verifier` を開始したブラウザに結び付ける

実装は、認証ライブラリに任せる。設定やライブラリを選ぶときに、次の条件を満たすかを確かめる。

| 項目 | 条件 |
|---|---|
| 方式 | `response_type=code`。`token`（Implicit）は使わない |
| PKCE | `S256`。`plain` にしない |
| `state` | ログインごとに作り、戻ってきたときに照合し、1 回で捨てる |
| `redirect_uri` | 登録した値と完全に一致させる。ワイルドカードを使わない |

**根拠**:
- PKCE は、ブラウザだけで動くクライアントでは必須。サーバー側の秘密を持つ場合にも勧められている
- PKCE だけで CSRF を防げるのは、認可サーバーが対応していると確かめたときだけ。それ以外は `state` か OIDC の `nonce` を照合する
- PKCE が守るのは認可コードだけ。受け取ったトークンの扱いは #1 に従う
- プレビュー環境ごとの URL は、[`ci-cd/preview-deploy.md`](../ci-cd/preview-deploy.md) #3 を参照

**コード例**:
```ts
// app/auth/login/route.ts — サーバー側で受け取る構成。Cookie の属性に注意する
const oneTime = {
  httpOnly: true,
  secure: true,
  sameSite: 'lax', // Good: 認可サーバーから戻る移動でも送られる（strict では送られない）
  path: '/',
  maxAge: 600,
} as const;

export async function GET() {
  const { url, state, codeVerifier } = await createAuthorizationRequest(); // OIDC のライブラリを包む関数
  const jar = await cookies();
  jar.set('__Host-oauth-state', state, oneTime);
  jar.set('__Host-oauth-verifier', codeVerifier, oneTime);
  return Response.redirect(url);
}

// Bad: アクセストークンが URL に載る
// url.searchParams.set('response_type', 'token');
```

**出典**:
- [OAuth 2.0 Protocol Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html) (OWASP、PKCE・`state`・`redirect_uri`) ※2026-12-29 確認
- [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) (IETF、OAuth 2.0 のセキュリティの現行の指針) ※2026-12-29 確認

**バージョン**: OAuth 2.0（RFC 9700）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 8. パスワード再設定のリンクは、開いただけでは使用済みにしない

メールのリンクを開く `GET` では、入力フォームを表示するだけにする。トークンは、利用者が送信した `POST` でパスワードの変更が成功したときに使用済みにする。

**根拠**:
- メールの安全確認の機能が、利用者より先にリンクを開くことがある。`GET` で使用済みにすると、本人が開いたときには無効になっている
- トークンの確認、使用済みの記録、パスワードの変更は 1 つのトランザクションで行う。パスワードが条件に合わずに失敗したときは、同じリンクでやり直せるようにする
- トークンは暗号論的に安全な乱数で作り、ハッシュ化して保存し、短い期限を付ける
- 再設定の画面から外のサイトへ、URL のトークンを漏らさない。Server Action で受け取るなら、`Referrer-Policy` は `no-referrer` ではなく `strict-origin` にする（[`nextjs/security-headers.md`](../nextjs/security-headers.md) #2）
- 変更した後は自動でログインさせず、ほかのセッションを失効させる

**コード例**:
```tsx
// Good: app/reset-password/page.tsx — 表示するだけで、トークンの状態は変えない
import { resetPassword } from './actions';

export default async function ResetPasswordPage({ searchParams }: PageProps<'/reset-password'>) {
  const { token } = await searchParams;
  if (typeof token !== 'string') return <p>リンクが正しくありません。</p>;
  return (
    <form action={resetPassword}>
      <input type="hidden" name="token" value={token} />
      <label htmlFor="password">新しいパスワード</label>
      <input id="password" name="password" type="password" autoComplete="new-password" required />
      <button type="submit">変更する</button>
    </form>
  );
}
```

```sql
-- Good: パスワードの変更と同じトランザクションで実行し、1 行も返らなければ変更しない
UPDATE password_reset_tokens
SET used_at = now()
WHERE token_hash = $1 AND used_at IS NULL AND expires_at > now()
RETURNING user_id;
```

```tsx
// Bad: ページを開いただけで使用済みになる
import { consumeResetToken } from '@/lib/reset-token';

export default async function ResetPasswordPage({ searchParams }: PageProps<'/reset-password'>) {
  const { token } = await searchParams;
  const valid = await consumeResetToken(String(token));
  return <p>{valid ? '新しいパスワードを入力してください。' : 'リンクは無効です。'}</p>;
}
```

**出典**:
- [Forgot Password Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Forgot_Password_Cheat_Sheet.md#url-tokens) (OWASP、`GET` と `POST` の役割、トークンの条件) ※2027-01-01 確認
- [Email Templates: Email prefetching](https://supabase.com/docs/guides/auth/auth-email-templates#email-prefetching) (Supabase公式、メールの安全確認がリンクを使い切る例) ※2027-01-01 確認

**バージョン**: 汎用。コード例は Next.js 15.5+
**確信度**: 高
**最終更新**: 2027-01-01

---
