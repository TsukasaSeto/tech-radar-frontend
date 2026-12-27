# セルフホストのベストプラクティス

> **役割分担**: このファイルは Next.js を Vercel 以外（コンテナ・ロードバランサーの背後など）で動かすときの **サーバープロセスの設定** を扱う。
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
