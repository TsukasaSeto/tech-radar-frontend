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
