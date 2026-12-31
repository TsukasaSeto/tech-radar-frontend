# セルフホストのベストプラクティス

> 複数のサーバーで Server Actions の鍵をそろえる方法は [`server-actions.md`](./server-actions.md) #7、キャッシュの保存先は [`caching.md`](./caching.md) #11 を参照。

## ルール

### 1. ロードバランサーの背後では、Next.js の keep-alive をロードバランサーより長くする

Node.js が先に接続を閉じると、ロードバランサーが閉じかけの接続に次のリクエストを送り、502 になる。アプリには届かないので、ログには何も残らない。

| 起動方法 | 設定 |
|---|---|
| `next start` | `--keepAliveTimeout`（ミリ秒） |
| `output: 'standalone'` の `server.js` | 環境変数 `KEEP_ALIVE_TIMEOUT`（ミリ秒） |

**根拠**:
- Node.js の既定の長さは短く、版によっても変わる。ロードバランサーの値と比べて、明示的に決める
- `KEEP_ALIVE_TIMEOUT` は公式ドキュメントに書かれていない。更新で消えたことに気づけるよう、生成物に残っているかを CI で調べる
- 片方だけ変えると再発する。両方の値を、Terraform などの 1 つの変数から作る

**コード例**:
```dockerfile
# Good: ALB の idle_timeout が 60 秒なら、それより長くする
ENV KEEP_ALIVE_TIMEOUT=65000
CMD ["node", "server.js"]

# next start の場合
# CMD ["npx", "next", "start", "--keepAliveTimeout", "65000"]
```

```bash
# next build の後に実行する。モノレポでは server.js の場所を合わせる
grep -q 'process.env.KEEP_ALIVE_TIMEOUT' .next/standalone/server.js || exit 1
```

ロードバランサーが返した 502 だけが増え、アプリのログにエラーが無ければ、この設定を疑う。

**出典**:
- [next CLI](https://nextjs.org/docs/app/api-reference/cli/next) (Next.js公式、下流のプロキシより長くする) ※2026-12-29 確認
- [`build/utils.ts`](https://github.com/vercel/next.js/blob/v16.5.3/packages/next/src/build/utils.ts) (Next.js v16.5.3 のソース、`KEEP_ALIVE_TIMEOUT`) ※2026-12-29 確認
- [ALB の裏の Next.js で静的ファイルがたまに 502 になった](https://qiita.com/hasegawa--2025/items/50b9e58aca3ef6517e11) (Qiita hasegawa--2025、見分け方・standalone での設定・値のずれの CI 検査) ※2026-12-24に実際にfetch成功

**バージョン**: Next.js 15+（セルフホスト）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 大きなアップロードと長い処理は、`rewrites` で中継せずに済む形を先に考える

`rewrites` で外部の API に中継すると、既定では、本文は 10MB まで、応答は 30 秒までしか扱えない。中継先の上限を上げても直らない。

| 用途 | 先に考える形 | 中継を続ける場合の設定 |
|---|---|---|
| 大きなファイル | 署名付き URL で、ストレージへ直接送る | `experimental.proxyClientMaxBodySize` |
| 長い処理 | 202 を返し、進み具合を問い合わせる | `experimental.proxyTimeout` |

**根拠**:
- 上限を超えた本文は途中で切られたまま、元の長さのヘッダーで中継先に届く。中継先は残りを待ち続ける。応答待ちの時間だけを延ばしても、失敗が遅くなるだけになる
- 上限までの本文は、リクエストごとにメモリに載る。上げるほど、同時に送られたときのメモリが増える
- どちらも実験的な設定なので、更新のたびに確かめる

**コード例**:
```ts
// next.config.ts — 中継を続ける場合
const nextConfig: NextConfig = {
  experimental: {
    proxyClientMaxBodySize: '60mb', // 中継先の上限に、少し余裕を足す
    proxyTimeout: 120_000,
  },
  async rewrites() {
    return [{ source: '/api/:path*', destination: 'http://127.0.0.1:8000/api/:path*' }];
  },
};

// Bad: 念のため大きくする（同時に送られた分だけメモリを使う）
// experimental: { proxyClientMaxBodySize: '10gb' }
```

確かめるときは、API に直接ではなく、Next.js を通して 10MB を超えるファイルを送る。

**出典**:
- [proxyClientMaxBodySize](https://nextjs.org/docs/app/api-reference/config/next-config-js/proxyClientMaxBodySize) (Next.js公式、既定は 10MB、超えた分は切られる) ※2026-12-29 確認
- [`body-streams.ts`](https://github.com/vercel/next.js/blob/v16.5.3/packages/next/src/server/body-streams.ts) ※2026-12-27に実際にfetch成功
- [Next.js の rewrites 経由で、10MB を超えるアップロードが 500 になるときの直し方](https://qiita.com/akivajp/items/1ecc3552599fa7102218) (Qiita akivajp、境目・待ち時間・メモリの実測と切り分け) ※2026-12-27に実際にfetch成功

**バージョン**: Next.js 16+（15 では `middlewareClientMaxBodySize`）
**確信度**: 中（既定値は公式とソースで確認。`rewrites` で失敗する動きは 1 記事の検証）
**最終更新**: 2026-12-29

---

### 3. リクエストごとに作った `FirebaseServerApp` は、`after()` で `deleteApp()` を呼んで解放する

`initializeServerApp()` で作ったアプリは、SDK の中に残る。常駐するサーバーでは、解放しないとメモリが増え続ける。作る場所と解放する場所を、同じ関数にまとめる。

**根拠**:
- SDK は、作った回数を数えている。1 回作るごとに 1 回 `deleteApp()` を呼べば、並行するリクエストが使っている間は消えない
- ID トークンが変わると別のアプリになるので、同じ利用者でも増えていく
- `releaseOnDeref` を渡して自動で解放させる方法もある。明示的な `deleteApp()` と混ぜない
- `after()` は、エラーや `redirect()` の後も実行される。プロセスが止まったときは実行されない

**コード例**:
```ts
import { deleteApp, initializeServerApp } from 'firebase/app';
import { cookies } from 'next/headers';
import { after } from 'next/server';

// Good: 作るのと同時に、解放を予約する
export async function getServerApp() {
  const authIdToken = (await cookies()).get('session')?.value;
  const app = initializeServerApp(firebaseConfig, authIdToken ? { authIdToken } : {});
  after(() => deleteApp(app));
  return app;
}

// Bad: 作ったまま返す
// return initializeServerApp(firebaseConfig, { authIdToken });
```

応答の後に Firestore を使う処理（ほかの `after()` や、待っていない書き込み）があると、解放済みでエラーになりうる。

**出典**:
- [firebase-js-sdk `public-types.ts`](https://github.com/firebase/firebase-js-sdk/blob/main/packages/app/src/public-types.ts) ※2026-12-28に実際にfetch成功
- [after](https://nextjs.org/docs/app/api-reference/functions/after) (Next.js公式、実行される条件) ※2026-12-29 確認
- [Next.js と Firebase でメモリリーク：FirebaseServerApp は after() で解放する](https://zenn.dev/xf6adbfh/articles/nextjs-firebase-server-app-memory-leak) (Zenn shindex、本番での計測・対策の前後比較・`releaseOnDeref` が効かなかった事例) ※2026-12-28に実際にfetch成功

**バージョン**: Next.js 15.1+、Firebase JS SDK 11+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. `/_next/static` の `immutable` が、404 の応答に付いていないことを確かめる

ハッシュの付いたファイルに長いキャッシュを付ける設定は、配信元によっては、存在しないファイルの 404 にも付く。公開の直後に 404 を受け取ったブラウザは、その 404 を保存し、再読み込みしても直らない。

**根拠**:
- `next start` の応答ではなく、CDN や静的ホスティングで、パスだけを条件にヘッダーを付けている場合に起きる
- 新しい版は、すべての拠点に同時には届かない。新しい HTML を受け取った人の JavaScript の要求が、古い版の拠点に届いて 404 になることがある（Cloudflare）
- 手元の Chromium 159 では、`immutable` の付いた 404 は、再読み込みしても要求が送られなかった。`no-store` の 404 は、次の読み込みで直った
- 応答のコードで分けられるなら、成功にだけ `immutable` を付け、404 は `no-store` にする。分けられないなら、先に新旧両方のファイルを配り、次の公開で HTML を切り替える

**コード例**:
```bash
# Good: 公開の後に、存在しないファイルの応答を調べる
headers=$(curl -sSI "$SITE_URL/_next/static/does-not-exist.js") || exit 1
if printf '%s\n' "$headers" | grep -i '^cache-control:' | grep -qi immutable; then
  echo '404 に immutable が付いている' >&2
  exit 1
fi
```

```text
# Bad: パスだけで決まる指定（_headers など）を、404 の応答を見ずに公開する
/_next/static/*
  Cache-Control: public, max-age=31536000, immutable
```

**出典**:
- [Version skew and static assets](https://developers.cloudflare.com/workers/versions-and-deployments/version-skew/) (Cloudflare 公式、公開の途中の食い違いと 2 段階の公開) ※2026-12-31 確認
- [immutable が付いた 404 で画面が直らなくなった](https://zenn.dev/koenigwolf/articles/immutable-404-stuck-in-chrome) (再現の手順とブラウザごとの結果) ※2026-12-31 確認

**バージョン**: Next.js の静的ファイルを CDN や静的ホスティングから配る構成
**確信度**: 中
**最終更新**: 2026-12-31
