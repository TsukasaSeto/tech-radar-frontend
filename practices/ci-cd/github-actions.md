# GitHub Actions のベストプラクティス

フロントエンドの CI を、速く、確実に、安全に動かすための設計。コード例の action は読みやすさのためタグで書いている。使うときは #7 で固定する。

## ルール

### 1. 型検査・lint・テスト・ビルドを PR の必須チェックにし、ジョブは必要になってから分ける

4 つの検査を `ci.yml` の 1 つのジョブで順に動かす。checkout と依存のインストールを 1 回で済ませるため。
時間のかかるテストなど、分けて縮む時間が準備の重複より大きいものだけ別のジョブにする。

**根拠**:
- ジョブを分けると、checkout とインストールがその数だけ増える。private リポジトリの料金は、ジョブごとに 1 分未満を切り上げて計算される
- 同じジョブの中で互いに独立した処理は、`parallel:` で同時に動かせる。同時に動くのは 10 個まで。CPU とメモリは共有なので、重い処理どうしでは速くならないことがある
- ワークフローのファイルは、必要な権限、起動の条件、信頼できないコードを動かすかどうか（#4）が違うときに分ける
- PR へのコメントは、検査の代わりにならない。機械で分かる違反はジョブを失敗させる。Danger は、`danger ci --failOnErrors` を付けないと、違反があっても成功で終わることがある
- 検査に `|| true` や `continue-on-error: true` を付けると、失敗しても緑になる
- Next.js 16 以降の `next build` は lint を実行しない。`next lint` も無いので、`eslint` を直接呼ぶ
- マージキューを使うなら `merge_group` でも起動する。起動しないと必須チェックが付かず、マージできない

**コード例**:
```yaml
# .github/actions/setup/action.yml
name: Setup
description: Install Node.js, pnpm and dependencies
inputs:
  cache:
    description: Restore and save the pnpm store
    default: 'true'
runs:
  using: composite
  steps:
    - uses: actions/setup-node@v7
      with:
        node-version: 24
        package-manager-cache: false   # 依存のキャッシュは pnpm/setup に任せる
    - uses: pnpm/setup@v3              # pnpm 11 以降。版は package.json の packageManager から読む
      with:
        node-version-file: false
        cache: ${{ inputs.cache }}
        install: false
    - run: pnpm install --frozen-lockfile
      shell: bash
```

```yaml
# .github/workflows/ci.yml（action の固定は #7）
name: CI
on:
  pull_request:
  merge_group:
  push:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
jobs:
  # Good: 準備は 1 回
  # Bad: 4 つの検査を別のジョブにして、準備を 4 回繰り返す
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: $/.github/actions/setup   # 同じリポジトリの、実行中のコミットの action を指す
      - run: pnpm typecheck
      - run: pnpm lint
      - run: pnpm test
      - run: pnpm build
```

`$/` は GitHub Enterprise Server では使えない。その場合は checkout の後に `./.github/actions/setup` と書く。`package.json` に `devEngines.runtime` があると `pnpm/setup` もその Node.js を入れるので、版の指定は 1 か所にまとめる。

**出典**:
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) (GitHub公式、`$/` の参照、`parallel` と同時実行の上限) ※2026-12-30 確認
- [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) (GitHub公式、課金の対象と切り上げ) ※2026-12-30 確認
- [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks) (GitHub公式、`merge_group` が要る理由) ※2026-12-30 確認
- [pnpm/setup](https://github.com/pnpm/setup) (pnpm 公式、v3 は pnpm v11+ 専用。`cache` / `install` / `node-version-file` 入力。pnpm 10 以前は `pnpm/action-setup` を使う) ※2026-10-25 確認
- [Next.js Docs: How to upgrade to version 16](https://nextjs.org/docs/app/guides/upgrading/version-16#next-lint-command) (Next.js 公式、`next lint` の削除・`next build` が lint を実行しない・codemod) ※2026-11-19 fetch

**バージョン**: GitHub Actions（例は Node.js 24、pnpm 11 以降）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. PR の古い検査は止め、デプロイは途中で止めない

`concurrency` で同じブランチの実行をまとめる。PR の検査は新しい push が来たら古い実行を止め、デプロイは終わるまで待つ。

**根拠**:
- `cancel-in-progress: false` でも、待てる実行は既定で 1 件だけ。後から来た実行が、待っている実行を置き換える
- すべて実行したいときは `queue: max` にする。待てるのは 100 件まで。`cancel-in-progress: true` とは併用できない
- 実行の順番は、push した順とは限らない。検査の終わる順が入れ替わると、古いコミットが最後にデプロイされることがある。最新の状態だけを配ればよいサイトなら、自分の番が来てからブランチの先端を確かめる
- 途中の実行は飛ばされる。変更のあった部分だけを配るときは、直前の push ではなく、最後に成功したデプロイのコミットと比べる

| 処理 | `cancel-in-progress` |
|---|---|
| PR の検査、プレビュー | `true` |
| `main` の検査 | `false`（全コミットの結果が要るなら `queue: max`） |
| 本番へのデプロイ、リリース | `false` |

**コード例**:
```yaml
jobs:
  # Good: 同じ環境へのデプロイを 1 つずつ行い、途中で止めない
  deploy:
    runs-on: ubuntu-26.04
    environment: production
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - run: ./deploy.sh

  # Bad: デプロイの途中で止まり、中途半端な状態が残る
  # concurrency:
  #   group: deploy-production
  #   cancel-in-progress: true
```

**出典**:
- [Control the concurrency of workflows and jobs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) (GitHub Docs、pending は既定で 1 件・`queue: max` は最大 100 件・`cancel-in-progress: true` と併用不可・待機開始時刻の FIFO で順序は保証されない) ※2026-10-25 確認、2026-11-30 fetch
- [本番deployを直列化しても、古いコミットが最後に来る](https://zenn.dev/miyakona/articles/serialized-deploy-ships-branch-tip) (Zenn miyakona、直列化後も古いコミットが最後に配信される経路と、順番を得た時点でブランチ先端を配る方式) ※2026-11-30 fetch
- [変更を絞るdeployは、何からの差分を取るか](https://zenn.dev/miyakona/articles/deploy-diff-from-last-success) (Zenn miyakona、置き換えられた run の変更が差分から漏れる例と、最後の成功コミットを起点にする判定) ※2026-12-07 fetch

**バージョン**: GitHub Actions
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. matrix は、実際にサポートする Node.js と OS だけで組む

アプリは本番と同じ構成だけを検査する。公開するライブラリは、サポートすると決めた版をすべて検査する。
PR では最小の構成にし、残りは `main` や定期実行で確かめる。

**根拠**:
- 使わない組み合わせは、時間と費用が増えるだけになる。macOS の単価は Linux の約 10 倍
- `include` に `condition` のようなキーを書いても、条件にはならない。変数が 1 つ増えるだけで、ジョブは毎回動く
- 必須チェックの名前は matrix の値で変わる。必須にするのは、結果をまとめるジョブ 1 つにする（#8）

**コード例**:
```yaml
jobs:
  test:
    strategy:
      fail-fast: false
      matrix:
        # Good: PR は Linux だけ、それ以外では Windows も動かす
        os: ${{ fromJSON(github.event_name == 'pull_request' && '["ubuntu-latest"]' || '["ubuntu-latest","windows-latest"]') }}
        node: [22, 24]
        # Bad: condition は条件として扱われず、macOS のジョブが毎回動く
        # include:
        #   - { os: macos-latest, node: 24, condition: "github.ref == 'refs/heads/main'" }
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node }}
      - run: node --version   # 意図した版で動いているかをログに残す
      - run: npm ci
      - run: npm test
```

**出典**:
- [Run job variations](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations) (GitHub公式、matrix と `include` の動作) ※2026-12-30 確認
- [Actions runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing) (GitHub Docs、「GitHub rounds the minutes and partial minutes each job uses up to the nearest whole minute.」) ※2026-10-25 確認

**バージョン**: GitHub Actions
**確信度**: 高
**最終更新**: 2026-12-30

---

### 4. フォークのコードを、secrets や書き込み権限のあるジョブで動かさない

フォークからの PR は `pull_request` で検査する。コメントの投稿など権限の要る処理は、別のワークフローに分けて `workflow_run` で動かす。
`pull_request_target` は、PR のコードを動かさない用途（ラベル付けなど）に限る。

**根拠**:
- `pull_request_target` のワークフローは、既定ブランチの内容と権限で動く。そこで PR のコードを取得して実行すると、secrets を読まれる
- 2026-12-02 から、公開リポジトリでは `pull_request_target` が既定で止められる。必要なときは、対象のワークフローのファイルだけを許可するポリシーを作る
- `actions/checkout` v7 は、このイベントでのフォークの取得を既定で拒否する。ただし、`run:` の中の `gh pr checkout` や、フォークが作った成果物の実行は止めない
- 後段では、成果物を信頼できない入力として扱う。実行せず、値の形も確かめる
- PR のタイトルなど、外部の人が書ける値を `run:` に `${{ }}` で埋め込まない。`env:` に入れ、`"$TITLE"` のようにシェルの変数として読む。`${{ env.TITLE }}` と書くと、埋め込みと同じ危険が残る
- PR の作成者で分けるときは `github.event.pull_request.user.login` を見る。`github.actor` は最初に実行を起こした人で、PR の作成者とは限らない
- 権限のあるジョブで AI エージェントを動かすときも同じ。PR のコードを取得せず、使えるツールを絞る（[claude-code.md](../ai-agent/claude-code.md) #23）

**コード例**:
```yaml
# .github/workflows/size.yml — Good: 権限なしで PR のコードを動かす
name: Bundle size
on: pull_request
permissions:
  contents: read
jobs:
  measure:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: $/.github/actions/setup
      - run: pnpm build
      - shell: bash   # パイプの途中の失敗も検出する（#11）
        run: |
          mkdir -p out
          echo "${{ github.event.pull_request.number }}" > out/pr.txt
          find .next/static -name '*.js' -exec cat {} + | wc -c | tr -d ' ' > out/size.txt
      - uses: actions/upload-artifact@v7
        with: { name: size, path: out, if-no-files-found: error }
```

```yaml
# .github/workflows/size-comment.yml — Good: PR のコードは動かさず、数値だけを使う
name: Bundle size comment
on:
  workflow_run:
    workflows: [Bundle size]
    types: [completed]
permissions: {}
jobs:
  comment:
    if: github.event.workflow_run.conclusion == 'success' && github.event.workflow_run.event == 'pull_request'
    runs-on: ubuntu-latest
    permissions:
      actions: read          # 別の実行の成果物を読む
      pull-requests: write
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: size
          path: out
          run-id: ${{ github.event.workflow_run.id }}
          github-token: ${{ github.token }}
      - uses: actions/github-script@v9
        env:
          HEAD_SHA: ${{ github.event.workflow_run.head_sha }}
        with:
          script: |
            const fs = require('node:fs');
            const read = (name) => {
              const value = fs.readFileSync(`out/${name}`, 'utf8').trim();
              if (!/^\d+$/.test(value)) throw new Error(`${name} が数値ではありません`);
              return Number(value);
            };
            const issue_number = read('pr.txt');
            const size = read('size.txt');
            // 成果物の PR 番号は書き換えられるので、検査したコミットの PR かを確かめる
            const { data: pr } = await github.rest.pulls.get({ ...context.repo, pull_number: issue_number });
            if (pr.head.sha !== process.env.HEAD_SHA) throw new Error('PR とコミットが一致しません');
            await github.rest.issues.createComment({
              ...context.repo, issue_number, body: `JavaScript の合計: ${size} バイト（圧縮前）`,
            });
```

```yaml
# Bad: 権限のあるジョブで、PR のコードを動かす
on: pull_request_target
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          allow-unsafe-pr-checkout: true
      - run: npm ci && npm run build
```

**出典**:
- [Securely using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) (GitHub 公式 docs、既定ポリシーによるブロック・2026-12-02 の enforce・明示的に許可するポリシー・キャッシュの読み取り専用化) ※2026-12-06 fetch
- [Governing execution of GitHub Actions workflows](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution) (GitHub 公式 docs、ポリシーを特定のワークフローのパスに限定できること) ※2026-12-25に実際にfetch成功
- [actions/checkout README（v7）](https://github.com/actions/checkout/blob/v7/README.md) (GitHub 公式、`pull_request_target` / `workflow_run` でのフォーク PR checkout を既定で拒否) ※2026-10-25 確認
- [actions/download-artifact action.yml（v8）](https://github.com/actions/download-artifact/blob/v8/action.yml) (GitHub 公式、別 run・別リポジトリから取得するときは `github-token` が必須) ※2026-10-25 確認
- [Secure use reference — Use an intermediate environment variable](https://docs.github.com/en/actions/reference/security/secure-use) (GitHub 公式 docs、中間環境変数の値はメモリに保持されスクリプト生成に関与しない。例は `"$TITLE"` で参照) ※2026-12-14 確認
- [Contexts reference](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts) (GitHub公式、`github.actor` と `github.triggering_actor`) ※2026-12-30 確認

**バージョン**: GitHub Actions / actions/checkout v7
**確信度**: 高
**最終更新**: 2026-12-30

---

### 5. クラウドへの認証は OIDC の短命な認証情報にし、使えるリポジトリとブランチを絞る

アクセスキーを secrets に保存せず、GitHub が発行する OIDC トークンを、短時間だけ使える認証情報に交換する。
交換を許す条件と、交換後にできることは、別々に最小にする。

**根拠**:
- 期限のないキーは、漏れると気づくまで使われ続ける。短命な認証情報でも期限までは使えるので、権限を絞る必要は残る
- 条件が緩いと、別のリポジトリやブランチからも使える。`sub` はリポジトリと、ブランチか environment まで指定する
- `environment:` を書いたジョブの `sub` は、ブランチではなく environment の形になる。ブランチ用の条件のままだと認証に失敗する
- 2026-07-15 より後に作ったリポジトリや、新しい形式を選んだリポジトリの `sub` には、所有者とリポジトリの ID が入る。切り替えるときは、新旧の両方を許可し、確認してから古いほうを消す
- `id-token: write` は、トークンを要求できるだけの権限。必要なジョブにだけ付ける
- Vercel CLI も OIDC で認証できる。許可は選んだコマンドだけに限られず、そのコマンドに要る権限の範囲で決まる（[preview-deploy.md](./preview-deploy.md) #1）
- OIDC を使えない相手には、期限付きのトークンを保護した environment に置く（#9）

**コード例**:
```yaml
jobs:
  deploy:
    runs-on: ubuntu-26.04
    environment: production
    permissions:
      contents: read
      id-token: write
    steps:
      # Good: 実行のたびに短命な認証情報を受け取る
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ap-northeast-1
      # Bad: 期限のないキーを secrets に置く
      # with:
      #   aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
      #   aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

AWS 側のロールの信頼ポリシー。上のジョブは `environment: production` を使うので、`sub` も environment の形にする。
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com" },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:my-org@123456/my-repo@456789:environment:production"
        }
      }
    }
  ]
}
```

移行するときは、新しい経路でデプロイできることを確かめてから、古いキーを secrets と AWS の両方で無効にする。

**出典**:
- [Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) (GitHub Docs、信頼ポリシーの `aud` / `sub` 条件と immutable subject の形式・適用条件) ※2026-10-25 確認
- [OpenID Connect reference](https://docs.github.com/en/actions/reference/security/oidc) (GitHub公式、`sub` の形式と environment を使う場合の違い) ※2026-12-30 確認
- [Immutable subject claims for GitHub Actions OIDC tokens](https://github.blog/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/) (GitHub Blog Changelog公式、`sub`のimmutable ID化発表) ※2026-08-09に実際にfetch成功
- [Create a role for OIDC federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html) (AWS公式、GitHub の `sub` を絞る条件) ※2026-12-30 確認
- [OWASP Workload Identity Federation Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Workload_Identity_Federation_Cheat_Sheet.md) (OWASP CheatSheetSeries 公式、PR #2509 で追加。信頼ポリシーと権限ポリシーの分離、`id-token: write` の意味、侵害ジョブは信頼できない) ※2026-10-03 fetch
- [Vercel Docs: Authenticate Vercel CLI from CI/CD with OIDC](https://vercel.com/docs/cli/oidc) (Vercel 公式、`vercel/authenticate-cli-action` の入力・コマンド単位スコープの和集合・複数 policy 一致時のエラー) ※2026-12-04 確認

**バージョン**: GitHub Actions / aws-actions/configure-aws-credentials v6
**確信度**: 高
**最終更新**: 2026-12-30

---

### 6. checkout の認証情報をディスクに残さず、必要なステップにだけ渡す

`actions/checkout` には `persist-credentials: false` を付ける。push するステップでだけ、`gh auth setup-git` と `GH_TOKEN` で認証する。

**根拠**:
- 既定では、トークンが git の設定ファイルに書かれ、後のステップからも読める
- `gh auth setup-git` は、git の認証を `gh` に任せる設定をするだけ。トークンは、`git push` するステップの環境変数から読まれる
- この設定だけでは、ジョブの権限は減らない。action は `github.token` を読めるので、`permissions` も必要な分だけにする
- トークンを URL に埋め込んだ `git remote set-url` は、`.git/config` に残る
- 設定漏れは `zizmor` で検査できる。公式の action は、既定では結果を GitHub Advanced Security に送る。使わないなら `advanced-security: false` にする

**コード例**:
```yaml
jobs:
  update:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      # Good
      - uses: actions/checkout@v7
        with:
          ref: main
          persist-credentials: false
      - run: ./scripts/update-data.sh
      - name: Push
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh auth setup-git
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add data
          git diff --cached --quiet || { git commit -m "chore: update data"; git push origin HEAD:main; }

      # Bad: 後のステップも、保存されたトークンを読める
      # - uses: actions/checkout@v7
```

`main` への直接の push を禁止しているなら、ブランチに push して PR を作る。

**出典**:
- [actions/checkout README（v7）](https://github.com/actions/checkout/blob/v7/README.md) (GitHub 公式、`pull_request_target` / `workflow_run` でのフォーク PR checkout を既定で拒否) ※2026-10-25 確認
- [gh auth setup-git](https://cli.github.com/manual/gh_auth_setup-git) (GitHub CLI公式) ※2026-12-30 確認
- [zizmor-action](https://github.com/zizmorcore/zizmor-action) (zizmor公式、`advanced-security` の既定) ※2026-12-30 確認

**バージョン**: actions/checkout v6+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 7. action は lockfile か完全な SHA で固定し、更新も自動にする

タグは後から別のコミットに付け替えられる。`actions.lock` で依存を丸ごと固定するか、`uses:` に 40 文字の SHA を書く。
どちらでも、固定する前に中身を確かめ、Dependabot などで更新を続ける。

| 対象 | 固定のしかた |
|---|---|
| 外部の action と、その中で使われる action | `actions.lock` |
| lockfile に登録していないワークフローの action | 完全な SHA。版をコメントで添える |
| 再利用ワークフローの呼び出し（`jobs.<id>.uses`） | 完全な SHA。lockfile では固定されない |
| 同じリポジトリの action | `$/`。`./` だと lockfile の作成がエラーになる |
| コンテナのイメージ | `@sha256:` のダイジェスト |

**根拠**:
- `uses:` の SHA が固定するのは、その action だけ。中で呼ばれる別の action がタグ参照なら、そこは変わりうる。lockfile は中の action も固定する
- lockfile は、依存が安全かどうかは判断しない。PR では `commit` の変化と、新しく増えた依存を見る
- 固定した版は古くなる。GitHub は 2026-09-23 に Node.js 20 での実行をやめた。古い action は、中で使う action も含めて定期的に更新する
- 「SHA での固定を必須にする」設定は、lockfile で固定した依存も合格にする。再利用ワークフローのタグ参照は見逃す

**コード例**:
```bash
# Good: 導入するときに 1 回
gh extension install github/gh-actions-lock
gh actions-lock --migrate-local-actions   # lockfile を作り、./ の参照を $/ に直す
git diff .github                          # uses: も書き換わるので、全体を確かめる

# CI: 古い lockfile や、出どころの確かめられないコミットで失敗させる（GH_TOKEN が要る）
gh actions-lock --verify
```

```yaml
jobs:
  deploy:
    # Good: 再利用ワークフローは、lockfile があっても SHA で書く
    uses: octo-org/workflows/.github/workflows/deploy.yml@0123456789abcdef0123456789abcdef01234567 # v2.3.0
    # Bad: 付け替えられたタグの中身が動く
    # uses: octo-org/workflows/.github/workflows/deploy.yml@v2
```

`./` の action の中で外部の action を使っている場合、その中の `./` は自動では直らない。手で `$/` に直す。1 つずつ導入するなら `gh actions-lock .github/workflows/ci.yml` のようにファイルを渡す。
このリポジトリの例は、読みやすさのため `@v7` のように書いている。使うときは、このルールで固定する。

**出典**:
- [Workflow dependency lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles) (GitHub公式、固定される範囲と SHA との関係) ※2026-12-30 確認
- [Locking action dependencies in a repository's workflows](https://docs.github.com/en/actions/how-tos/secure-your-work/lock-workflow-dependencies) (GitHub公式、作成と `--migrate-local-actions`) ※2026-12-30 確認
- [gh-actions-lock](https://github.com/github/gh-actions-lock) (GitHub公式、`--verify` と、ローカルの action の扱い) ※2026-12-30 確認
- [Managing GitHub Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository) (GitHub Docs、「Require actions to be pinned to a full-length commit SHA」は GitHub 製・自組織の action にも適用、reusable workflow はタグ参照可、lockfile のロック済み依存は要件を満たす。組織設定のページも同じ記述) ※2026-10-25 確認
- [Node 20 is no longer available in GitHub Actions](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions) (GitHub Changelog、公式) ※2026-10-01 fetch

**バージョン**: GitHub Actions（lockfile は 2026-10-28 から正式提供）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 8. 必須チェックは結果をまとめるジョブ 1 つにし、想定外のスキップも失敗にする

変更した範囲だけを検査するときは、ワークフローは必ず起動し、ジョブの `if` で飛ばす。最後に、飛ばしてよかったかまで確かめるジョブを置き、それだけを必須チェックにする。

**根拠**:
- `on.pull_request.paths` で起動しなかった必須チェックは、待ち状態のまま残り、マージできない
- `if` で飛ばしたジョブは成功と報告される。前のジョブが失敗して飛ばされた場合もマージを止めないことがある
- まとめ役が「失敗が無いこと」だけを見ると、条件の書き間違いでテストが飛ばされても通る。変更の判定と結果の組み合わせを確かめる
- E2E を分割する前に、どのジョブの待ち時間と準備が長いかを測る。準備が長いままだと、分割した数だけ繰り返す
- 分割数は固定の値で書く。ブラウザなど別の軸もある matrix で `strategy.job-total` を使うと、数が合わず、動かないテストが出る
- Playwright は、`fullyParallel: true` でないとファイル単位で分ける。重いファイルが偏ると、分割しても速くならない
- まとめ役の後ろにデプロイなどを置くなら、そのジョブにも `if` が要る。`needs` をさかのぼって 1 つでもスキップがあると、既定では後ろも黙ってスキップされ、実行全体は成功と表示される
- `always()` や `!cancelled()` を付けた条件で `outputs` を見るなら、出力元の結果も `success` かを確かめる。飛ばされたステップの `outputs` は空文字なので、`!= 'none'` のような条件に当たり、失敗した後も動く

**コード例**:
```yaml
jobs:
  changes:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
    outputs:
      frontend: ${{ steps.filter.outputs.frontend }}
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: dorny/paths-filter@v4
        id: filter
        with:
          filters: |
            frontend:
              - 'src/**'
              - 'e2e/**'
              - 'package.json'
              - 'pnpm-lock.yaml'
              - '*.config.*'
              - '.github/**'

  e2e:
    needs: changes
    if: needs.changes.outputs.frontend == 'true'
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shard: [1, 2, 3, 4]
        total: [4]
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: $/.github/actions/setup
      - run: pnpm exec playwright install --with-deps
      - run: pnpm exec playwright test --shard=${{ matrix.shard }}/${{ matrix.total }} --reporter=blob
      - uses: actions/upload-artifact@v7
        if: ${{ !cancelled() }}
        with:
          name: blob-report-${{ matrix.shard }}
          path: blob-report

  # Good: これだけを必須チェックにする
  ci-ok:
    needs: [changes, e2e]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - env:
          CHANGES: ${{ needs.changes.result }}
          FRONTEND: ${{ needs.changes.outputs.frontend }}
          E2E: ${{ needs.e2e.result }}
        run: |
          case "$CHANGES:$FRONTEND:$E2E" in
            success:true:success|success:false:skipped) echo "OK" ;;
            *) echo "想定外の結果: $CHANGES:$FRONTEND:$E2E"; exit 1 ;;
          esac

  # Bad: 判定の誤りで e2e が飛ばされても成功になる
  # - if: contains(needs.*.result, 'failure')
  #   run: exit 1
```

ジョブを足したら、`needs` と判定の両方に加える。分割したレポートは、`if: ${{ !cancelled() }}` を付けた別のジョブで集め、`playwright merge-reports` で 1 つにする。

```yaml
jobs:
  deploy:
    needs: ci-ok
    # Good: e2e を飛ばした日も、まとめ役が成功ならデプロイする
    if: ${{ !cancelled() && needs.ci-ok.result == 'success' }}
    runs-on: ubuntu-latest
    steps:
      - run: ./scripts/deploy.sh

    # Bad: if を書かない。e2e がスキップされると、デプロイもスキップされる
```

**出典**:
- [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks) (GitHub Docs、失敗した job に依存する job はスキップされ merge を止めない場合があり、他の job に依存する必須チェックには `needs` と `always()` を使う) ※2026-11-22 確認
- [About status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks) (GitHub Docs、スキップされた job は Success と報告され、必須チェックでも merge を妨げない) ※2026-11-18 fetch
- [Playwright: Sharding](https://playwright.dev/docs/test-sharding) (Playwright公式、分割の単位とレポートの結合) ※2026-12-30 確認
- [Why three Playwright shards selected only 35 of 82 tests](https://dev.to/bojieitsit/why-three-playwright-shards-selected-only-35-of-82-tests-5e1c) (dev.to Andrei Bogoslovskii、`--list` でシャードの取りこぼしを数えた検証) ※2026-12-21に実際にfetch成功
- [Playwrightの分割は件数で割る。15分と39分に割れた4分割を、実測の時間で割り直し、CIを46分から26分前後にした](https://zenn.dev/nishi0001/articles/ci-e2e-shard-by-duration) (Zenn nishi0001、CI でファイル別の実測時間を取り LPT 法で割り当て直した実測) ※2026-11-29 fetch
- [AI coding has made CI a bottleneck, so we reworked ours to keep up](https://linear.app/now/ci-bottleneck-reworked) (Linear公式ブログ、sparse/blobless checkout・ネイティブ型チェッカーへの切替・AST解析ベースのlint書き換え・7つの短いチェックを2ジョブにバッチ化した実例) ※2026-09-22に実際にfetch成功
- [Workflow syntax: needs](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idneeds) (GitHub 公式、失敗とスキップは依存の連鎖に伝わる) ※2026-12-31 確認
- [Contexts reference](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts) (GitHub 公式、無いプロパティは空文字になることと `steps.<id>.outcome`) ※2027-01-02 確認

**バージョン**: GitHub Actions / dorny/paths-filter v4 / Playwright 1.40+
**確信度**: 高
**最終更新**: 2027-01-02

---

### 9. 本番の認証情報は environment に置き、使えるブランチと承認者を設定する

本番用の secrets は、リポジトリ全体ではなく `production` environment に置く。デプロイできるブランチを `main` だけにし、必要なら承認者を付ける。
保護はリポジトリの設定で行う。YAML に `environment: production` と書いただけでは、承認も制限も付かない。

**根拠**:
- リポジトリに書き込める人は、リポジトリの secrets をすべて読める。別のブランチにワークフローを push すれば取り出せるので、`on.push.branches: [main]` やブランチ保護では防げない
- environment の secrets は、その environment を使うジョブにだけ渡る。承認が必要なら、承認されるまで読めない
- ブランチは名前で指定する。「保護されたブランチのみ」を選んでも、保護ルールが 1 つも無ければ全ブランチが対象になる
- 自分で起こしたデプロイを自分で承認できない設定と、管理者も保護を飛ばせない設定は、それぞれ別に有効にする
- 承認者を必須にできるのは、GitHub Free・Pro・Team では公開リポジトリだけ。GitHub Free の private リポジトリでは environment の secrets も使えない

**コード例**:
```yaml
# 設定: Settings → Environments → production
#   Deployment branches and tags: Selected branches and tags → main
#   Required reviewers: 担当者 / Prevent self-review: 有効
#   Allow administrators to bypass configured protection rules: 無効
jobs:
  deploy:
    runs-on: ubuntu-26.04
    environment: production   # Good: このジョブだけが production の secrets を読める
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - run: ./deploy.sh
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}

  # Bad: environment が無く、リポジトリの secrets を使う
  # deploy:
  #   steps:
  #     - run: ./deploy.sh
  #       env:
  #         DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

セルフホストの runner は、environment を使っても隔離されない。

**出典**:
- [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) (GitHub Docs、write 権限者は全シークレットを読める・required reviewers で Environment secrets を保護) ※2026-12-08に実際にfetch成功
- [Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) (GitHub Docs、Required reviewers / Prevent self-review / Deployment branches and tags / 管理者バイパス / Environment secrets とプラン制約) ※2026-12-08に実際にfetch成功
- [Branch Protectionだけでは防げない？Write権限侵害に備えるGitHub Actions多層防御](https://zenn.dev/nrkr/articles/d5daafce235b0c) (Zenn、write 権限侵害時に可能な操作の整理と、Environment secrets・起動条件・トークン権限・OIDC 信頼ポリシー・Rulesets の多層防御) ※2026-12-08に実際にfetch成功

**バージョン**: GitHub Actions（使える保護はプランと公開範囲で変わる）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 10. 定期実行は、遅れることと実行されないことを前提にする

`schedule` は時刻を保証しない。混みやすい毎時 0 分を避け、`timezone` を書き、手動でも起動できるようにする。
1 回抜けても次の実行で追いつけるよう、「前回からの分」ではなく「まだ処理していない分」を処理する。

**根拠**:
- 混んでいるときは遅れ、実行されないこともある。締め切りのある処理は、時刻を保証する外部の仕組みから `workflow_dispatch` を呼ぶ
- `timezone` を書かなければ UTC になる
- 日の欄の `*/3` は「3 日ごと」ではない。毎月 1 日から数え直すので、月末に間隔が崩れる。毎日動かし、処理するかどうかをジョブの中で決める
- 動くのは既定ブランチの最新のコミット。公開リポジトリでは、60 日間活動がないと自動で止まる

**コード例**:
```yaml
# Good
on:
  schedule:
    - cron: '23 4 * * *'
      timezone: 'Asia/Tokyo'
  workflow_dispatch:

# Bad: 混む時刻に動かし、月末に連日で動く
# on:
#   schedule:
#     - cron: '0 19 */3 * *'
```

**出典**:
- [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) (GitHub 公式 docs、`schedule` の遅延・ドロップ、`timezone`、DST の繰り下げ、60 日で無効化、最短 5 分) ※2026-12-16に実際にfetch成功
- [GitHub Actionsの */3 はなぜ月末にずれるのか：3暦日ごとの処理と実行漏れ対策](https://qiita.com/Tao-pyth/items/3862e32c02aed437c685) (Qiita、日付欄 `*/3` の月替わりのずれと、経過日数での枠判定・直近の未処理枠の回収。合成データでの判定検証) ※2026-12-16に実際にfetch成功

**バージョン**: GitHub Actions
**確信度**: 高
**最終更新**: 2026-12-30

---

### 11. `run:` でパイプを使うなら `shell: bash` を書き、前のコマンドの失敗を見逃さない

`shell` を書かないと、`npm test | tee test.log` はテストが失敗しても成功になる。`defaults.run.shell: bash` を書くと、途中の失敗でもステップが止まる。

**根拠**:
- 既定の bash は `-e` だけで動き、パイプの最後のコマンドしか見ない。`shell: bash` と書くと `pipefail` も付く
- `pipefail` を付けると、`grep` で 1 行も見つからないときも失敗になる。見つからなくてもよい行だけ、別に扱う
- `defaults.run` は、Composite Action の中には効かない。そちらは各ステップに `shell` を書く

**コード例**:
```yaml
# Good
defaults:
  run:
    shell: bash
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: $/.github/actions/setup
      - run: pnpm test | tee test.log
      # 見つからなくてもよい検索は、lint の結果と分けて扱う
      - run: |
          code=0
          pnpm lint > lint.log 2>&1 || code=$?
          grep "warning" lint.log || true
          exit "$code"

# Bad: shell の指定が無く、テストが失敗しても tee の成功で通る
#   - run: pnpm test | tee test.log
```

**出典**:
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) (GitHub 公式 docs、`shell` ごとの起動コマンドと fail-fast の既定) ※2026-12-23に実際にfetch成功
- [Metadata syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax) (GitHub 公式 docs、Composite Action の `runs.steps[*].shell`) ※2026-12-23に実際にfetch成功
- [AIが失敗に気づけない書き方を、AI自身が3回に1回していた](https://zenn.dev/husenn/articles/exit-code-hidden-by-pipe) (Zenn Oskra、`tail` / `tee` / `grep` につないだときの終了コードの比較と、`pipefail` の副作用) ※2026-12-23に実際にfetch成功

**バージョン**: GitHub Actions（Linux / macOS の runner）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 12. PR の検査結果は、どのコミットのものかを SHA で確かめる

`pull_request` で検査されるのは、PR の先端ではなく、取り込み先と合わせた仮のマージコミット。手元で通るテストが CI だけで落ちたら、`main` 側の変更との組み合わせを疑う。

**根拠**:
- 仮のマージを検査するから、競合は無いのに壊れる変更を見つけられる。片方で名前を変えた関数を、もう片方で呼んでいる場合など
- 落ちるからといって `ref` を PR の先端に変えると、その壊れ方が見えなくなる
- push した直後に届いた成功の通知は、1 つ前のコミットのものかもしれない。人やエージェントが「CI は通った」と報告するときは、SHA も添える
- API でマージするときは `sha` に PR の先端を渡す。確認した後に push されたコミットを取り込まずに済む
- ログが空の失敗は、ジョブが始まっていない。ステップが 0 件なら、`gh api repos/{owner}/{repo}/check-runs/<ジョブの ID>/annotations` で理由を読む。ランナーの空き不足なら、コードを直しても解決しない

**コード例**:
```yaml
on: pull_request
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      # Good: 既定のまま検査し、対象のコミットをログに残す
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - env:
          PR_HEAD: ${{ github.event.pull_request.head.sha }}
        run: echo "head=$PR_HEAD tested=$(git rev-parse HEAD)"
      - run: npm ci
      - run: npm test

      # Bad: main と合わせたときの壊れ方が見えない
      # - uses: actions/checkout@v7
      #   with: { ref: '${{ github.event.pull_request.head.sha }}' }
```

**出典**:
- [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) (GitHub 公式 docs、`pull_request` の `GITHUB_SHA` / `GITHUB_REF`) ※2026-12-24に実際にfetch成功
- [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks) (GitHub 公式 docs、必須チェックがどちらのコミットで判定されるか) ※2026-12-24に実際にfetch成功
- [REST API endpoints for pull requests](https://docs.github.com/en/rest/pulls/pulls) (GitHub 公式 docs、`mergeable` とマージ前後の `merge_commit_sha`、マージ時の `sha`) ※2026-12-24に実際にfetch成功
- [そのCIはどのコミットで通ったか。GitHubのPRで確かめる](https://zenn.dev/innovatelink/articles/github-ci-check-commit) (Zenn InnovateLink、`gh api` で SHA とチェックを照合する手順) ※2026-12-24に実際にfetch成功
- [REST API: check runs](https://docs.github.com/en/rest/checks/runs#list-check-run-annotations) (GitHub 公式、注釈の取得) ※2026-12-31 確認

**バージョン**: GitHub Actions（`pull_request`）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 13. リリースとデプロイのジョブは、OS と道具の版を指定する

`ubuntu-latest` の指す先は GitHub が切り替える。環境が変わると困るジョブは `ubuntu-26.04` のように書き、Node.js などは `setup-*` で入れる。

**根拠**:
- 切り替えは 1〜2 か月かけて進む。その間は、同じコミットを再実行しても違う環境で動くことがある
- 切り替わると、入っている道具の版が変わり、消えるものもある。使うコマンドは自分でインストールする
- 版を指定しても、中のソフトウェアは毎週更新される。指定した版の提供もいずれ終わるので、定期的に上げる
- 差分がないのに落ちたら、再実行の前に、ログの "Set up job" で前回と同じ環境かを見る

**コード例**:
```yaml
jobs:
  # Good
  release:
    runs-on: ubuntu-26.04
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          package-manager-cache: false   # リリースのビルドではキャッシュを使わない
      - run: npm ci
      - run: npm run build

  # Bad: OS も Node.js も、runner の既定しだいで変わる
  # release:
  #   runs-on: ubuntu-latest
  #   steps:
  #     - uses: actions/checkout@v7
  #     - run: npm ci && npm run build
```

PR の検査は `ubuntu-latest` のままでもよい。新しい環境での問題に早く気づける。

**出典**:
- [actions/runner-images README](https://github.com/actions/runner-images/blob/main/README.md) (GitHub 公式、ラベルとイメージの対応・`-latest` の移行の進め方・サポート方針) ※2026-12-26に実際にfetch成功
- [Ubuntu 26.04](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2604-Readme.md) / [Ubuntu 24.04](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md) のイメージ一覧 (GitHub 公式、入っているツールと版の比較) ※2026-12-26に実際にfetch成功

**バージョン**: GitHub ホストの runner（2026-12 時点で `ubuntu-latest` は Ubuntu 26.04）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 14. 手動実行のチェックボックスは `inputs.*` で読む

`workflow_dispatch` の boolean は `inputs.deploy` で読む。`github.event.inputs.deploy` は文字列なので、チェックを外しても `if:` では真になる。

**根拠**:
- `github.event.inputs` の値はすべて文字列。`'false'` は空ではないので真と扱われ、外したはずのデプロイや削除が動く
- `inputs` なら boolean のまま渡る。文字列のほうを使うなら `== 'true'` と比べる
- 本番の処理をつなぐ前に、ログを出すだけのジョブで、チェックあり・なしの両方を試す

**コード例**:
```yaml
on:
  workflow_dispatch:
    inputs:
      deploy:
        description: 本番へデプロイする
        type: boolean
        default: false
jobs:
  deploy:
    # Good
    if: ${{ inputs.deploy }}
    # Bad: 'false' という文字列も真になり、いつも動く
    # if: ${{ github.event.inputs.deploy }}
    runs-on: ubuntu-26.04
    steps:
      - run: echo "deploy"
```

**出典**:
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) (GitHub 公式 docs、`inputs` と `github.event.inputs` の型の違い) ※2026-12-28に実際にfetch成功
- [Evaluate expressions in workflows and actions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions) (GitHub 公式 docs、偽と扱われる値) ※2026-12-28に実際にfetch成功

**バージョン**: GitHub Actions
**確信度**: 高
**最終更新**: 2026-12-30

---
