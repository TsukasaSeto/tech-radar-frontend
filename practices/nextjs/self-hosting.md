# セルフホストのベストプラクティス

> **役割分担**: このファイルは Next.js を Vercel 以外（コンテナ・ロードバランサーの背後など）で動かすときの **サーバープロセスの設定と静的アセットの配信** を扱う。
> Server Actions の暗号化キーは [`server-actions.md`](./server-actions.md) #8、リトライ判定などクライアント側の 5xx の扱いは [`api-client/error-handling.md`](../api-client/error-handling.md) を参照。

## ルール

### 1. ロードバランサーの背後では Next.js の `keepAliveTimeout` をロードバランサーのアイドルタイムアウトより長くし、アプリのログに出ない 502 を防ぐ

Node.js 側が先に接続を閉じると、ロードバランサーは閉じかけの接続に次のリクエストを載せてしまい、502 を自分で返す。リクエストはアプリに届かないので、アプリのログには何も残らない。閉じるのが常にロードバランサー側になるよう、Next.js 側を長くする。
`next start` は `--keepAliveTimeout`（ミリ秒）で指定する。`output: 'standalone'` の `server.js` はこのオプションを受け取らず、環境変数 `KEEP_ALIVE_TIMEOUT` を読む。

**根拠**:
- Next.js 公式 docs: AWS ELB / ALB のようなプロキシの背後では、keep-alive のタイムアウトをプロキシ側より長くする必要がある
- Node.js 公式 docs: `server.keepAliveTimeout` の既定は 26 系まで 5 秒で、27 系で 65 秒に変わる。ALB 側を延ばしている構成では、65 秒でも足りない
- `KEEP_ALIVE_TIMEOUT` は Next.js のソース（standalone の `server.js` のひな形）で読まれているが、公式 docs には見当たらない。更新で黙って消えうるので、生成物に残っているかを CI で確かめる
- ALB の `idle_timeout` を 4000 秒にしていた構成で、静的ファイルがたまに 502 になった事例が報告されている。同じ ALB の裏のバックエンドだけが対策済みで、Next.js 側は約 2.5 か月漏れていた

**コード例**:
```dockerfile
# Good: ALB の idle_timeout が 60 秒なら、それより長くする（ミリ秒）
ENV KEEP_ALIVE_TIMEOUT=65000
CMD ["node", "server.js"]

# next start で動かす場合
# CMD ["npx", "next", "start", "--keepAliveTimeout", "65000"]
```

```bash
# CI: next build の後、standalone の server.js がまだ環境変数を読むことを確かめる
# （モノレポでは server.js がサブディレクトリに出力されるので、パスを合わせる）
grep -q 'process.env.KEEP_ALIVE_TIMEOUT' .next/standalone/server.js \
  || { echo "KEEP_ALIVE_TIMEOUT が読まれていない"; exit 1; }
```

```dockerfile
# Bad: 未設定（Node.js 26 系までは 5 秒で Next.js 側が先に閉じる）
CMD ["node", "server.js"]
```

ロードバランサーの値と Next.js の値は、Terraform などの 1 つの変数から導く。片方だけ変えると 502 が再発する。

**切り分け**:
- ロードバランサー発の 502 だけが増え、アプリ発の 5xx は 0 で、アプリのログにエラーが無い → この競合を疑う
- 同じロードバランサーの裏にある Node.js サービスをすべて確認する

**アンチパターン**:
- 502 をクライアントのリトライだけで隠す
- keep-alive を長くした副作用を見込まない（アイドルの接続が残り、デプロイ時のターゲット登録解除が待ち時間いっぱいまで延びたと報告されている）

**出典引用**:
> "it's important to configure Next's underlying HTTP server with keep-alive timeouts that are larger than the downstream proxy's timeouts."
> ([next CLI](https://nextjs.org/docs/app/api-reference/cli/next), セクション "Configuring a timeout for downstream proxies") ※2026-12-24に実際にfetch成功

> "Node.js の方が先に閉じます。ALB がその接続にちょうど次のリクエストを載せた瞬間に Node.js が閉じると、ALB は応答を受け取れず、502 を自分で作って返します。"
> ([ALB の裏の Next.js で静的ファイルがたまに 502 になった](https://qiita.com/hasegawa--2025/items/50b9e58aca3ef6517e11), セクション "何が起きていたか") ※2026-12-24に実際にfetch成功

**出典**:
- [next CLI](https://nextjs.org/docs/app/api-reference/cli/next) (Next.js 公式、`next start --keepAliveTimeout`) ※2026-12-24に実際にfetch成功
- [vercel/next.js `packages/next/src/build/utils.ts`](https://github.com/vercel/next.js/blob/canary/packages/next/src/build/utils.ts) (Next.js のソース、standalone の `server.js` が `KEEP_ALIVE_TIMEOUT` を読む) ※2026-12-24に実際にfetch成功
- [HTTP | Node.js Documentation](https://github.com/nodejs/node/blob/main/doc/api/http.md) (Node.js 公式 docs の原稿、`server.keepAliveTimeout` の既定値の変更) ※2026-12-24に実際にfetch成功
- [ALB の裏の Next.js で静的ファイルがたまに 502 になった](https://qiita.com/hasegawa--2025/items/50b9e58aca3ef6517e11) (Qiita hasegawa--2025、見分け方・standalone での設定・値のずれの CI 検査) ※2026-12-24に実際にfetch成功

**バージョン**: Next.js（`next start` / `output: 'standalone'`）、Node.js
**確信度**: 高（タイムアウトの要件は Next.js 公式。`KEEP_ALIVE_TIMEOUT` はソースで確認した非公開の仕組み）
**最終更新**: 2026-12-24

---

### 2. `rewrites` で別サーバーへ中継するアップロードと長い処理は、本文 10MB・応答 30 秒の既定の上限を前提に設計する

Next.js の `rewrites` で外部の API サーバーへ中継すると、既定では本文が 10MB まで、応答待ちが 30 秒までに制限される。中継先の上限を上げても直らない。
大きなファイルだけ失敗するなら `experimental.proxyClientMaxBodySize`、小さなリクエストでも処理が長いと失敗するなら `experimental.proxyTimeout` を調整する。
どちらも実験的な設定なので、大きなファイルは Next.js を通さず直接アップロードし、数分かかる処理は `202 Accepted` を返して進捗を問い合わせる形を先に検討する。

**根拠**:
- 公式 docs は `proxyClientMaxBodySize` を「proxy を使うときだけ適用され、超えてもリクエストは失敗しない」と説明している。しかし 1 記事の検証（Next.js 16.5.3 と 15.5.31）では、`proxy.ts` が無くても `rewrites` の中継で上限が効き、10MB を 1 バイト超えると 30 秒後に 500 になった
- 16.5.3 のソースでも、本文を複製する処理は `proxy.ts` の有無を見ずに準備され、`rewrites` の中継はその複製を送る。複製は上限で打ち切られ、`proxyTimeout` が未設定なら 30 秒が使われる
- 記事によると、中継先には元の `Content-Length` のまま先頭の約 10MB だけが届く。中継先は残りを待ち続けるので、`proxyTimeout` だけを延ばしても失敗が遅くなるだけだった
- 上限までの本文は Next.js のプロセスのメモリに載る。上限はリクエストごとに適用される（公式）。記事の実測では、100MB を同時に 4 本送るとプロセスのメモリが 104MB から 608MB に増えた

**コード例**:
```ts
// Good: 中継先の上限に少し余裕を足した値にする（Next.js 16）
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  experimental: {
    proxyClientMaxBodySize: '60mb', // 既定 10MB。Next.js 15 では middlewareClientMaxBodySize
    proxyTimeout: 120_000, // ミリ秒。既定 30 秒
  },
  async rewrites() {
    return [{ source: '/api/:path*', destination: 'http://127.0.0.1:8000/api/:path*' }];
  },
};

export default nextConfig;
```

```ts
// Bad: 上限を大きくしすぎる（同時アップロードの分だけメモリを使う）
// experimental: { proxyClientMaxBodySize: '10gb' }
```

**切り分け**:
- 「30 秒後に 500」は両方に共通する。小さなファイルで試し、通れば本文の上限、通らなければ応答待ちの上限を疑う
- Next.js のログの `Request body exceeded 10MB` と `Failed to proxy ... socket hang up` を探す
- API サーバーを直接呼ぶテストでは見つからない。大きなファイルの確認は Next.js を通して行う

**出典引用**:
> "proxy.ts を置いていないアプリでも、rewrites で外のサーバーに中継すると、この上限が効きました。"
> ([Next.js の rewrites 経由で、10MB を超えるアップロードが 500 になるときの直し方](https://qiita.com/akivajp/items/1ecc3552599fa7102218), セクション "公式の文書だけでは気付きにくい") ※2026-12-27に実際にfetch成功

> "By default, the maximum body size is **10MB**."
> ([proxyClientMaxBodySize](https://nextjs.org/docs/app/api-reference/config/next-config-js/proxyClientMaxBodySize), 冒頭) ※2026-12-27に実際にfetch成功

**出典**:
- [Next.js の rewrites 経由で、10MB を超えるアップロードが 500 になるときの直し方](https://qiita.com/akivajp/items/1ecc3552599fa7102218) (Qiita akivajp、境目・待ち時間・メモリの実測と切り分け) ※2026-12-27に実際にfetch成功
- [proxyClientMaxBodySize](https://nextjs.org/docs/app/api-reference/config/next-config-js/proxyClientMaxBodySize) (Next.js 公式、既定値と設定方法。実験的な設定) ※2026-12-27に実際にfetch成功
- vercel/next.js v16.5.3 のソース: [`resolve-routes.ts`](https://github.com/vercel/next.js/blob/v16.5.3/packages/next/src/server/lib/router-utils/resolve-routes.ts) / [`body-streams.ts`](https://github.com/vercel/next.js/blob/v16.5.3/packages/next/src/server/body-streams.ts) / [`proxy-request.ts`](https://github.com/vercel/next.js/blob/v16.5.3/packages/next/src/server/lib/router-utils/proxy-request.ts) (本文の複製と 30 秒の既定値) ※2026-12-27に実際にfetch成功

**バージョン**: Next.js 16（15 では `middlewareClientMaxBodySize`）
**確信度**: 中（設定と既定値は公式とソースで確認。`rewrites` で 500 になる挙動は 1 記事の検証）
**最終更新**: 2026-12-27

---

### 3. リクエストごとに作る `FirebaseServerApp` は、`after()` で `deleteApp()` を呼んで解放する

Next.js のサーバー側で Firebase JS SDK の `initializeServerApp()` を使うと、作った `FirebaseServerApp` は SDK 内の `Map` に残る。`releaseOnDeref` を渡さない場合は、アプリ側が `deleteApp()` で片付ける必要がある（Firebase 公式）。常駐するプロセスでは、放置した分だけメモリが増え続ける。
`initializeServerApp()` 1 回につき `after()` で `deleteApp()` を 1 回登録する。`after()` はエラー・`notFound`・`redirect` のときも実行される（Next.js 公式）。

**根拠**:
- SDK のソースでは、設定と ID トークンから作った名前で `Map` に登録し、同じ名前なら参照の数を増やして使い回す。`deleteApp()` は参照の数を減らし、0 になったときに `Map` から消す。呼び出しと解放を 1 対 1 にすれば、並行するリクエストが使っている間は消えない
- ID トークンが更新されるたびに名前が変わるので、同じ利用者でも新しいインスタンスが増える
- 1 記事の計測（Next.js 16.5.3、Cloud Run 1GiB、`@firebase/app` 0.16.8）では、1 個あたり約 11MB ずつ増え、約 45 時間でヒープが 490MB に達して落ちていた。対策後は約 49 時間たっても 70〜90MB 台だった
- 同じ記事では、`releaseOnDeref` に Cookie のストアを渡す方法は本番で効かなかった。Auth や Firestore のタイマーがストアを参照し続けるためと推測している。リクエストの終わりが分かる場面では、GC に任せず明示的に解放する

**コード例**:
```ts
// Good: 作った場所で解放も登録する
import { deleteApp, initializeServerApp } from 'firebase/app';
import { cookies } from 'next/headers';
import { after } from 'next/server';
import { firebaseConfig } from './config';

export async function getServerApp() {
  const idToken = (await cookies()).get('session')?.value;
  const app = initializeServerApp(firebaseConfig, idToken ? { authIdToken: idToken } : {});
  after(async () => {
    try {
      await deleteApp(app);
    } catch (error) {
      console.error(error);
    }
  });
  return app;
}

// Bad: 作ったまま返す（ID トークンが変わるたびに残り続ける）
// return initializeServerApp(firebaseConfig, { authIdToken: idToken });
```

**導入前の確認**:
- 応答のあとに Firestore を使う処理（ほかの `after()`、`await` していない書き込み）がないか。解放後に使うとエラーになりうる
- `after()` は同じプロセスで動く best-effort の処理で、再試行されない（公式）

**切り分け**: アクセスの少ない夜もメモリが下がらず、階段状に増えるなら、メモリ不足ではなく解放漏れを疑う。割り当てを増やす前にグラフを数日分見る。

**出典引用**:
> "If an object is not provided then the application must clean up the `FirebaseServerApp`"
> ([firebase-js-sdk `public-types.ts`](https://github.com/firebase/firebase-js-sdk/blob/main/packages/app/src/public-types.ts), `FirebaseServerAppSettings.releaseOnDeref` の説明) ※2026-12-28に実際にfetch成功

> "after will be executed even if the response didn't complete successfully. Including when an error is thrown or when notFound or redirect is called."
> ([after](https://nextjs.org/docs/app/api-reference/functions/after), セクション "Good to know") ※2026-12-28に実際にfetch成功

**出典**:
- firebase/firebase-js-sdk のソース: [`public-types.ts`](https://github.com/firebase/firebase-js-sdk/blob/main/packages/app/src/public-types.ts) / [`api.ts`](https://github.com/firebase/firebase-js-sdk/blob/main/packages/app/src/api.ts) (Firebase 公式、解放の責任と参照の数え方) ※2026-12-28に実際にfetch成功
- [after](https://nextjs.org/docs/app/api-reference/functions/after) (Next.js 公式、実行される条件と best-effort の説明) ※2026-12-28に実際にfetch成功
- [Next.js と Firebase でメモリリーク：FirebaseServerApp は after() で解放する](https://zenn.dev/xf6adbfh/articles/nextjs-firebase-server-app-memory-leak) (Zenn shindex、本番での計測・対策の前後比較・`releaseOnDeref` が効かなかった事例) ※2026-12-28に実際にfetch成功

**バージョン**: Next.js 15.1+（`after()` の安定版）、Firebase JS SDK（`initializeServerApp`）
**確信度**: 高（解放の責任は Firebase、`after()` の挙動は Next.js の公式情報。メモリの数値と `releaseOnDeref` の結果は 1 記事の計測）
**最終更新**: 2026-12-28

---

### 4. `/_next/static/*` に `immutable` を付けるときは、404 の応答に付いていないことを確かめる — 公開直後の 404 が Chromium に残り、再読み込みでも直らない

ハッシュ付きのファイルに `Cache-Control: public, max-age=31536000, immutable` を付ける設定は、配信基盤によっては URL の形だけで決まり、存在しないファイルの 404 にも付く。新しい版が全拠点に行き渡るまでの数秒間に 404 を受け取ったブラウザは、その 404 を 1 年間保存し、ファイルが届くようになっても取りに行かない。
CDN や静的ホスティングで自分でキャッシュヘッダーを書いているなら、存在しないファイルを 1 つ要求して応答を見る。

**根拠**:
- Cloudflare Workers の公式 docs: デプロイの変更が全拠点に届くまで最大で数秒かかり、新しい HTML を受け取ったブラウザの JS の要求が、古い版の拠点に届いて 404 になりうる
- 静的書き出しを Cloudflare Workers で配信する構成で、`_headers` に書いた `immutable` が 404 にも付いていたと報告されている
- 404 に `immutable` を付けると、Chromium 159 では再読み込みでも開き直しでもサーバーに要求が届かず、404 のままだった。404 を `no-store` にすると次の再読み込みで直った（手元の Node.js サーバーと Playwright で確認）。記事の計測では WebKit 26.6 は再読み込みで直っており、Safari だけで確かめると見逃す

**コード例**:
```bash
# Good: 公開後の確認に入れる。存在しないファイルの応答に immutable が付いていたら失敗させる
headers=$(curl -sSI "$SITE_URL/_next/static/does-not-exist.js") || exit 1
if printf '%s' "$headers" | grep -i '^cache-control:' | grep -qi 'immutable'; then
  echo 'ERROR: 404 に immutable が付いている'
  exit 1
fi
```

```txt
# Bad: Cloudflare の _headers。パスだけで決まるので、404 にも付くと報告されている
/_next/static/*
  Cache-Control: public, max-age=31536000, immutable
```

**対策の選び方**:
- 応答コードで分けられる配信元なら、成功した応答にだけ `immutable` を付け、404 は `no-store` にする
- 分けられない場合は 2 回に分けて公開する。先に今の HTML のまま新旧両方のアセットを配信し、次のデプロイで HTML を切り替える（Cloudflare の公式 docs の例。固定の待ち時間や 1 拠点の確認では、全拠点に届いた証明にならない）
- すでに保存された 404 は `fetch(url, { cache: 'reload' })` で上書きできる（Chromium 159 で確認）。読み込み失敗を拾って取り直す処理を入れるなら、再試行の回数に上限を付ける

**アンチパターン**:
- 古い版のアセットを残すだけで済ませる（開きっぱなしの古いページには効くが、新しい HTML の要求が古い版の拠点に届く場合は防げない）

**出典引用**:
> "Deployment changes take up to a few seconds to reach every location on Cloudflare's network."
> ([Version skew and static assets](https://github.com/cloudflare/cloudflare-docs/blob/production/src/content/docs/workers/versions-and-deployments/version-skew.mdx), セクション "Versions, deployments, and asset sets") ※2026-12-30に実際にfetch成功

> "このルールが見ているのは URL の形だけで、200か404かは関係ありません。"
> ([「そのファイルは無いです」を、Chromeは1年間信じる。immutableが付いた404で画面が直らなくなった](https://zenn.dev/koenigwolf/articles/immutable-404-stuck-in-chrome), セクション "犯人は、親切すぎる404") ※2026-12-30に実際にfetch成功

**出典**:
- [Version skew and static assets](https://github.com/cloudflare/cloudflare-docs/blob/production/src/content/docs/workers/versions-and-deployments/version-skew.mdx) (Cloudflare 公式 docs のソース、版の食い違いが起きる条件と 2 段階の公開) ※2026-12-30に実際にfetch成功
- [「そのファイルは無いです」を、Chromeは1年間信じる。immutableが付いた404で画面が直らなくなった](https://zenn.dev/koenigwolf/articles/immutable-404-stuck-in-chrome) (Zenn BrightBroom、再現コード・ブラウザ別の結果・取り直しの実装) ※2026-12-30に実際にfetch成功

**バージョン**: Next.js の静的アセットを自前の CDN・静的ホスティングで配信する構成（記事は Next.js 15 の `output: 'export'` + Cloudflare Workers）
**確信度**: 中（版の食い違いは Cloudflare の公式情報。404 が残る挙動は記事の計測と Chromium 159 での確認。`_headers` が 404 に付くことは記事の報告で、手元では確認していない）
**最終更新**: 2026-12-30

---
