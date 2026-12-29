# シークレット管理のベストプラクティス

> API キーや接続文字列を、サーバーと、必要な人だけが読める状態に保つ。GitHub Actions からの OIDC は [`ci-cd/github-actions.md`](../ci-cd/github-actions.md) #7 を参照。

## ルール

### 1. ブラウザに出す環境変数だけに `NEXT_PUBLIC_` を付け、秘密を読むモジュールには `server-only` を付ける

`NEXT_PUBLIC_` の付いた値は、ビルド時に JavaScript へ書き込まれ、誰でも読める。後から環境変数を変えても、ビルドし直すまで変わらない。

**根拠**:
- `next.config` の `env` に書いた値は、接頭辞が無くてもブラウザに出る。秘密を書かない
- `server-only` は、Client Component からの import をビルドエラーにする。値を props で渡すことは防げない（[`architecture/data-access-layer.md`](../architecture/data-access-layer.md) #3）
- 検証もサーバー用と公開用に分ける。サーバー用の検証をクライアントが読むモジュールに置くと、非公開の値が `undefined` になり失敗する
- Google Maps のキーのように、ブラウザに出る前提の値は、隠さずに、使えるドメインと API を提供元で制限する
- Docker では、`NEXT_PUBLIC_*` を `next build` のときに渡す。実行時に渡しても変わらない。環境ごとに変える値は、サーバーで実行時に読む（[`nextjs/caching.md`](../nextjs/caching.md) #10）
- Vite では `VITE_` が、同じ役割の接頭辞になる

**コード例**:
```ts
// app/_lib/env.server.ts
import 'server-only';
import { z } from 'zod';

// Good: 足りなければ起動時に失敗する
export const serverEnv = z
  .object({ DATABASE_URL: z.url(), STRIPE_SECRET_KEY: z.string().startsWith('sk_') })
  .parse(process.env);
```

```ts
// app/_lib/env.public.ts
import { z } from 'zod';

export const publicEnv = z
  .object({ NEXT_PUBLIC_APP_URL: z.url() })
  .parse({ NEXT_PUBLIC_APP_URL: process.env.NEXT_PUBLIC_APP_URL }); // 名前を直接書く

// Bad: 秘密がブラウザに出る
// const key = process.env.NEXT_PUBLIC_STRIPE_SECRET_KEY;
```

**出典**:
- [Environment Variables](https://nextjs.org/docs/app/guides/environment-variables) (Next.js公式、ビルド時の書き込みと、実行時の読み取り) ※2026-12-29 確認
- [env](https://nextjs.org/docs/app/api-reference/config/next-config-js/env) (Next.js公式、接頭辞に関係なく含まれること) ※2026-12-29 確認
- [Env Variables and Modes](https://vite.dev/guide/env-and-mode) (Vite公式) ※2026-12-29 確認

**バージョン**: Next.js 15+、Zod 4+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 公開する成果物とコミット履歴を CI で走査し、見つけた値はログに出さない

import の誤りや、値の書き込みは、レビューで見落とす。ビルドした後の、実際に配るファイルを調べる。

**根拠**:
- 走査の対象が無い、道具が起動しない、という場合も失敗にする。何も調べずに成功するのが一番危ない
- 道具の出力には、見つけた値がそのまま出ることがある。CI のログに残さず、種類とファイル名だけを出す
- 決まった形の無い社内のキーは、一般的な規則では見つからない。形を規則に足すか、目印の値を入れて確かめる
- JavaScript だけでなく、ソースマップ、HTML、npm で公開するパッケージ、コンテナのイメージも対象になる。ソースマップの扱いは [`observability/error-tracking.md`](../observability/error-tracking.md) #4
- GitHub の push protection を有効にし、履歴に入る前に止める

**コード例**:
```yaml
- run: pnpm build
- name: 配布する JavaScript を調べる
  shell: bash
  run: |
    test -n "$(find .next/static -name '*.js' -print -quit)" || { echo "走査の対象が無い"; exit 1; }

    # Good: -l でファイル名だけを出す。一致あり 0、一致なし 1、エラー 2 以上
    code=0
    grep -rlE 'sk_(live|test)_|AKIA[0-9A-Z]{16}|gh[pousr]_[A-Za-z0-9]{36}|-----BEGIN [A-Z ]*PRIVATE KEY' .next/static || code=$?
    test "$code" -eq 1 || { echo "秘密の候補か、走査のエラーがある"; exit 1; }

- name: 履歴を調べる # checkout で fetch-depth: 0 にしておく
  run: gitleaks git --redact .

# Bad: 一致した行（秘密そのもの）がログに残る
# - run: grep -rn 'sk_live_' .next/static
```

**出典**:
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) (Truffle Security公式、`--fail` だけでは走査のエラーが成功になること) ※2026-12-29 確認
- [GitHub: secret scanning](https://docs.github.com/en/code-security/secret-scanning) (GitHub Docs)

**バージョン**: Next.js 15+、Gitleaks 8+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. ローカルの認証情報は用途ごとに保管場所を分け、プロジェクトの中には開発用の値だけを置く

`.gitignore` が防ぐのは、git への登録だけ。エディター、バックアップ、AI エージェント、`docker build`、ディレクトリごとのデプロイからは読まれる。

| 種類 | 保管場所 |
|---|---|
| 開発用のアプリの値 | `.env.local`（漏れても被害が小さい、開発専用の値） |
| 本番や共有環境の値 | Secret Manager（#4）。手元に置かない |
| 個人の CLI のログイン | 各 CLI のログイン機能と、OS の資格情報ストア |
| CI | OIDC の短命トークン。使えなければ、権限を絞った CI 専用のトークン |

**根拠**:
- `.env.local` は、`NODE_ENV` が `test` のとき以外、`next build` や `next start` でも読まれ、`.env.production` より優先される。サーバーに置かない
- `gh auth login` は、OS の資格情報ストアが使えないと、トークンを平文で保存する。`gh auth status` で保存先を確かめる
- git の remote の URL に、トークンを埋め込まない
- デプロイや Docker では、送るディレクトリを限定し、`.dockerignore` などの除外も別に書く

**漏れたとき**:
1. 発行元でその値を失効させ、新しい値に替える
2. 使われた記録を調べる
3. 履歴やログから消す。消すだけでは、コピーされた値を無効にできない

**コード例**:
```gitignore
# Good: 例だけを登録する
.env*
!.env.example
```

```bash
# .env.example（名前と、公開してよい値だけを書く）
NEXT_PUBLIC_APP_URL=http://localhost:3000
DATABASE_URL=

# Bad: .env.example に、動く値を書く
```

```bash
# 登録済みのファイルも含めて、除外の規則を確かめる
git check-ignore --no-index -v .env.local
```

**出典**:
- [Environment Variables](https://nextjs.org/docs/app/guides/environment-variables) (Next.js公式、読み込みの順番と `test` の例外) ※2026-12-29 確認
- [gh auth login](https://cli.github.com/manual/gh_auth_login) (GitHub CLI公式、資格情報ストアが無いときの保存) ※2026-12-29 確認
- [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) (GitHub公式、先に失効させること) ※2026-12-29 確認
- [シークレットはどこに置く？ .env、Keychain、CLIログイン、Secretストアを整理した](https://zenn.dev/optimisuke/articles/d7a4c2e91f6b30) (Zenn、アプリ/CLI/CIの3分類とmacOS Keychainへの実際の保存・取得コマンド) ※2026-08-19 fetch

**バージョン**: Next.js、GitHub CLI（考え方は共通）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 本番の秘密は管理サービスに置き、読める相手を限定し、値の更新と失効の手順を決めておく

`.env` ファイルをサーバーに配らない。値ごとに読める権限を分け、いつ誰が読んだかを記録できる場所に置く。

**根拠**:
- Lambda の環境変数は、保存時に暗号化される。それでも、設定を見る権限のある人には読める。AWS は、認証情報には Secrets Manager を勧めている
- Vercel では、保存した後に読み出せない Secret を選ぶ。ブラウザに出してよい設定だけを Config にする。「Separate Production Secret Values」を有効にすると、本番と同じ値を、プレビューや開発に使えなくなる
- Cloud Run で環境変数として渡すときは、`latest` ではなく版の番号を指定する。値は起動時に読まれるので、更新した後に新しいリビジョンを出す
- 値をコマンドの引数に書くと、シェルの履歴やプロセスの一覧に残る。入力を求める形か、標準入力で渡す。末尾の改行が混ざらないようにする
- 更新は、新しい値を足す → 全環境を切り替える → 古い値の利用が無いと確かめる → 失効させる、の順。漏れたときは、停止を受け入れて先に失効させる

**コード例**:
```bash
# Good: 値は画面で入力する
vercel env add DATABASE_URL production --type secret

# Good: 読む権限は、秘密ごとに、アプリのサービスアカウントだけに付ける
gcloud secrets add-iam-policy-binding api-key \
  --member="serviceAccount:web@example-project.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

# Good: ほかの設定を消さずに、版を指定して足す（--set-secrets は、書かなかったものを消す）
gcloud run services update web --update-secrets="API_KEY=api-key:3"

# Bad: 値が履歴に残る
# vercel env add DATABASE_URL production --value "postgres://user:password@..."
```

**出典**:
- [Working with Lambda environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html) (AWS公式、保存時の暗号化と Secrets Manager の推奨) ※2026-12-29 確認
- [Configure secrets for services](https://docs.cloud.google.com/run/docs/configuring/services/secrets) (Google Cloud公式、版の指定) ※2026-12-29 確認
- [Vercel CLI: vercel env](https://vercel.com/docs/cli/env) (Vercel 公式、`--type config|secret` と環境ごとの既定の種別、標準入力での値の受け渡し) ※2026-10-25 確認
- [Environment variables now use Config and Secret types](https://vercel.com/changelog/environment-variables-now-use-config-and-secret-types) (Vercel 公式 changelog) ※2026-08-24 fetch
- [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) (OWASP) ※2026-12-29 確認

**バージョン**: Vercel、Google Cloud、AWS（考え方は共通）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. GitHub Actions で秘密から作った値は、出力するより前に `::add-mask::` で登録する

登録済みの secret は、ログで伏せられる。交換したトークン、署名した JWT、変換した値は、伏せられる保証がない。

**根拠**:
- マスクが効くのは、登録した後の出力だけ。先に `set -x` や詳細ログを有効にしない
- `add-mask` は、1 行の値に使う。複数行の値は、行ごとに登録するか、出力しない
- 複数の認証情報を 1 つの JSON にまとめて secret にしない。一部だけが出たときに、伏せられないことがある
- ログの secret scanning は、実行が終わった後に見つける仕組みで、マスクの代わりにならない
- 出てしまったら、値を失効させてから、ログを消す

**コード例**:
```yaml
# Good: 取得した直後に登録する
- run: |
    TOKEN="$(./scripts/exchange-token.sh)"
    echo "::add-mask::$TOKEN"
    echo "DEPLOY_TOKEN=$TOKEN" >> "$GITHUB_ENV"

# Bad: 登録する前に、値がログに出る
# - run: |
#     set -x
#     TOKEN="$(./scripts/exchange-token.sh)"
```

**出典**:
- [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) (GitHub 公式 docs、派生値・変換値の登録、構造化データを secret にしない、漏えい時のログ削除とローテーション) ※2026-11-10に実際にfetch成功
- [Workflow commands for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands) (GitHub 公式 docs、`add-mask` の挙動と登録タイミング) ※2026-11-10に実際にfetch成功

**バージョン**: GitHub Actions
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. Vercel CI からクラウドへ接続するときはアクセスキーを CI の secret に置かず `ci:oidc:*` タグの短命トークンを使い、信頼ポリシーで `owner_id`・`repository_id`・`ref` を必ず絞る

Vercel CI のタスクから AWS・Google Cloud・Azure を使う場合は、長期のアクセスキーを環境変数に登録せず、`turbo.json` のタスクに `ci:oidc:aws` / `ci:oidc:gcp` / `ci:oidc:azure` を付けて OIDC で認証する。Vercel CI のトークンの発行者（issuer）は全チーム共通なので、クラウド側の信頼設定で発行者と audience だけを確認すると、他のチームのトークンも受け入れてしまう。チーム ID・リポジトリ ID・ブランチまで条件に入れる（GitHub Actions からの OIDC は `ci-cd/github-actions.md` #7）。

**根拠**:
- タスクの開始前に Vercel CI がトークンをクラウドの認証情報へ交換し、各 SDK / CLI が既定で読む場所に書き出す。リポジトリにも CI の環境変数にもアクセスキーを保存しない（公式 docs）
- 公式 docs は、発行者と audience だけを確認する信頼設定は全 Vercel チームのトークンを受け入れると警告し、`owner_id`・`repository_id`・`ref` を（個別のクレームか `sub` で）必須にするよう求めている
- `task` クレームだけで絞らない。タスク名は実行されるコードが決めるため、どのブランチの実行でも同じ `task` のトークンを作れる。`task` を指定するなら `ref` も固定する（公式 docs）
- `team_name` と `repository` は名前の変更で変わる。変わらない `owner_id` と `repository_id` を条件に使う（公式 docs）
- トークンはタスク開始から 1 時間で切れ、更新されない。1 時間を超えるタスクでは、後半のクラウド呼び出しが失敗する（公式 docs）

**コード例**:
```json
// apps/web/turbo.json — Good: 必要なタスクにだけ OIDC タグを付ける
{
  "extends": ["//"],
  "tasks": {
    "upload": {
      "tags": ["ci", "ci:oidc:aws"],
      "cache": false
    }
  }
}
```

```json
// AWS の信頼ポリシーの Condition — Good: チーム・リポジトリ・ブランチまで固定する
"Condition": {
  "StringEquals": {
    "oidc.vercel.com/~vercel-ci:aud": "sts.amazonaws.com"
  },
  "StringLike": {
    "oidc.vercel.com/~vercel-ci:sub": "team:team_abc123:repo:github:123456789:ref:refs/heads/main:*"
  }
}

// Bad: aud だけを確認する（他の Vercel チームのトークンでもロールを引き受けられる）
"Condition": {
  "StringEquals": {
    "oidc.vercel.com/~vercel-ci:aud": "sts.amazonaws.com"
  }
}
```


**出典**:
- [Access AWS, Google Cloud, and Azure from Vercel CI](https://vercel.com/docs/ci/oidc) (Vercel公式、信頼設定の条件とトークンの期限) ※2026-12-29 確認
**バージョン**: Vercel CI（`ci:oidc:*` タグ、2026-12 の changelog で公開）
**確信度**: 高（Vercel 公式）
**最終更新**: 2026-12-29

---
