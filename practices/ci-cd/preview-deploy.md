# プレビューデプロイのベストプラクティス

PR ごとに本番に近い環境を用意し、マージする前に確かめられるようにする。プレビューでの画像の比較は [`testing/e2e-testing.md`](../testing/e2e-testing.md) #5 を参照。

## ルール

### 1. PR ごとにプレビューを作り、どのコミットのものかも PR に示す

Vercel・Netlify・Cloudflare Pages の Git 連携を使い、PR ごとの URL を自動で作る。URL の投稿も連携に任せる。
自分でワークフローを書くのは、デプロイの前後に独自の処理が要るときだけにする。

| 使う場面 | URL |
|---|---|
| 人が見る | ブランチの URL。push しても変わらない |
| 自動テスト | デプロイごとの URL。別のコミットに変わらない |

**根拠**:
- 検証環境が 1 つだと、複数の PR を同時に確かめられない
- PR を作る前のブランチにプレビューが要らないなら、Vercel の Ignored Build Step で「PR だけビルド」を選べる
- 自作するなら、長期の `VERCEL_TOKEN` ではなく OIDC を使う（[github-actions.md](./github-actions.md) #5）。`vercel deploy` なら、ビルドは Vercel 側で行われ、PR のコードがトークンのあるジョブで動かない
- `--prebuilt` では、ビルド中に Vercel のシステム環境変数を使えない
- 投稿は 1 つのコメントを更新する。測っていないテスト件数やサイズを、成功として書かない
- PR ごとに作った DB は、PR を閉じたとき（`closed`）に動く別のジョブで消す

**コード例**:
```yaml
# Git 連携で足りないときだけ使う
name: Preview
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions: {}
concurrency:
  group: preview-${{ github.event.pull_request.number }}
  cancel-in-progress: true
jobs:
  deploy:
    # フォークの PR には OIDC の権限が渡らない
    if: github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-26.04
    permissions:
      contents: read
      id-token: write
    outputs:
      url: ${{ steps.deploy.outputs.url }}
    env:
      VERCEL_PROJECT_ID: ${{ vars.VERCEL_PROJECT_ID }}
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          persist-credentials: false
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          package-manager-cache: false
      - run: npm install --global vercel@69.11.0
      - uses: vercel/authenticate-cli-action@v1.0.0   # VERCEL_TOKEN と VERCEL_ORG_ID を設定する
        with:
          team: ${{ vars.VERCEL_ORG_ID }}
      - id: deploy
        run: |
          url=$(vercel deploy --yes)
          echo "url=$url" >> "$GITHUB_OUTPUT"

  comment:
    needs: deploy
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: marocchino/sticky-pull-request-comment@v4
        with:
          header: preview
          message: |
            プレビュー: ${{ needs.deploy.outputs.url }}
            コミット: ${{ github.event.pull_request.head.sha }}
```

Bad: `VERCEL_TOKEN` をジョブ全体の `env` に置いたまま、PR のコードをインストールしてビルドする。

**出典**:
- [Vercel Docs: Generated URLs](https://vercel.com/docs/deployments/generated-urls) (Vercel 公式、ブランチ単位・コミット単位の URL の形式) ※2026-10-25 確認
- [Pull-request-only preset now available for preview builds](https://vercel.com/changelog/pull-request-only-preset-now-available-for-preview-builds) (Vercel 公式 changelog、PR の無いブランチのプレビューをスキップする Ignored Build Step プリセット) ※2026-11-17に実際にfetch成功
- [Vercel Docs: Authenticate Vercel CLI from CI/CD with OIDC](https://vercel.com/docs/cli/oidc) (Vercel公式、`authenticate-cli-action` と許可の範囲) ※2026-12-30 確認
- [Vercel CLI: vercel deploy](https://vercel.com/docs/cli/deploy) (Vercel公式、`--prebuilt` の制約) ※2026-12-30 確認
- [sticky-pull-request-comment](https://github.com/marocchino/sticky-pull-request-comment) (marocchino)

**バージョン**: Vercel CLI 69 / marocchino/sticky-pull-request-comment v4
**確信度**: 高
**最終更新**: 2026-12-30

---

### 2. プレビューは本番と同じ作り方にし、データと認証情報は分ける

ビルドの設定、セキュリティヘッダー、ミドルウェアは本番と同じにする。変えるのは、接続先と認証情報だけにする。

| 項目 | プレビュー |
|---|---|
| ビルドの設定、ヘッダー、CSP | 本番と同じ |
| DB | プレビュー専用、またはブランチごと。本番につながない |
| 決済・メールなどの外部サービス | テスト用のキー |
| 計測 | 無効にするか、環境名で分ける |
| 公開範囲 | 関係者だけ（Vercel なら Deployment Protection） |
| 検索結果 | 載せない（`X-Robots-Tag: noindex`） |

**根拠**:
- 作り方が違うと、本番だけで起きる不具合をプレビューで見つけられない
- プレビューはレビュー前のコードで動く。本番の DB や鍵を渡すと、事故や漏えいが本番に及ぶ
- `NEXT_PUBLIC_*` はビルドのときに埋め込まれる。プレビュー用の成果物は、環境変数を差し替えても本番用にはならない
- Vercel の Standard Protection と Vercel Authentication は全プランで使える。自分で Basic 認証を書くより先に使う
- Vercel は、プレビューの URL に `X-Robots-Tag: noindex` を自動で付ける。独自ドメインを割り当てたブランチには付かないので、自分で付ける
- `robots.txt` は巡回を断るもので、検索結果に載せない指定にはならない

**コード例**:
```ts
// next.config.ts — 独自ドメインを割り当てたプレビューがある場合
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  async headers() {
    // Good: 本番と同じヘッダーに、プレビューだけ noindex を足す
    const noindex =
      process.env.VERCEL_ENV === 'preview' ? [{ key: 'X-Robots-Tag', value: 'noindex' }] : [];
    return [
      {
        source: '/:path*',
        headers: [{ key: 'X-Content-Type-Options', value: 'nosniff' }, ...noindex],
      },
    ];
    // Bad: プレビューではセキュリティヘッダーを外す（本番だけで壊れる）
  },
};

export default nextConfig;
```

ヘッダーの値は [`nextjs/security-headers.md`](../nextjs/security-headers.md) #1、CSP は [`security/csp.md`](../security/csp.md) #3 を参照。

**出典**:
- [Vercel Docs: Deployment Protection](https://vercel.com/docs/deployment-protection) (Vercel 公式、保護方式と対象プラン・Standard Protection の範囲・Password Protection の料金) ※2026-10-25 確認
- [Vercel Docs: Preview Deployments](https://vercel.com/docs/deployments/preview-deployments) (Vercel公式、`noindex` が付く範囲と既定の保護) ※2026-12-30 確認
- [Vercel: Environment Variables](https://vercel.com/docs/environment-variables) (Vercel)
- [Google: noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing) (Google公式、`robots.txt` との違い) ※2026-12-30 確認

**バージョン**: Vercel / Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. 外から戻ってくる URL を `VERCEL_URL` で組み立てず、`https://` を付けた本番ドメインを使う

`VERCEL_URL` は、そのデプロイだけのドメイン名で、`https://` も付かない。ログインや決済の戻り先、メールのリンクには、設定した `SITE_URL` か `VERCEL_PROJECT_PRODUCTION_URL` を使う。

| 用途 | 使う URL |
|---|---|
| メールのリンク、本番のログインや決済の戻り先 | 本番のドメイン |
| プレビューでのログインや決済の確認 | その環境用に登録した URL。環境ごとの `SITE_URL` で渡す |
| 特定のデプロイのテスト | `VERCEL_URL` |
| 同じサイトの API | 相対 URL |

**根拠**:
- `VERCEL_URL` はデプロイごとに変わる。戻り先を事前に登録するサービスでは、`https://` を付けても拒否される
- `https://` の無い値を `new URL()` の基準に渡すと例外になる。文字列でつなぐと、ブラウザが自分のサイトの中のパスとして扱う
- `VERCEL_PROJECT_PRODUCTION_URL` は、プレビューでも本番を指す。プレビューで始めたログインが本番に戻ると、`state` の Cookie が無く失敗する
- 設定漏れを `localhost` で補うと、本番で気づけない。Vercel の上では起動を止める

**コード例**:
```ts
// lib/site-url.ts
function resolveSiteUrl(): URL {
  const productionHost = process.env.VERCEL_PROJECT_PRODUCTION_URL;
  // Good: プレビューで本番の URL を黙って使わず、SITE_URL の設定を求める
  const fallback =
    process.env.VERCEL_ENV === 'production' && productionHost ? `https://${productionHost}` : undefined;
  const value = process.env.SITE_URL ?? fallback;

  if (process.env.VERCEL !== '1') return new URL(value ?? 'http://localhost:3000');
  if (!value) throw new Error('SITE_URL を設定してください');
  const url = new URL(value);
  if (url.protocol !== 'https:') throw new Error('SITE_URL は https:// で始めてください');
  return url;
}

export const siteUrl = resolveSiteUrl();
export const oauthCallbackUrl = new URL('/auth/callback', siteUrl);

// Bad: https:// が無いので例外になる。付けてもデプロイごとに変わる
// new URL('/auth/callback', process.env.VERCEL_URL);
```

`VERCEL_URL` に `https://` を足すだけでは直らない。その URL を開くのが誰かを、使っている箇所ごとに確かめる。

**出典**:
- [System environment variables](https://vercel.com/docs/environment-variables/system-environment-variables) (Vercel 公式、3 つの変数の意味・スキームの有無・Deployment Protection との関係) ※2026-12-25に実際にfetch成功
- [Login works on localhost and breaks after deploy? Check VERCEL_URL](https://dev.to/bedirhandev/login-works-on-localhost-and-breaks-after-deploy-check-vercelurl-1caa) (dev.to Bedirhan Elibol、ログインと決済の戻り先が壊れる仕組みと使い分け。`VERCEL_URL` の指摘機能を持つ製品の開発者による記事) ※2026-12-25に実際にfetch成功

**バージョン**: Vercel（システム環境変数）
**確信度**: 高
**最終更新**: 2026-12-30

---
