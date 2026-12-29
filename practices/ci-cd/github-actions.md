# GitHub Actions のベストプラクティス

フロントエンドの CI で「速く・確実に・安全に」回すための GitHub Actions 設計。

## ルール

### 1. 標準パイプラインを `ci.yml` 1 本に集約する

`typecheck` / `lint` / `test` / `build` の 4 ステップを `.github/workflows/ci.yml` に集約し、PR で必ず実行する。
ワークフローを細分化しすぎず、最小限のジョブで保守性を保つ。短いチェックは 1 ジョブの中で順に実行し、checkout と依存インストールを 1 回で済ませる（Rule #14）。
Next.js 16 以降は `next build` が lint を実行せず `next lint` も削除されたため、`lint` ステップは `eslint`（または Biome）を直接呼ぶ独立したステップとして残す。

**根拠**:
- 細かい workflow file が増えると保守不能になる（同じセットアップを毎回書く）
- 1 ファイルで全ジョブを管理すると node セットアップ・cache キーなどの共通化が容易
- ジョブを分けるとジョブ数だけ checkout と依存インストールが重複し、課金も 1 分未満切り上げでジョブごとに積み上がる（Rule #12）
- ジョブ間の依存（`needs:`）で並列化と直列化を制御できる
- テストコマンドを `python3 scripts/test_sample.py || true` のように書き換えると、テストが落ちても右側の `true` が成功してステップが緑になり、失敗が CI に届かない、と報告されている。`ci.yml` の `test` / `typecheck` / `lint` ステップには `|| true` や `continue-on-error: true` を付けず、ゲートとして残したいステップは意図せず緑にならないかをレビューで確認する
- Next.js 16 では `next lint` が削除され、`next build` は lint を実行しなくなった（`next.config` の `eslint` オプションも削除）。`build` が通れば lint も済んだという前提の CI は lint を素通りする。移行は公式 codemod（`npx @next/codemod@canary next-lint-to-eslint-cli .`）か、`"lint": "eslint"` への書き換えで行う。v16 で `next lint` を呼ぶと `Invalid project directory provided, no such directory: .../lint` という原因の分かりにくいエラーになる、と報告されている
- failed run の調査も 1 ファイル内なら追いやすい

**標準テンプレート**（pnpm + Node セットアップは Composite Action に切り出して共通化する）:

```yaml
# .github/actions/setup/action.yml — Install pnpm, Node, deps
name: Setup
description: Install pnpm, Node.js and dependencies
runs:
  using: composite
  steps:
    - uses: actions/setup-node@v7
      with: { node-version: 24 }
    # 実運用ではサードパーティ action を SHA でピン留めする（Rule #9）
    # pnpm/setup は pnpm v11+ 専用。pnpm のバージョンは package.json の packageManager から読む
    # setup-node の cache: pnpm は pnpm が先に PATH にないと失敗するため、store のキャッシュは pnpm/setup 側で行う
    - uses: pnpm/setup@v3
      with: { node-version-file: false, cache: true, install: false }   # Node は setup-node に任せ、install は次で明示する
    - shell: bash
      run: pnpm install --frozen-lockfile
```

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  # Good: 4 ステップを 1 ジョブで順に実行し、セットアップを 1 回にまとめる
  # Bad: typecheck / lint / test / build を別ジョブにして、セットアップを 4 回繰り返す
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: ./.github/actions/setup
      - run: pnpm typecheck
      - run: pnpm lint
      - run: pnpm test --reporter=verbose
      - run: pnpm build
        env:
          NEXT_PUBLIC_APP_URL: https://example.com
```

テストやビルドが長くなり、並列化で縮む時間が重複するセットアップ（checkout + install）の時間を上回ったときだけ、そのジョブを分ける（シャーディングは Rule #10）。分けた場合も setup は Composite Action を使い、`actions/setup-node` / `pnpm/setup` / `pnpm install` の 3 ステップを各ジョブに直書きしない。`actions/cache` を使う場合も Composite Action 内に取り込む。

**判断軸**:
- ワークフローは「トリガー × デプロイ先」で分ける
  - `ci.yml`: PR・push の検証
  - `deploy-staging.yml`: staging デプロイ（main ブランチ）
  - `release.yml`: タグ作成・本番リリース
  - `nightly.yml`: スケジュールジョブ（依存監査・E2E 等）
- 同じトリガーで複数 workflow を分けない（並列実行の依存管理が困難）。ただし次の場合は別 workflow にしてよい
  - 必要な `permissions` が違う（例: PR にコメントする `bundle-size.yml`（Rule #5）は `pull-requests: write` が要るが、`ci.yml` は `contents: read` だけで済む）
  - トリガーの `types` や `paths` が違う（例: PR タイトルの lint は `edited` でも動かす `lint-pr-title.yml`（`practices/dx/code-review.md` #1））
  - 秘密情報を扱う処理を信頼できないコードの実行から分離する（Rule #6 の二分割パターン）

**出典**:
- [GitHub Actions: Workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions) (GitHub Docs)
- [GitHub: Composite actions](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action) (GitHub Docs)
- [pnpm/setup](https://github.com/pnpm/setup) (pnpm 公式、v3 は pnpm v11+ 専用。`cache` / `install` / `node-version-file` 入力。pnpm 10 以前は `pnpm/action-setup` を使う) ※2026-10-25 確認
- [CIに載っているテストが、落ちても緑だった](https://zenn.dev/miyakona/articles/ci-tests-failure-propagation) (Zenn miyakona、`|| true` / `continue-on-error: true` で失敗が CI に届かなくなる例。単一の個人記事のため補足根拠) ※2026-10-31 fetch
  > "テストは走ります。ただ、落ちても右側のtrueが成功するため、ステップは緑です。"
  > (同記事、冒頭の `python3 scripts/test_sample.py || true` の例)
- [Next.js Docs: How to upgrade to version 16](https://nextjs.org/docs/app/guides/upgrading/version-16#next-lint-command) (Next.js 公式、`next lint` の削除・`next build` が lint を実行しない・codemod) ※2026-11-19 fetch
  > "The next lint command has been removed. Use Biome or ESLint directly. next build no longer runs linting."
  > (セクション "next lint Command")
- [Next.js 16 で next lint が「no such directory」になる／middleware.ts はまだ動く](https://qiita.com/kai_kou/items/8214f1d5791c9e9d741d) (Qiita kai_kou、16.3.1 で `next lint` がディレクトリ名として解釈されるエラーの実測と `"lint": "eslint"` への書き換え) ※2026-11-19 fetch
  > "「lint というディレクトリがない」と言われます。"
  > (セクション "1. next lint は、エラーメッセージが原因を隠す")

**バージョン**: GitHub Actions（例は Node 24、pnpm 11、actions/checkout v7 / actions/setup-node v7 / pnpm/setup v3）。lint を独立させる注意は Next.js 16+
**確信度**: 高
**最終更新**: 2026-11-19

---

### 2. `concurrency` で同じブランチの古い実行を自動キャンセル

PR で連続 push した時に古い CI run をキャンセルする `concurrency:` 設定を入れる。
無駄な CI 実行時間を削減し、フィードバックを速くする。

**根拠**:
- PR で 5 回連続 push すると最初の 4 回の CI run は無意味（最終結果しか見ない）
- `concurrency.cancel-in-progress: true` で自動的に古い run をキャンセル
- main ブランチや release タグでは実行中の run をキャンセルしない
- `cancel-in-progress: false` でも、同じグループで待機（pending）できるのは既定で 1 件だけ。新しい run が来ると既存の pending は置き換えられる（キャンセルされる）ため、「全 run が順に実行される」わけではない
- 全 run を順に実行したい場合は `queue: max` を指定する（pending を最大 100 件まで保持し、超えた分はキャンセル。`cancel-in-progress: true` との併用は workflow の検証エラーになる）
- 待機中の run は起動（dispatch）順ではなく、concurrency group で待ち始めた時刻の FIFO で処理され、順序は保証されない（公式）。検証ジョブの所要時間がずれると、古いコミットの deploy が新しいコミットの deploy を置き換える（既定の `queue: single`）か、その後ろに並んで（`queue: max`）最後に走る。ブランチの最新状態に揃えればよい静的サイト等では、deploy ジョブが順番を得てから checkout する時点でブランチ先端を取り直し、検証してから配信する方式が報告されている（承認済み SHA だけを配るリリースには使わない）
- pending の置き換えで途中の run は実行されないため、変更パスを見て反映対象を絞るデプロイは「今回の push の前後」ではなく「最後に反映が成功したコミット」から差分を取る。起点が取れない・祖先関係を確認できないときは差分を空とみなさず全系統を対象にする、と報告されている
- GitHub Actions の billing は run-minute 課金なので、cancel は直接コスト削減

**設定例**:
```yaml
# Workflow レベル
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

# main / release では cancel しない
# pull_request では cancel する
```

**`group:` のキー設計**:
```yaml
# パターン 1: workflow + ref（最も一般的）
group: ${{ github.workflow }}-${{ github.ref }}

# パターン 2: workflow + PR 番号（PR 専用ワークフロー）
group: ${{ github.workflow }}-pr-${{ github.event.pull_request.number }}

# パターン 3: deployment 排他制御（同じ環境への並行デプロイを防止）
group: deploy-${{ inputs.environment }}
cancel-in-progress: false  # 実行中のデプロイは止めない。待機できるのは最新の 1 件だけ
```

**ジョブレベルの concurrency**:
```yaml
jobs:
  deploy:
    concurrency:
      group: deploy-production
      cancel-in-progress: false  # 実行中の production デプロイは中断しない
      # 既定（queue: single）では、待機中の run は後から待機に入った run に置き換わる。順序は待機開始時刻順で、push 順ではない
      # 全コミットを順にデプロイしたい場合だけ queue: max にする（最大 100 件。cancel-in-progress: true とは併用不可）
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh
```

**よくある失敗**:
- main への push にも `cancel-in-progress: true` を適用 → 連続 push で実行中の検証がキャンセルされ、どのコミットで壊れたか追えなくなる
- `cancel-in-progress: false` なら全 run が順に実行されると思い込む → 待機できるのは 1 件だけで、間の run はキャンセルされる
- 直列化した deploy で各 run が「自分の run のコミット」を配る → 検証の終わる順が逆転すると、古いコミットが最後に配信される（`queue: max` でも防げない）
- group キーが PR 単位でない → 別 PR が同じグループに入ってお互いキャンセル
- production デプロイで cancel → 中途半端なデプロイ状態が残る
- 連続 push のデバウンスを `cancel-in-progress: true` に任せる → キャンセルされた run の conclusion は `cancelled` で、コミット一覧のチェックアイコンでは失敗と同じ赤い ✕ に見えると報告されている。コミット一覧を健全性の指標に使うなら、待機後に `gh api repos/$GITHUB_REPOSITORY/commits/main --jq .sha` で自分のコミットが最新か確かめ、追い越されていたら exit 0 で終える形にする

**判定の原則**:
| シチュエーション | cancel-in-progress |
|---|---|
| PR の検証（typecheck / test 等） | `true` |
| main ブランチへの merge 後の検証 | `false`（実行中は止めない。全 run を残すなら `queue: max`） |
| production デプロイ | `false`（中断しない） |
| preview deploy | `true`（最新のみ） |
| release ワークフロー（タグ作成） | `false` |

**出典**:
- [GitHub: Workflow concurrency](https://docs.github.com/en/actions/using-jobs/using-concurrency) (GitHub Docs)
- [Why GitHub shows a red X on commits whose deploys succeeded: cancel-in-progress](https://dev.to/mohamedgado/why-github-shows-a-red-x-on-commits-whose-deploys-succeeded-cancel-in-progress-9c2) (dev.to mohamedgado、cancel でデバウンスするとコミットに赤い ✕ が並ぶ事例と、キャンセルせず exit 0 で終える代替) ※2026-11-26 fetch
  > "A GitHub Actions run cancelled by concurrency: cancel-in-progress: true puts a red X on its commit, the same mark a failed run gets."
  > (セクション 冒頭)
- [Control the concurrency of workflows and jobs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) (GitHub Docs、pending は既定で 1 件・`queue: max` は最大 100 件・`cancel-in-progress: true` と併用不可・待機開始時刻の FIFO で順序は保証されない) ※2026-10-25 確認、2026-11-30 fetch
  > "Jobs or workflow runs in the same concurrency group are processed in first-in-first-out (FIFO) order according to the time each one started waiting on the concurrency group, not the time each workflow was dispatched."
- [本番deployを直列化しても、古いコミットが最後に来る](https://zenn.dev/miyakona/articles/serialized-deploy-ships-branch-tip) (Zenn miyakona、直列化後も古いコミットが最後に配信される経路と、順番を得た時点でブランチ先端を配る方式) ※2026-11-30 fetch
  > "deployがgroupの順番を得た後、checkoutする時点で先端を選びます。"
  > (セクション "先端を取り直すのは、deployの順番が来てから")
- [変更を絞るdeployは、何からの差分を取るか](https://zenn.dev/miyakona/articles/deploy-diff-from-last-success) (Zenn miyakona、置き換えられた run の変更が差分から漏れる例と、最後の成功コミットを起点にする判定) ※2026-12-07 fetch
  > "まず最後に反映が成功したコミットを起点にします。起点が分からない場合は全系統を選びます。"
  > (セクション 冒頭)

**バージョン**: GitHub Actions
**確信度**: 高
**最終更新**: 2026-12-07

---

### 3. `actions/cache` で `node_modules` と Next.js キャッシュを永続化する

`pnpm` の store・Next.js の `.next/cache` を CI run 間で再利用し、ビルド時間を 30-70% 短縮する。
`actions/setup-node` の `cache:` オプションだけでは Next.js キャッシュが取れない。

**根拠**:
- `pnpm install --frozen-lockfile` も 30-60 秒かかる。キャッシュで 5 秒に短縮
- Next.js は `.next/cache` にビルドキャッシュを保存する（16.3 以降の既定の Turbopack ビルドは `.next/cache/turbopack`）。公式ブログの計測ではキャッシュありでコンパイルが 1.4〜5.5 倍速くなった（中身と効果は `practices/ci-cd/build-cache.md` #2）
- `actions/setup-node` の `cache:`（pnpm 11 で `pnpm/setup` を使う場合はその `cache: true`）は依存パッケージのみ。Next.js キャッシュは別途設定
- Turborepo / Nx を使う場合は Turbo / Nx のリモートキャッシュも併用（[build-cache.md](./build-cache.md) 参照）

**設定例**（依存は setup 系 action のキャッシュ、それ以外は `actions/cache` で保存する）:
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }

      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      - uses: pnpm/setup@v3                # 実運用では SHA でピン留めする（Rule #9）
        with:
          node-version-file: false
          cache: true                      # ← pnpm store のキャッシュ
          install: false

      # Next.js の .next/cache は build-cache.md #2 の actions/cache ステップをここに置く
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
```

Next.js キャッシュの `path` / `key` / `restore-keys` は `practices/ci-cd/build-cache.md` #2、キャッシュキーの設計（lockfile ハッシュ + ソースハッシュ、`hashFiles` のパターンの書き方）は同 #3、TypeScript / ESLint のインクリメンタルキャッシュは同 #4 を参照。

**Playwright ブラウザのキャッシュ**:
```yaml
- uses: actions/cache@v6
  id: playwright-cache
  with:
    path: ~/.cache/ms-playwright
    key: ${{ runner.os }}-playwright-${{ hashFiles('**/pnpm-lock.yaml') }}

- if: steps.playwright-cache.outputs.cache-hit != 'true'
  run: pnpm exec playwright install --with-deps
```

**キャッシュサイズの上限**:
- GitHub Actions: リポジトリあたり 10GB（古いキャッシュは LRU で削除）
- 大きすぎるキャッシュ（Playwright 等）は run 別に切り分ける

**出典**:
- [GitHub: Caching dependencies](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows) (GitHub Docs)
- [Next.js Docs: CI Build Caching](https://nextjs.org/docs/app/guides/ci-build-caching) (Next.js 公式) ※2026-10-25 確認
- [Next.js Docs: turbopackFileSystemCache](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache) (Next.js 公式、`next build` のキャッシュは v16.3.0 から既定で `.next/cache/turbopack` に保存) ※2026-10-25 確認

**バージョン**: actions/cache v6 / actions/setup-node v7
**確信度**: 高
**最終更新**: 2026-10-25

---

### 4. Matrix で Node.js バージョン・OS を限定的に実行する

`matrix:` でテスト対象 Node.js バージョン・OS を並列実行する。
ただし「すべての OS × すべての Node バージョン」は CI 時間を浪費するため、PR では最小構成・main / nightly で全構成にする。

**根拠**:
- ライブラリはサポート期間内の複数 Node.js バージョン（例: 22 / 24）でテストすべき
- アプリは LTS 1 バージョンに固定するのが現実的
- Windows / Linux でテストすると path 区切り・改行コード差で発見できるバグがある
- 並列ジョブ数は GitHub Actions の billing に影響（private リポジトリの標準 runner は 1 分あたり Linux 2-core $0.006 / Windows $0.010 / macOS $0.062。macOS は Linux の約 10 倍）
- `matrix.include` に `condition:` のようなキーを書いても、matrix の変数が 1 つ増えるだけで条件にはならない。どこからも参照されないため、追加した OS・バージョンのジョブが全 PR で静かに実行される。イベントで構成を変えるときは `fromJSON` で matrix 自体を切り替える

**Matrix 設定**:
```yaml
jobs:
  test:
    strategy:
      fail-fast: false
      matrix:
        # Bad: include の要素に condition: ${{ github.ref == 'refs/heads/main' }} を書く（条件として評価されない）
        # Good: イベントに応じて matrix の値そのものを切り替える
        # PR では Linux のみ、main への push と nightly（schedule）では macOS / Windows を追加する
        os: ${{ fromJSON(github.event_name == 'pull_request' && '["ubuntu-latest"]' || '["ubuntu-latest","macos-latest","windows-latest"]') }}
        # nightly だけ Node 22 も検証する
        node: ${{ fromJSON(github.event_name == 'schedule' && '[22, 24]' || '[24]') }}

    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: actions/setup-node@v7
        with: { node-version: '${{ matrix.node }}' }
      - uses: pnpm/setup@v3                # 実運用では SHA でピン留めする（Rule #9）
        with: { node-version-file: false, cache: true, install: false }
      - run: pnpm install --frozen-lockfile
      - run: pnpm test
```

テストスイートの並列分割（シャーディング）による高速化は Rule #10 を参照。

**コスト計算（GitHub 公式の runner 単価、private リポジトリ）**:
- Linux 2-core: $0.006 / 分
- Windows 2-core: $0.010 / 分（Linux の約 1.7 倍）
- macOS 3/4-core: $0.062 / 分（Linux の約 10 倍）
- 公開リポジトリの標準 runner は無料。課金はジョブごとに 1 分未満を切り上げる（Rule #12）
- `pnpm/setup@v3` は pnpm v11 の Intel macOS（`darwin-x64`）向けバイナリがないため、Intel の macOS runner では pnpm v12 以降が必要

「全 OS でテスト」は明確な理由がある時だけ。フロントエンドアプリは通常 Linux のみで十分。

**Self-hosted runner**:
- 大規模リポジトリ・特殊環境では self-hosted runner を使う
- セキュリティ上の理由から、public リポジトリでは推奨しない（OSS 攻撃の経路になる）
- 設定: `runs-on: self-hosted` または `runs-on: [self-hosted, linux, x64]`

**出典**:
- [GitHub: Using a matrix](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs) (GitHub Docs)
- [GitHub Actions: Billing](https://docs.github.com/en/billing/managing-billing-for-github-actions/about-billing-for-github-actions) (GitHub Docs)
- [Actions runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing) (GitHub Docs、runner 種別ごとの 1 分あたり単価とジョブ単位の切り上げ) ※2026-10-25 確認

**バージョン**: GitHub Actions
**確信度**: 高
**最終更新**: 2026-10-25

---

### 5. PR コメントで成果物（カバレッジ・bundle size）を可視化する

CI 結果（テストカバレッジ・bundle size 差分・Lighthouse スコア）を PR コメントに自動投稿する。
ダッシュボードを見に行く必要がない UX で運用する。

**根拠**:
- PR レビュー時に「数値が改善 / 悪化したか」を即座に把握できる
- 別ツールに飛ばずコンテキストスイッチを最小化
- 数値の経緯がコメント履歴として残り、後から「なぜここで悪化したか」を追える
- bundle size の悪化検出は performance regression を未然に防ぐ最も効果的な防衛策

PR にコメントするジョブには `permissions: pull-requests: write`（checkout するなら `contents: read` も）を明記する。Rule #6 のとおりトップレベルを `permissions: {}` や read-only にしていると、書かない限り 403 になる。以下はステップの抜粋で、サードパーティ action は実運用では SHA でピン留めする（Rule #9）。

**Bundle Size Analyzer**:
- `vio/bundle-stats-action` は最終リリースが 2022 年の v1.3.4 で、`runs.using: node16` のまま（Rule #15）。入力も `webpack-stats-path`（webpack の stats ファイル）を前提とするため、採用する場合は保守状況と入力を action.yml で確認する。ここでは次の自前投稿を基本にする

**自前で bundle size を投稿**:
```yaml
# .github/workflows/bundle-size.yml（ジョブに permissions: { contents: read, pull-requests: write }）
- name: Build
  run: pnpm build

- name: Calculate bundle size
  id: size
  run: |
    SIZE=$(du -sk .next/static/chunks/ | cut -f1)
    echo "size_kb=$SIZE" >> $GITHUB_OUTPUT

- name: Comment PR
  uses: actions/github-script@v9
  with:
    script: |
      const size = ${{ steps.size.outputs.size_kb }};
      const body = `📦 Bundle size: **${size} KB** (chunks)`;
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body
      });
```

**Lighthouse CI**:
```yaml
- name: Lighthouse CI
  uses: treosh/lighthouse-ci-action@v12
  with:
    urls: |
      ${{ steps.deploy.outputs.preview-url }}
    uploadArtifacts: true
    temporaryPublicStorage: true
    runs: 3
    configPath: ./.lighthouserc.js
```

```js
// .lighthouserc.js
module.exports = {
  ci: {
    assert: {
      assertions: {
        'categories:performance': ['error', { minScore: 0.9 }],
        'categories:accessibility': ['error', { minScore: 0.95 }],
        'categories:best-practices': ['warn', { minScore: 0.9 }],
        'categories:seo': ['warn', { minScore: 0.9 }],
      },
    },
  },
};
```

**Test Coverage**（Vitest の場合）:
```yaml
- name: Test with coverage
  # Bad: --reporter=json-summary はテスト reporter の指定になり、カバレッジの出力形式は変わらない
  # Good: カバレッジの形式は --coverage.reporter で指定する（json-summary と、ファイル別表示用の json）
  run: pnpm vitest run --coverage --coverage.reporter=json-summary --coverage.reporter=json

- name: Coverage report
  if: always()
  # Jest 用の ArtiomTr/jest-coverage-report-action ではなく、Vitest の出力を読む action を使う
  uses: davelosert/vitest-coverage-report-action@v2
  with:
    json-summary-path: ./coverage/coverage-summary.json
    json-final-path: ./coverage/coverage-final.json
```

**よくある PR コメント追加項目**:
- Bundle size（chunks / pages / static）
- Test coverage（line / branch / statement）
- Lighthouse スコア（performance / a11y）
- TypeScript エラー数
- ESLint warning 数
- Visual regression（Chromatic / Percy のリンク）
- Preview URL

**コメント更新（再 push 時）**:
```yaml
- name: Comment PR
  uses: marocchino/sticky-pull-request-comment@v3
  with:
    header: bundle-size                # 同じ header で更新（コメント増殖を防止）
    message: |
      📦 **Bundle size**: 1.2 MB (+15 KB)
      ✅ **Tests**: 1,234 passed
      📊 **Coverage**: 85.3%
```

**出典**:
- [Lighthouse CI Action](https://github.com/treosh/lighthouse-ci-action) (treosh)
- [Bundle Stats Action](https://github.com/vio/bundle-stats-action) (vio、action.yml で入力と `node16` ランタイムを確認) ※2026-10-25 確認
- [sticky-pull-request-comment](https://github.com/marocchino/sticky-pull-request-comment) (marocchino)
- [vitest-coverage-report-action](https://github.com/davelosert/vitest-coverage-report-action) (davelosert、Vitest の `json-summary` / `json` を読む) ※2026-10-25 確認

**バージョン**: GitHub Actions
**確信度**: 高
**最終更新**: 2026-10-25

---

### 6. `pull_request_target` + フォーク checkout の組み合わせを避け、二分割パターンで安全に PR を処理する

外部フォークからの PR を `pull_request_target` + フォーク checkout で処理すると、信頼できないコードが secrets にアクセスできる状態で実行されてしまう。
Cache Poisoning を利用して本番環境を汚染される（「PR を出しただけで汚染」）リスクがある。
解決策は「信頼できないコードの実行」と「secrets を使う処理」をワークフローレベルで分離すること。

**根拠**:
- `pull_request_target` はデフォルトブランチのコンテキストで実行されるが、`actions/checkout` でフォーク側のコードを取得するとその制限が無効になる
- CI cache はワークフロー間で共有されるため、悪意あるコードがキャッシュを汚染→後続ビルドに混入
- npm supply chain 攻撃解説（Zenn 2026-05-15）でも「GitHub Actions の `pull_request_target` を避けるべき」と明記
- OWASP GitHub Actions Security Cheat Sheet でも同パターンを危険と指摘
- 2026-12-02 から、Actions のイベントポリシーを持たない公開リポジトリでは GitHub の既定ポリシーが `pull_request_target` のワークフローをブロックする（公式 docs。GA 前から既定ポリシーの対象だったリポジトリで enforce。private / internal は対象外と報告されている）。ブロックされた run はジョブが始まらず Startup failure になると報告されている。`pull_request` へ書き換える前に、本当に `pull_request_target` が必要か（ラベル付け・コメントなどフォークのコードを実行しない用途か）を判断し、残すなら明示的に許可するイベントポリシーを作る。policy insights で影響する run を確認できる。許可するときは `pull_request_target` をリポジトリ全体に開けず、ポリシーの対象を監査済みのワークフローファイルだけに絞る（公式: ポリシーは特定のワークフローのパスに限定できる）。同イベントの run はデフォルトブランチのキャッシュを読み取り専用で扱う（公式）
- `actions/checkout` v7 が既定で拒否するのは、フォーク PR の ref を `actions/checkout` で取得する場合だけ。`run:` の `git fetch` / `gh pr checkout` や、フォークの run が上げた artifact の実行は対象外（公式）。`pull_request_target`・`workflow_run`・`issue_comment` のワークフローは `run:` の中身もレビューする
- Grafana Labs の実インシデント（2026-05）では単一のアクセストークン奪取からリポジトリ全体が流出した。攻撃者が狙うのは「コード本体」ではなく「コードに触れる権限を持ったトークン」であり、`GITHUB_TOKEN` の過剰な権限付与・長期間有効な PAT・サードパーティ Action の未ピン留めが複合的な侵害経路になる

**危険なパターン（避けること）**:
```yaml
# ❌ BAD: pull_request_target + フォーク checkout の組み合わせ
on:
  pull_request_target:

jobs:
  comment:
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}  # ← フォーク側コードを取得
          # checkout v7 以降はこの組み合わせを既定で拒否する。allow-unsafe-pr-checkout: true で解除できるが、解除しない
      - run: pnpm build  # ← 信頼できないコードを secrets のある環境で実行 ← 危険
      - uses: actions/github-script@v9
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

**安全な二分割パターン（推奨）**:
```yaml
# ワークフロー 1: 信頼できないコードを secrets なし環境でビルド
name: Build (Untrusted)
on:
  pull_request:   # ← pull_request_target ではなく pull_request を使う

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: ./.github/actions/setup   # Rule #1 の Composite Action（pnpm + Node + install）
      - run: pnpm build
      - uses: actions/upload-artifact@v7
        with:
          name: build-result
          path: ./dist

---
# ワークフロー 2: ビルド結果を使った secrets 処理は別ワークフローで
name: Comment (Trusted)
on:
  workflow_run:
    workflows: ["Build (Untrusted)"]
    types: [completed]

permissions: {}

jobs:
  comment:
    if: github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    permissions:
      actions: read          # 別 run の artifact を取得するのに必要
      pull-requests: write   # PR へのコメント
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: build-result
          run-id: ${{ github.event.workflow_run.id }}
          github-token: ${{ secrets.GITHUB_TOKEN }}  # 別 run から取得するときは必須（省略すると現在の run を探す）
      - uses: actions/github-script@v9
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}  # ← secrets はここだけで使う
          script: |
            // PR にコメントを投稿する処理（artifact の中身は信頼できない入力として扱い、実行しない）
```

**判断軸（いつ二分割が必要か）**:
| ケース | 対処 |
|---|---|
| 外部フォークの PR で secrets を使いたい | 二分割パターン必須 |
| 自分のブランチからの PR のみ | `pull_request` トリガーで OK |
| Bot PR (Renovate/Dependabot) | secrets 露出しないよう `pull_request` のまま |
| ラベル起動（trusted PR のみ） | `pull_request_target` + `if: github.event.pull_request.user.login == 'dependabot[bot]'` で制限可 |

**Dependabot PR に Claude Code Action で AI レビューを行う場合の安全パターン**:

`pull_request_target` + PR 作成者（`github.event.pull_request.user.login`）が `dependabot[bot]` という条件で、外部コードの任意実行なしに Dependabot PR へのコメント権限を取得できる。`github.actor` は「その run を起こした人」で、PR 作成者とは限らない（人が再実行すると変わる）ため、作成者で判定する。AI エージェントには `claude_args` の `--allowedTools` で権限を最小化し、任意シェルコマンド実行を防ぐ。

```yaml
# .github/workflows/dependabot-review.yml
on:
  pull_request_target:
    types: [opened]

permissions: {}   # デフォルトで全権限を拒否

jobs:
  review:
    # Dependabot が作成した PR のみに限定
    if: github.event.pull_request.user.login == 'dependabot[bot]'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      id-token: write        # claude-code-action が GitHub App のトークンを取得するのに使う
    steps:
      # pull_request_target の既定はベースブランチの checkout（PR 側のコードは取得しない）
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: anthropics/claude-code-action@v1   # 実運用では SHA でピン留めする（Rule #9）
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          # Bot が起こしたイベントは既定で拒否されるため、Dependabot だけ明示的に許可する
          allowed_bots: 'dependabot[bot]'
          prompt: |
            REPO: ${{ github.repository }}
            PR NUMBER: ${{ github.event.pull_request.number }}
            この依存更新 PR の差分を読み、破壊的変更の有無と確認すべき点を gh pr comment で報告してください。
          # v1 に allowed_tools 入力はない（渡してもランナーが Unexpected input(s) の警告を出すだけで無視される）。ツールは claude_args で指定する
          # --allowedTools は確認なしで使えるツールの追加で、許可リストではない。WebFetch は指定しなくても一部のドキュメント用ドメインを
          # 確認なしで取得できるため、--disallowedTools で外す（リリースノート等に仕込まれたプロンプトインジェクションの経路になる）
          claude_args: |
            --allowedTools "Bash(gh pr comment:*),Bash(gh pr diff:*),Bash(gh pr view:*),Read,Grep,Glob"
            --disallowedTools "WebFetch,WebSearch"
```

キーポイント:
- `permissions: {}` をワークフロー冒頭に置き、すべての権限をデフォルト拒否にする
- `github.event.pull_request.user.login == 'dependabot[bot]'` で Dependabot 以外が作成した PR を排除し、`allowed_bots` で Dependabot だけを許可する
- `--allowedTools` は承認なしで実行してよい呼び出しの事前承認で、`Bash(gh pr comment:*)` のようにサブコマンド単位で書く（`Bash` だけを書くと全シェルコマンドが承認なしで実行される）。任意の `bash` 実行が止まるのは、事前承認に一致しない呼び出しを次の項目のとおり非対話の実行が拒否するため
- `prompt` を渡す自動実行（agent モード）では、action はツールを追加しない。Claude Code の既定（`default` モード）のまま動くため、承認が要る呼び出しは `--allowedTools` に一致しない限り拒否される。一方、承認が要らない呼び出し（作業ディレクトリ内の Read / Grep / Glob、`ls`・`cat`・読み取り系の `git` などの組み込みの読み取り専用コマンド、組み込みのドキュメント用ドメインへの WebFetch）は `--allowedTools` に書かなくても実行される。使わせたくないツールは `--disallowedTools` にツール名で書いて外す
- `pull_request_target` のジョブは secrets を持つ。PR 本文や依存の changelog は外部から書き込めるため、外部へ通信するツール（`WebFetch` 等）は `--disallowedTools` で外し、出力先も PR コメントに限る
- PR 側のコードを checkout して Claude を動かす構成にはしない。非対話の Claude Code（`claude -p`。claude-code-action も内部で非対話実行する）は、リポジトリの `.claude/settings.json` の hooks や `.mcp.json` のサーバーを信頼確認なしで実行するため、PR に仕込まれたそれらが secrets を持つジョブでの任意コード実行の経路になる（`practices/ai-agent/claude-code.md` #11・#13）
- **`schedule` トリガーで毎朝 Claude Code を自律実行させる場合も同じ最小権限原則が要る**: `prompt` に「PRにコメントして」と書くだけでは投稿権限は付与されない。`--allowedTools` で `Bash(gh pr comment:*)` 等を明示しないと、実行はされてもコメント投稿だけ失敗する。また `anthropic_api_key`（またはジョブの `env.ANTHROPIC_API_KEY`）を残したまま `claude_code_oauth_token`（サブスクリプション）を足すと、API キーが優先される（非対話の実行では API キーがあれば必ず使う）ため、従量課金のまま動き続ける。切り替え時は API キーの指定と旧 secrets を削除する

**出典（cron/自律実行での追加知見）**:
- [GitHub ActionsにClaude Codeを組み込んで、PRに自動コードレビューを付ける](https://zenn.dev/virtualcraft/articles/claude-code-github-actions-review) (Zenn jmurayama、`prompt` だけでは投稿権限が付かず `--allowedTools` の明示が必須) ※2026-07-08に実際にfetch成功
- [APIキーなしでClaude CodeをGitHub Actionsで動かして、毎朝勝手に働かせてみた](https://qiita.com/ktdatascience/items/40d86c446779975615c1) (Qiita ktdatascience、OAuthトークンでの cron 自動化と `ANTHROPIC_API_KEY` 残置による二重課金の罠) ※2026-07-08に実際にfetch成功

**チェックリスト**:
- [ ] `pull_request_target` を使っている場合、フォーク checkout をしていないか確認
- [ ] 特権を持つワークフローの `run:` で `gh pr checkout` / `git fetch origin pull/...` を使っていないか
- [ ] secrets を使う処理は `workflow_run` トリガーで artifact 経由にしているか
- [ ] Renovate/Dependabot の PR ワークフローは `pull_request` トリガーか
- [ ] `GITHUB_TOKEN` のデフォルト権限をリポジトリ設定で `read-only` に制限しているか
- [ ] ワークフローのトップレベルに `permissions: {}` を置き、ジョブ単位で必要な権限のみ付与しているか
- [ ] AI エージェント（Claude Code Action 等）に `--allowedTools` で必要なツールだけを承認し、外部へ通信するツールを `--disallowedTools` で外しているか
- [ ] サードパーティ Action は `uses: some-org/some-action@v1` のようなタグではなくコミット SHA にピン留めしているか（タグは改ざん可能）
- [ ] 長期間有効な PAT を secrets に保存していない場合、GitHub Apps または OIDC に置き換えているか

**出典引用**:
> "「PRを出しただけ」で本番環境が汚染される——GitHub Actions Cache Poisoning攻撃を理解する"
> ([GitHub Actions Cache Poisoning攻撃を理解する](https://zenn.dev/singularity/articles/2026-05-13-github-actions-cache-poisoning), セクション "Cache Poisoning の仕組み") ※2026-05-16に実際にfetch成功

> "攻撃者が狙うのが『コード本体』ではなく『コードに触れる権限を持ったトークン』"
> ([たった1つのトークンだけでコードベースが丸ごと盗まれる - Grafana流出に学ぶGitHub Actionsのサプライチェーン防御](https://zenn.dev/okamyuji/articles/grafana-github-actions-token-supply-chain), セクション "Grafana Labs インシデントの教訓") ※2026-05-20に実際にfetch成功

> "シークレットへのアクセスと read/write トークンが使えます" / "複数のセーフガードでマルウェア注入を防ぐ"
> ([DependabotのPRをClaude Codeに自動レビューさせるGitHub Actions](https://zenn.dev/mandenaren/articles/dependabot_auto_review), セクション "セキュリティ上の考慮") ※2026-05-29に実際にfetch成功

> "For public repositories that do not already have an applicable Actions event policy, GitHub adds a default policy that blocks workflows triggered by pull_request_target."
> ([Securely using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target), セクション "How the default policy works") ※2026-12-06に実際にfetch成功

**出典**:
- [GitHub Actions Cache Poisoning攻撃を理解する](https://zenn.dev/singularity/articles/2026-05-13-github-actions-cache-poisoning) (Zenn) ※2026-05-16 fetch
- [たった1つのトークンだけでコードベースが丸ごと盗まれる](https://zenn.dev/okamyuji/articles/grafana-github-actions-token-supply-chain) (Zenn) ※2026-05-20 fetch
- [DependabotのPRをClaude Codeに自動レビューさせるGitHub Actions](https://zenn.dev/mandenaren/articles/dependabot_auto_review) (Zenn、`permissions: {}` デフォルト拒否と `--allowedTools` 制限の実装例) ※2026-05-29に実際にfetch成功
- [GitHub ActionsにClaude Codeを組み込んで、PRに自動コードレビューを付ける](https://zenn.dev/virtualcraft/articles/claude-code-github-actions-review) (Zenn jmurayama) ※2026-07-08に実際にfetch成功
- [APIキーなしでClaude CodeをGitHub Actionsで動かして、毎朝勝手に働かせてみた](https://qiita.com/ktdatascience/items/40d86c446779975615c1) (Qiita ktdatascience) ※2026-07-08に実際にfetch成功
- [anthropics/claude-code-action action.yml（v1）](https://github.com/anthropics/claude-code-action/blob/v1/action.yml) (Anthropic 公式、`prompt` / `claude_args` / `allowed_bots` の入力。`allowed_tools` は存在しない) ※2026-10-25 確認
- [claude-code-action Migration Guide（v1）](https://github.com/anthropics/claude-code-action/blob/v1/docs/migration-guide.md) と [agent モードの実装](https://github.com/anthropics/claude-code-action/blob/v1/src/modes/agent/index.ts) (Anthropic 公式、`allowed_tools` は `claude_args: --allowedTools` に置き換え。agent モードは `claude_args` の内容だけを渡し、ツールを追加しない) ※2026-10-25 確認
- [actions/runner: ActionRunner.cs](https://github.com/actions/runner/blob/main/src/Runner.Worker/ActionRunner.cs) (GitHub 公式、action に定義されていない入力は `Unexpected input(s)` の警告を出すだけでジョブは止めない) ※2026-10-25 確認
- [Agent SDK: Configure permissions](https://code.claude.com/docs/en/agent-sdk/permissions) と [Claude Code: Configure permissions](https://code.claude.com/docs/en/permissions) (Anthropic 公式、`allowedTools` は事前承認で、載っていないツールも使える。承認が要らない呼び出しは載せなくても実行され、ツールを外すには `disallowedTools`。読み取り専用コマンドと WebFetch の事前承認ドメイン) ※2026-10-25 確認
- [Claude Code: Authentication](https://code.claude.com/docs/en/authentication) (Anthropic 公式、`ANTHROPIC_API_KEY` は `CLAUDE_CODE_OAUTH_TOKEN` より優先され、非対話では必ず使われる) ※2026-10-25 確認
- [actions/download-artifact action.yml（v8）](https://github.com/actions/download-artifact/blob/v8/action.yml) (GitHub 公式、別 run・別リポジトリから取得するときは `github-token` が必須) ※2026-10-25 確認
- [actions/checkout README（v7）](https://github.com/actions/checkout/blob/v7/README.md) (GitHub 公式、`pull_request_target` / `workflow_run` でのフォーク PR checkout を既定で拒否) ※2026-10-25 確認
- [Securely using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) (GitHub 公式 docs、既定ポリシーによるブロック・2026-12-02 の enforce・明示的に許可するポリシー・キャッシュの読み取り専用化) ※2026-12-06 fetch
  > "If the workflow must continue to use pull_request_target, create or update an applicable Actions event policy that explicitly allows pull_request_target."
- [【期限あり】年末年始までに確認したい GitHub の変更 12 件：pull_request_target・code review 課金・モデルルール廃止ほか](https://qiita.com/shahin0809/items/5a80b542d256cc2f0bae) (Qiita shahin0809、公開リポジトリでの Startup failure の再現と、`pull_request` に書き換えず許可ポリシーで残した OSS の判断例) ※2026-12-06 fetch
  > "GitHub restricts pull_request_target on public repositories by default. To allow the event trigger, configure an Actions policy."
  > (セクション "実際に何が起きているのか（OSS の現場）")
- [Governing execution of GitHub Actions workflows](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution) (GitHub 公式 docs、ポリシーを特定のワークフローのパスに限定できること) ※2026-12-25に実際にfetch成功
  > "You can scope policies to specific workflow paths or required workflows."
  > (セクション "Preparing to add protections")
- [How to Migrate Off GitHub Actions pull_request_target Now That Public Repos Block It](https://dev.to/mango7777/how-to-migrate-off-github-actions-pullrequesttarget-now-that-public-repos-block-it-3ebp) (dev.to Mango Developer、用途別の移行先・ファイル単位の許可・`actions/checkout` v7 が拒否しない経路) ※2026-12-25に実際にfetch成功
  > "actions/checkout cannot intercept it"
  > (セクション "Step 5: Understand actions/checkout v7 and the Remaining Escape Hatches")

**バージョン**: GitHub Actions / actions/checkout v7 / anthropics/claude-code-action v1
**確信度**: 高
**最終更新**: 2026-12-25

---

### 7. GitHub Actions から AWS への認証は OIDC（短命トークン）に移行する

`secrets` に長期間有効な AWS アクセスキーを保存する方式を廃止し、
GitHub Actions の OIDC（OpenID Connect）で AWS に直接フェデレーションして一時認証トークンを発行する。
「保存している」という事実がリスクになる長期クレデンシャルを根本から排除する設計。

**根拠**:
- AWS アクセスキーを `secrets` に保存すると、漏洩時に長期間にわたって不正利用されるリスクがある。有効期限がないため「保存されている」だけでリスクが生じる
- OIDC では CI 実行のたびに短命トークン（15分〜1時間）を発行。漏洩しても即失効するため構造的リスクが排除できる
- `permissions.id-token: write` を workflow に追加し、`aws-actions/configure-aws-credentials` の `role-to-assume` を設定するだけで移行できる
- AWS IAM ロールの信頼ポリシーで GitHub リポジトリ・ブランチを絞れるため、最小権限原則と相性がよい
- 同じ「鍵素材を外に出さない」原則は **GitHub App 秘密鍵**にも適用できる: 秘密鍵を Cloud KMS に保存し、署名処理のみ KMS API 経由で行う（鍵素材は KMS から外に出ない）
- 同じ OIDC 短命トークンの原則は **GCP でも同様**: Workload Identity Federation（WIF）で GCP サービスアカウント JSON キーを廃止し、GitHub OIDC トークンと WIF プールを紐付けて一時トークンを発行する。属性条件（`attribute_condition`）でリポジトリ・ブランチ・タグを絞り込むことで AWS の `sub` 条件絞り込みと同等の最小権限を実現できる
- 同じ原則は **Docker Hub でも同様**: OIDC federation を使うと長期有効な Docker アクセストークンをリポジトリ・環境シークレット・Actions キャッシュのどこにも保持せず、短命トークンで `docker/login-action` を認証できる。使えるのは Docker Team / Business / Docker Hardened Images の契約がある組織と、Docker-Sponsored Open Source に参加している組織。Docker Home で組織の OIDC connection を作り、ruleset で `sub` クレームを照合してリポジトリ・ブランチを絞る（1 connection に ruleset は最大 5 個）。workflow 側は `docker/login-action` v4.5.0 以降で、`permissions.id-token: write`、`username` に組織名、`password` は省略し、環境変数 `DOCKERHUB_OIDC_CONNECTIONID` に connection ID を渡す
- 同じ原則は **Vercel Container Registry（VCR）でも同様**: `vercel/vcr-action/login@v1` が workflow の OIDC トークンを短命の Vercel アクセストークンに交換して `vcr.vercel.com` へログインし、ジョブ終了時にトークンを自動失効させる。`permissions.id-token: write` とチーム ID の変数化のみで導入でき、Vercel 側に長期クレデンシャルを保持しない
- OIDC プロバイダー自体の作成も Terraform でコード化しておくと、複数リポジトリ・複数ロールへの展開時に手作業でのポリシー設定ミスを防げる
- **最も多い失敗は信頼ポリシーの `sub` 条件を絞り込まないこと**: 組織内の任意のワークフロー（フォークされた marketplace action を含む）が role を assume できてしまう。`sub` は `repo:<ORG>/<REPO>:ref:refs/heads/main` のように **リポジトリ＋ブランチ／environment 単位で厳密に**指定し、別ワークフローに権限を広げたい場合は既存ロールを緩めず**別の狭いロールを追加**する
- 旧クレデンシャルの削除は「新しい経路の疎通確認 → 読み取り専用コマンドで検証 → 本番影響のない操作でテスト → 監査ログ確認」の順で確実に検証してから行う。短命トークンであっても、実行中に奪われた場合の影響範囲は role の権限そのものに比例するため、IAM ロールの権限最小化（`sts:GetCallerIdentity` 相当から段階的に拡張）は OIDC 移行後も引き続き必要
- 同じ OIDC 短命トークンの原則は **Azure（Microsoft Entra ID）でも同様**: フェデレーション資格情報（Federated Credentials）を使うと、GitHub Actions が発行する OIDC トークンを Entra ID が検証し、Azure 向けの短命 OAuth 2.0 アクセストークンに交換する。クライアントシークレットを保存する方式と異なり、長期秘密の保管自体が不要になる。ただし OIDC トークンと Azure のアクセストークンは別物であり、「誰であるか」を確認する認証（フェデレーション資格情報の責務）と「何ができるか」を決める認可（Azure RBAC の責務）は別レイヤーである点に注意する
- **OIDC 導入後も `sub` クレーム自体の形式変更を追う必要がある**: GitHub は 2026-07-15 以降に作成・rename されたリポジトリで `sub` のデフォルト形式を「オーナー名/リポジトリ名（可変）」から「オーナーID/リポジトリID を付加した immutable subject claim」に変更した（例: `repo:octocat/my-repo:ref:refs/heads/main` → `repo:octocat@123456/my-repo@456789:ref:refs/heads/main`）。目的はリポジトリ名の再利用（削除→別オーナーが同名で再作成）によるなりすましを防ぐこと。信頼ポリシーの `sub` 条件を名前ベースで書いている既存環境は、移行時に**新形式を先に追加し旧形式を残したまま切り替え、最後に旧形式を削除する**順序を守らないと、切り替え中に正当なワークフローの認証が失敗する
- **EC2 への運用アクセスにも同じ「長期クレデンシャルを持たない」原則を延長できる**: OIDC で発行した短命トークンで IAM ロールを assume し、そのロールの権限で `aws ssm send-command` を実行すれば、SSH ポート開放・EC2 固定 IP・GitHub Secrets への長期 SSH 秘密鍵保存のいずれも不要になる。SSM Agent 経由の内部通信のみで完結するため、インバウンドのネットワーク経路自体が不要になる点が OIDC 単体（AssumeRole のみ）との違い
- **フェデレーションは「侵害されたジョブ」を信頼できるものにしない**: OWASP は、信頼ポリシー（どの外部ワークロードが資格情報を取得できるか）と権限ポリシー（その資格情報で何ができるか）を別々に設計するよう求めている。`iss` / `aud` / `sub` を厳密に絞っても、デプロイ用ロールが管理者権限なら補えない。`id-token: write` は**トークン要求を許可するだけ**で、クラウド権限そのものは付与しないため、クラウドアクセスが必要なジョブ単位で付ける。また発行されたクラウド資格情報はジョブや OIDC トークンの終了とは別の有効期限を持つ。信頼できない Pull Request のコードは、本番アクセスを取得できるジョブから切り離す
- **Vercel CLI のデプロイも OIDC（Workload Identity Federation）に移行する（2026-12-04 公式対応）**: Vercel CLI が GitHub workflow 等の OIDC トークンを短命の Vercel CLI アクセストークンに交換できるようになり、公式は CI/CD を PAT から OIDC へ移行するよう推奨している。チームの Settings → Build and Deployment → OIDC Policies（または `vercel oidc-policies create`）で Vercel CLI policy を作り、workflow では `permissions.id-token: write` を付けて `vercel/authenticate-cli-action@v1.0.0` を Vercel CLI の前に置く（`team` には slug ではなくチーム ID `team_…` を渡す。action が `VERCEL_TOKEN` / `VERCEL_ORG_ID` を後続 step に設定する）。policy で選んだコマンドは「そのコマンドだけ」ではなく必要スコープの和集合を付与し、他のコマンドも暗黙に有効になるため、`vercel oidc-policies inspect` で実際のスコープを確認する。複数 policy が一致すると交換が `Multiple OIDC policies matched.` で失敗するので、claims を絞るか `policy` 入力で ID を指定する。一部の CLI コマンドは引き続きユーザートークンを要する
- **GitHub App の秘密鍵も OIDC（workload federation、2026-12 時点で public preview）で置き換えられる**: 組織所有の private な GitHub App に workload federation policy（1 policy = 1 リポジトリの 1 ワークフローファイル × 1 ブランチ、許可するイベント種別）を作り、`actions/create-github-app-token` を v3.5.0 以降にして `client-id` だけを渡し `private-key` を省き、ジョブに `id-token: write` を付けると、OIDC トークンが短命のインストールアクセストークンに交換される（公式）。`app-id` 入力は OIDC に対応しない。発行されるトークンは既定でインストールの全権限を持ち、workflow の `permissions` は `GITHUB_TOKEN` にしか効かないため、`permission-contents: read` のような `permission-*` 入力で必要な権限だけに絞る。移行し終えたら Actions secrets の秘密鍵を削除する（Zenn Goblin Underground は policy が App ごとに最大 10 個と報告）
- **OIDC 未対応のデプロイ先では「長期トークン + 保護 environment」で露出面を狭める**: 長期トークンが残る場合（上記のユーザートークン必須コマンドなど）は、トークンに有効期限を設定し、required reviewers 付きの `environment` に置き、fork 起点のジョブから隔離し、定期的にローテーションする。OIDC は「誰がシークレットを読めるか」ではなく「どの workflow がポリシーに一致して動けるか」に信頼判断を移すため、信頼ポリシーが緩いと静的シークレットと同じ露出になる

**コード例**:
```yaml
# Bad: 長期間有効なクレデンシャルを Secrets に保存
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v6   # 実運用では SHA でピン留めする（Rule #9）
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-1

# Good: OIDC で短命トークンを都度発行（アクセスキーは不要）
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write    # OIDC トークン発行に必要
      contents: read
    steps:
      - uses: aws-actions/configure-aws-credentials@v6   # 実運用では SHA でピン留めする（Rule #9）
        with:
          role-to-assume: ${{ vars.OIDC_ROLE_ARN }}
          aws-region: ap-northeast-1
```

**AWS IAM ロール信頼ポリシー（最小権限設定。`Statement` 配列の要素 1 つ分）**:

`aud` を `sts.amazonaws.com` に固定し、`sub` はリポジトリの形式に合わせる。2026-07-15 より後に作成された、または immutable subject claim に opt-in したリポジトリでは `sub` にオーナー ID / リポジトリ ID が入る（GitHub Enterprise Server は対象外）。移行中は新旧の形式を両方列挙し（値の配列は OR で評価される）、切り替えを確認したら旧形式を消す。

```json
{
  "Effect": "Allow",
  "Principal": { "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": [
        "repo:my-org/my-repo:ref:refs/heads/main",
        "repo:my-org@123456/my-repo@456789:ref:refs/heads/main"
      ]
    }
  }
}
```

**GCP Workload Identity Federation プールの作成（`gcloud` CLI）**:
```bash
gcloud iam workload-identity-pools create github-pool \
  --location=global \
  --display-name="GitHub Actions Pool" \
  --project="<プロジェクトID>"

gcloud iam workload-identity-pools providers create-oidc github-provider \
  --location=global \
  --workload-identity-pool=github-pool \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository=='<ORG>/<REPO>'"
```

**Terraform で OIDC プロバイダー + IAM ロールをコード化する**:
```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

resource "aws_iam_role" "github_actions_deploy" {
  name = "github-actions-deploy"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          # 旧形式（名前ベース）と immutable subject（ID 付き）の両方。移行が済んだら旧形式を消す
          "token.actions.githubusercontent.com:sub" = [
            "repo:my-org/my-repo:ref:refs/heads/main",
            "repo:my-org@123456/my-repo@456789:ref:refs/heads/main",
          ]
        }
      }
    }]
  })
}
```

**移行チェックリスト**:
- [ ] workflow に `permissions.id-token: write` を追加
- [ ] `role-to-assume` に IAM ロール ARN（`vars.OIDC_ROLE_ARN` 等）を設定
- [ ] `aws-access-key-id` / `aws-secret-access-key` の指定を削除
- [ ] AWS 側で GitHub OIDC プロバイダーを作成（アカウントに1回）
- [ ] IAM ロールの信頼ポリシーで `aud` を `sts.amazonaws.com` に固定し、`sub` 条件をリポジトリ・ブランチに絞る（`*` は禁止。immutable subject の形式も確認する）
- [ ] 古い AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY を secrets から削除

**アンチパターン**:
- 信頼ポリシーの `sub` 条件を `*` にする → 全ブランチ・全フォークからの AssumeRole を許可してしまう
- 旧クレデンシャルを secrets に残したまま OIDC を追加するだけ → 移行メリットが半減する
- 複数ワークフローに対応するために最初の role の `sub` 条件をワイルドカードで緩める → 狭いロールを追加で作る方が安全

**GitHub App 秘密鍵の KMS 管理（応用パターン）**:
```javascript
// GitHub App JWT を秘密鍵なしで署名する（KMS 経由）
const digest = createHash('sha256').update(message).digest('base64');
const kmsRes = await fetch(`https://cloudkms.googleapis.com/v1/${KMS_KEY_NAME}:asymmetricSign`, {
  method: 'POST',
  headers: { Authorization: `Bearer ${gcpAccessToken}` },
  body: JSON.stringify({ digest: { sha256: digest } })
});
const { signature } = await kmsRes.json();
const jwt = `${message}.${Buffer.from(signature, 'base64').toString('base64url')}`;
// → 秘密鍵ファイルは一切手元に存在しない
```

**出典**:
- [GitHub ActionsからAWSへの認証をOIDCで行う](https://zenn.dev/hisa_tech_2973/articles/9f41f231827ec4) (Zenn) ※2026-05-21に実際にfetch成功
- [GitHub App の秘密鍵を Cloud KMS に閉じ込める](https://zenn.dev/acntechjp/articles/64c6deacee1c97) (Zenn、鍵素材を外に出さず KMS で署名する応用パターン) ※2026-05-22に実際にfetch成功
- [GitHub ActionsとWorkload Identity Federationによるサービスアカウント キーレス化の実践](https://zenn.dev/tk_nomura/articles/2026-07-wif-keyless-github-actions) (Zenn TK、GCP版OIDCキーレス化と`attribute_condition`によるリポジトリ/ブランチ/タグ絞り込み) ※2026-07-08に実際にfetch成功
- [GitHub Actions × OIDC で実現するセキュアなCI/CDパイプラインの作成](https://zenn.dev/kingdom0927/articles/fce8b036fead5f) (Zenn、OIDC プロバイダー作成込みの Terraform コード例) ※2026-07-05に実際にfetch成功
- [Auditors, OIDC and the trust policy most teams get wrong](https://dev.to/leobaniak/auditors-oidc-and-the-trust-policy-most-teams-get-wrong-4jcb) (dev.to、`sub` 条件を絞らない失敗パターン) ※2026-07-24に実際にfetch成功
- [GitHub Actionsで長期AWSキーをなくす5ステップ — OIDC移行の安全チェック付き実務レシピ](https://qiita.com/akira_papa_AI/items/9947bb45cf798b4e4d6e) (Qiita、旧クレデンシャル削除前の検証手順) ※2026-07-24に実際にfetch成功
- [GitHub Actions OIDC連携でGCPデプロイをセキュアに自動化する仕組み](https://zenn.dev/fd_ai_teacher/articles/tech-20260724151323-1) (Zenn、Workload Identity Federationプール作成の`gcloud` CLIコマンド) ※2026-07-25に実際にfetch成功
- [Immutable subject claims for GitHub Actions OIDC tokens](https://github.blog/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/) (GitHub Blog Changelog公式、`sub`のimmutable ID化発表) ※2026-08-09に実際にfetch成功
- [GitHub Actions OIDCのsubが変わった — 2026年7月15日以降を止めずに移行する](https://zenn.dev/kmn/articles/8e62a62ba08bde) (Zenn KMN、`gh api`での`use_immutable_subject`切替と新旧`sub`併記による無停止移行手順) ※2026-08-09に実際にfetch成功
- [GitHub ActionsからAzureへ安全に接続する 〜Entra ID・OIDC・フェデレーション資格情報を理解する〜](https://qiita.com/dev_mtech/items/aebc5be97d0151121a7d) (Qiita、Azure向けOIDCフェデレーション、認証と認可の分離) ※2026-08-22に実際にfetch成功
- [【ポート開放・固定IP不要】GitHub Actions × AWS (OIDC, SSM) × Dockerで作るセキュアなEC2自動デプロイ環境](https://qiita.com/eguchiri/items/3ec5be26ec61234e4418) (Qiita、OIDC発行の短命トークン + SSM Session ManagerでEC2への運用アクセスもポート開放なしに実現) ※2026-09-23に実際にfetch成功
- [OWASP Workload Identity Federation Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Workload_Identity_Federation_Cheat_Sheet.md) (OWASP CheatSheetSeries 公式、PR #2509 で追加。信頼ポリシーと権限ポリシーの分離、`id-token: write` の意味、侵害ジョブは信頼できない) ※2026-10-03 fetch

**出典引用**:
> "Validating a token against the configured trusted issuer does not by itself authorize production access."
> ([Workload Identity Federation Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Workload_Identity_Federation_Cheat_Sheet.md), セクション "Understand the Trust Boundary") ※2026-10-03に実際にfetch成功

> "In GitHub Actions, set `id-token: write` at the job level; it permits token requests and does not itself grant cloud permissions."
> ([Workload Identity Federation Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Workload_Identity_Federation_Cheat_Sheet.md), セクション "Limit Credential Exposure and Permissions") ※2026-10-03に実際にfetch成功

> "OIDC（OpenID Connect）を使うと、GitHub Actions が実行される際にAWSへの短期トークン（一時的なクレデンシャル）を動的に発行できます。"
> ([GitHub Actions × OIDC で実現するセキュアなCI/CDパイプラインの作成](https://zenn.dev/kingdom0927/articles/fce8b036fead5f), セクション "なぜ OIDC か？") ※2026-07-05に実際にfetch成功

> "The OIDC subject claim is the perimeter. Scope it to the exact repository, scope it to the exact ref, and when you extend to a second workflow, add a second narrower role rather than a wildcard on the first."
> ([Auditors, OIDC and the trust policy most teams get wrong](https://dev.to/leobaniak/auditors-oidc-and-the-trust-policy-most-teams-get-wrong-4jcb), セクション "The one line that most teams get wrong") ※2026-07-24に実際にfetch成功

> "短期資格情報でも、実行中に奪われた時の影響はrole権限ぶん残ります。"
> ([GitHub Actionsで長期AWSキーをなくす5ステップ — OIDC移行の安全チェック付き実務レシピ](https://qiita.com/akira_papa_AI/items/9947bb45cf798b4e4d6e), セクション "よくある失敗5つ") ※2026-07-24に実際にfetch成功

> "サービスアカウントキーが不要になることで、キーの漏洩リスクやローテーションの運用負荷がゼロになり"
> ([GitHub Actions OIDC連携でGCPデプロイをセキュアに自動化する仕組み](https://zenn.dev/fd_ai_teacher/articles/tech-20260724151323-1), セクション "OIDCとWorkload Identity Federationの概要") ※2026-07-25に実際にfetch成功

> "本手法では秘密鍵は Cloud KMS から外に出ることなく、署名処理のみを KMS API で行います。秘密鍵そのものを手元で管理する必要がなくなるため、流出リスクを大幅に低減できます。"
> ([GitHub App の秘密鍵を Cloud KMS に閉じ込める](https://zenn.dev/acntechjp/articles/64c6deacee1c97), セクション "Flow/Process") ※2026-05-22に実際にfetch成功

> "There is no long-lived Docker token in the repo, in an environment secret, or in an Actions cache."
> ([Docker Hub gets OIDC federation for GitHub Actions, retiring the PAT-in-a-secret pattern](https://dev.to/leobaniak/docker-hub-gets-oidc-federation-for-github-actions-retiring-the-pat-in-a-secret-pattern-1392), セクション "How OIDC federation eliminates stored PATs") ※2026-08-01に実際にfetch成功

> "If a repository or organization name was recycled, a new owner could mint tokens with the same subject claim, potentially gaining unauthorized access to cloud resources."
> ([Immutable subject claims for GitHub Actions OIDC tokens](https://github.blog/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/), セクション "What's changing") ※2026-08-09に実際にfetch成功

> "2026年7月15日より後に作られたrepositoryは新形式を自動的に使う"
> ([GitHub Actions OIDCのsubが変わった — 2026年7月15日以降を止めずに移行する](https://zenn.dev/kmn/articles/8e62a62ba08bde), セクション "何が変わったのか") ※2026-08-09に実際にfetch成功

> "OIDC トークンと Azure の Access Token は別物である"
> ([GitHub ActionsからAzureへ安全に接続する 〜Entra ID・OIDC・フェデレーション資格情報を理解する〜](https://qiita.com/dev_mtech/items/aebc5be97d0151121a7d), セクション "OIDC と OAuth 2.0") ※2026-08-22に実際にfetch成功

> "IAMロールは「一時的な権限を発行するための踏み台」であり、それ自体が能動的に何かを実行するわけではありません"
> ([【ポート開放・固定IP不要】GitHub Actions × AWS (OIDC, SSM) × Dockerで作るセキュアなEC2自動デプロイ環境](https://qiita.com/eguchiri/items/3ec5be26ec61234e4418), セクション "全体構成") ※2026-09-23に実際にfetch成功

**出典（追加）**:
- [Docker Hub gets OIDC federation for GitHub Actions, retiring the PAT-in-a-secret pattern](https://dev.to/leobaniak/docker-hub-gets-oidc-federation-for-github-actions-retiring-the-pat-in-a-secret-pattern-1392) (dev.to leobaniak、Docker Hub版OIDC federationの`permissions.id-token:write`+`docker/login-action`構成) ※2026-08-01に実際にfetch成功
- [Push images to Vercel Container Registry from GitHub Actions](https://vercel.com/changelog/vcr-login-github-action) (Vercel Changelog公式、`vercel/vcr-action/login@v1`によるVCR版OIDCログイン) ※2026-09-26に実際にfetch成功
- [Vercel wants static credentials gone. Its own GitHub Actions deploy still needs one.](https://dev.to/leobaniak/vercel-wants-static-credentials-gone-its-own-github-actions-deploy-still-needs-one-1gj6) (dev.to leobaniak、OIDC 未対応デプロイ先での暫定緩和策: 保護 environment・期限設定・fork 隔離) ※2026-10-24 fetch
- [Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) (GitHub Docs、信頼ポリシーの `aud` / `sub` 条件と immutable subject の形式・適用条件) ※2026-10-25 確認
- [Docker OIDC connections for GitHub Actions available for Docker Orgs](https://www.docker.com/blog/docker-oidc-connections-for-github-actions-available-for-docker-orgs/) (Docker 公式ブログ 2026-07-31、対象プランと組織、Docker Home での connection 作成、ruleset、workflow 例) ※2026-10-25 確認
- [Docker Docs: OIDC connections](https://docs.docker.com/enterprise/security/oidc-connections/) (Docker 公式、プランごとの connection 数の上限、1 connection あたり ruleset 5 個、トークンは workflow ごとの短命トークン) ※2026-10-25 確認
- [docker/login-action README](https://github.com/docker/login-action#docker-hub) (Docker 公式、Docker Hub OIDC は v4.5.0 で追加。`id-token: write`、`username` に組織名、`password` は省略、`DOCKERHUB_OIDC_CONNECTIONID`) ※2026-10-25 確認
- [Vercel CLI supports OIDC token exchange](https://vercel.com/changelog/vercel-cli-supports-oidc-token-exchange) (Vercel Changelog 公式 2026-12-04、Vercel CLI の OIDC トークン交換（WIF）対応と PAT からの移行推奨) ※2026-12-04に実際にfetch成功
  > "We recommend migrating CI/CD workflows from PATs to OIDC. Some CLI commands still require a user token."
- [Configuring workload federation for GitHub Apps](https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps) (GitHub Docs 公式、GitHub App の秘密鍵の代わりに OIDC トークンを federated credential にする手順・対象 App の条件・`permission-*` での権限縮小) ※2026-12-19に実際にfetch成功
  > "Each policy trusts a single workflow file running on a single branch."
  > (セクション "Overview")
  > "The workflow's `permissions` key doesn't restrict the installation access token, because it only applies to `GITHUB_TOKEN`."
  > (セクション "Using the `create-github-app-token` action")
- [GitHub Appの秘密鍵をSecretsに置くな。Actionsワークフロー自体が資格情報になる](https://zenn.dev/goblin_musical/articles/github-apps-workload-federation) (Zenn Goblin Underground、2026-12-18 の GitHub Changelog の要約と移行手順・プレビューの制約) ※2026-12-19に実際にfetch成功
  > "ポリシーはAppごとに最大10個、1ポリシー＝1ワークフロー×1ブランチ"
  > (セクション "制約も正直に書いておきます")
- [Vercel Docs: Authenticate Vercel CLI from CI/CD with OIDC](https://vercel.com/docs/cli/oidc) (Vercel 公式、`vercel/authenticate-cli-action` の入力・コマンド単位スコープの和集合・複数 policy 一致時のエラー) ※2026-12-04 確認

> "It exchanges the workflow's OIDC token for a short-lived Vercel access token, then uses that token to log in to vcr.vercel.com."
> ([Push images to Vercel Container Registry from GitHub Actions](https://vercel.com/changelog/vcr-login-github-action), セクション本文) ※2026-09-26に実際にfetch成功

**バージョン**: GitHub Actions, aws-actions/configure-aws-credentials v4+（例は v6）, Google Cloud KMS, GCP Workload Identity Federation, Docker Hub OIDC federation（docker/login-action v4.5.0+）, immutable subject claims（2026-07-15以降の新規リポジトリでデフォルト化）, Azure Microsoft Entra ID Federated Credentials, AWS Systems Manager (SSM) Session Manager, vercel/vcr-action/login@v1, GitHub App workload federation（public preview、actions/create-github-app-token v3.5.0+）
**確信度**: 高
**最終更新**: 2026-12-19

---

### 8. `actions/checkout` に `persist-credentials: false` を設定し、トークンの自動永続化を無効にする

デフォルトでは `actions/checkout` は GitHub トークンを `$RUNNER_TEMP/git-credentials-<UUID>.config` ファイルに書き込んで永続化する（v6 以降。v5 以前は `.git/config` に直接書き込む）。
後続ステップでサードパーティアクションや侵害されたスクリプトが実行された場合、このファイルからトークンを奪取できてしまう。
`persist-credentials: false` でトークン永続化を無効にし、認証が必要な場合のみ `gh auth setup-git` で都度設定する。

**根拠**:
- デフォルト (`persist-credentials: true`) では Base64 エンコードされたトークンが git 認証設定ファイルに書き込まれ、後続の全ステップからアクセス可能
- Rule #6 の pull_request_target サプライチェーンリスクと組み合わせると、外部 PR のスクリプトがトークンを奪取する攻撃経路になる
- `persist-credentials: false` を設定することでトークンが git 設定ファイルに保存されなくなる
- `gh auth setup-git` は git の credential helper として `gh` を登録するだけで、トークン自体はファイルに書かない。git が認証を求めた時点で、そのステップの環境変数 `GH_TOKEN` からトークンを読む。そのため `GH_TOKEN` は setup のステップだけでなく、`git push` するステップにも渡す
- `ghasec`・`zizmor`・`ghalint` 等の静的解析ツールで全 workflow の設定漏れを自動検出できる。`zizmor` は `persist-credentials` 漏れだけでなく、`${{ github.event.pull_request.title }}` のような信頼できない式を `run:` に直接展開してしまうテンプレートインジェクション、過剰な `permissions`、SHA 未固定のアクション参照もあわせて検出する
- 信頼できない値を `env:` に移しても、`run:` 側で `${{ env.PR_TITLE }}` と式で書くと、シェルが解釈する前に値がスクリプトへ文字列として展開されるのでインジェクションは防げない。`run:` ではシェル変数 `"$PR_TITLE"` で参照する（公式 docs の中間環境変数の例もシェル変数参照）。`github.event.*` だけを探す検査はこの書き方を見逃すと報告されている
- `claude-code-action` はジョブ内で実行中、自分専用の一時トークンに git 認証設定を書き換える。そのため `gh auth setup-git` を先に実行していても、`claude-code-action` の後段に `git push` ステップを置くと認証設定が上書きされ、push がサイレントに失敗しうる。push 直前に remote URL をトークンを含まない形に戻し、push のステップに限って credential helper（`gh auth setup-git` + `GH_TOKEN`）で認証する。`https://x-access-token:<token>@...` を `git remote set-url` で URL に埋め込むと、トークンが `.git/config` に残り、このルールの趣旨（永続化しない）に反する
- `claude-code-action` の認証は `anthropic_api_key`（従量課金）以外に、`claude setup-token` で発行した OAuth トークンを `claude_code_oauth_token` に渡す方法もある。Claude の Pro / Max / Team / Enterprise のサブスクリプションで認証される。`anthropic_api_key` も渡すと API キーが優先されるため、OAuth トークンだけを渡す。実行ログの `total_cost_usd` は SDK が同梱の価格表から計算するクライアント側の推定値で、請求データではない（公式）。サブスクリプション経由で `0` になったという報告はあるが、API キー課金が発生していない証明にはならないので、課金の有無は Claude Console の Usage ページで確かめる

**コード例**:
```yaml
# Bad: デフォルト（トークンが $RUNNER_TEMP に永続化される）
- uses: actions/checkout@v7

# Good: persist-credentials を無効化 + SHA ピニング（Rule #9: バージョンコメントを付ける）
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
  with:
    persist-credentials: false

# 認証が必要な git 操作がある場合は gh auth setup-git で設定（push するジョブには permissions: contents: write）
- name: Setup git credentials
  run: gh auth setup-git  # credential helper を登録するだけで、トークンはファイルに書かない
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}

- name: Push changes
  run: git push origin main
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # credential helper は push 時にこのステップの GH_TOKEN を読む

# claude-code-action の後段で push する場合は、認証設定の上書きに注意
- uses: anthropics/claude-code-action@v1   # 実運用では SHA でピン留めする（Rule #9）
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}

- name: Push changes after claude-code-action
  run: |
    # Bad: git remote set-url origin "https://x-access-token:${TOKEN}@github.com/..."（トークンが .git/config に残る）
    # Good: トークンを含まない URL に戻し、このステップの GH_TOKEN を credential helper 経由で使う
    git remote set-url origin "https://github.com/${GITHUB_REPOSITORY}.git"
    gh auth setup-git
    git push origin main
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

**`zizmor` での自動検知例**:
```yaml
# .github/workflows/zizmor.yml
- name: Run zizmor
  uses: zizmorcore/zizmor-action@v0.8.0   # 実運用では SHA でピン留めする（Rule #9）
```
```yaml
# Bad: PR タイトルを run: に直接展開（テンプレートインジェクション、zizmor が検出）
- run: |
    echo "PR Title is: ${{ github.event.pull_request.title }}"

# Bad: env: に移しても式で展開すると同じ（値がスクリプト生成前に埋め込まれる）
- env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: |
    echo "PR Title is: ${{ env.PR_TITLE }}"

# Good: 環境変数経由でシェルに渡す（式展開ではなく変数参照にする）
# run: の値に ": " を含むときは、プレーンスカラーだと YAML の構文エラーになるので run: | で書く
- env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: |
    echo "PR Title is: $PR_TITLE"
```

**出典引用**:
> "the auth token is persisted in the local git config. This enables your scripts to run authenticated git commands. The token is removed during post-job cleanup."
> ([actions/checkout README](https://raw.githubusercontent.com/actions/checkout/main/README.md)) ※2026-05-25に実際にfetch成功

> "後続ステップは credential ファイルから GitHub トークンを容易に奪取できます。persist-credentials: false を設定することで、このリスクを根本から排除できます。"
> ([【GitHub Actions】actions/checkout には persist-credentials: false を設定するべき](https://zenn.dev/kou_pg_0131/articles/gha-checkout-persist-credentials), セクション "persist-credentials: false を設定するべき理由") ※2026-05-25に実際にfetch成功

> "claude-code-action は実行中、自分専用の一時トークンで git の認証設定を書き換えます"
> ([claude-code-actionで自動pushが止まる。git認証上書きの罠と回避策](https://zenn.dev/kaion/articles/claude-code-action-push-auth-pitfall), セクション "Pitfall #1") ※2026-07-11に実際にfetch成功

> "実行ログの `total_cost_usd` は `0` でした"
> ([GitHub ActionsのPR自動レビューを公式claude-code-actionで組む(APIキー課金なし)](https://qiita.com/itaraiguma/items/3a723688a2fe571c33ec), セクション サブスク課金の確認) ※2026-08-01に実際にfetch成功

> "GitHub Actionsのワークフロー定義ファイルには、テンプレートインジェクション、過剰な権限設定、未固定のアクションなど、気付かないうちに致命的なセキュリティリスクが潜んでいるケースが少なくありません。"
> ([GitHub Actions専用セキュリティスキャナ「zizmor」でワークフローの脆弱性を自動検知する](https://qiita.com/divertissement215/items/46dc02f4ae8d65291dc6), セクション "検出される代表的なリスクと修正例") ※2026-07-25に実際にfetch成功

**出典（追加）**:
- [Why `0 0 */2 * *` and `env.TITLE` Expansion Quietly Break GitHub Actions Workflows](https://dev.to/loaitayem/why-0-0-2-and-envtitle-expansion-quietly-break-github-actions-workflows-810) (dev.to loaitayem、`env:` に移した値を `${{ env.X }}` で展開するとインジェクションが残る) ※2026-12-14 fetch
  > "${{ ... }} is replaced with its value as text before the shell parses the script."
  > (セクション "2. ${{ env.TITLE }} still injects code")
- [Secure use reference — Use an intermediate environment variable](https://docs.github.com/en/actions/reference/security/secure-use) (GitHub 公式 docs、中間環境変数の値はメモリに保持されスクリプト生成に関与しない。例は `"$TITLE"` で参照) ※2026-12-14 確認
- [GitHub Actions専用セキュリティスキャナ「zizmor」でワークフローの脆弱性を自動検知する](https://qiita.com/divertissement215/items/46dc02f4ae8d65291dc6) (Qiita、`zizmor` の具体的な導入手順とテンプレートインジェクション修正例) ※2026-07-25に実際にfetch成功
- [GitHub ActionsのPR自動レビューを公式claude-code-actionで組む(APIキー課金なし)](https://qiita.com/itaraiguma/items/3a723688a2fe571c33ec) (Qiita itaraiguma、`claude setup-token` による `CLAUDE_CODE_OAUTH_TOKEN` 発行とサブスク課金の実行ログ検証) ※2026-08-01に実際にfetch成功
- [Agent SDK: Track cost and usage](https://code.claude.com/docs/en/agent-sdk/cost-tracking) (Anthropic 公式、`total_cost_usd` はクライアント側の推定値で請求データではない。正確な請求は Usage and Cost API か Console の Usage ページ) ※2026-10-25 確認
- [Claude Code: Authentication](https://code.claude.com/docs/en/authentication) (Anthropic 公式、`claude setup-token` のトークンは Pro / Max / Team / Enterprise のサブスクリプションで認証。`ANTHROPIC_API_KEY` が `CLAUDE_CODE_OAUTH_TOKEN` より優先) ※2026-10-25 確認

**バージョン**: actions/checkout v4+（`$RUNNER_TEMP` への保存は v6+。例は v7）/ anthropics/claude-code-action v1 / zizmor
**確信度**: 高
**最終更新**: 2026-12-14

---

### 9. GitHub Actions のアクション参照はコミット SHA にピン留めし、バージョンコメントを必ず追記する

フローティングタグ（`@v4` 等）はリポジトリオーナーによって書き換え可能なため、サプライチェーン攻撃のベクターになる。
アクションを 40 文字の完全コミット SHA で参照し、可読性のためバージョンコメントを必ず隣接追記する。
`pinact` などのツールで既存ワークフローを一括ピン留めし、CI で SHA とコメントの整合性を自動検証する。

**根拠**:
- フローティングタグは書き換え可能。コミット SHA は不変であり、サードパーティアクションの改ざんを検知できる
- バージョンコメントがないと fork リポジトリの不審なコミットと区別できない
- SmartRound の供給チェーン監査基盤でも「アクションのコミット SHA 参照」を必須チェック項目として実装している
- `pinact v4` 以降の `--verify-comment` オプションで CI 上の SHA とバージョンコメントの整合性を自動検証できる
- SHA ピン留めで守れるのは「参照先コミットの差し替え」だけ。Action が実行時にダウンロードするバイナリ、可変タグで参照するコンテナイメージ、composite action 内部のタグ参照は対象外のため、バイナリはチェックサム検証・イメージは `@sha256:` ダイジェスト指定にする。composite 内部のタグ参照は、Enterprise / 組織 / リポジトリの Actions 設定「Require actions to be pinned to a full-length commit SHA」（changelog での名称は Enforce SHA pinning）で止める。公式 docs には composite 内部への適用の記述がないが、独立した 2 つの検証記事では、呼び出した action が内部で使う `uses:` も検査され、タグ参照が残っていると実行時の `Set up job` で失敗する
- この設定は GitHub 製・自組織の action にも適用される一方、reusable workflow はタグ参照のまま許可される（公式）。reusable workflow の呼び出しは設定に頼らず SHA で書く。Rule #16 の lockfile にロック済みの依存は、workflow ファイルを書き換えなくてもこの要件を満たす
- 本リポジトリの practices にあるコード例は、可読性のため `@v7` のようなタグ表記にしている。実運用では本ルールに従い SHA + バージョンコメントに置き換える（Rule #16 の lockfile に onboard 済みの workflow は、タグ表記のままでも実行時はロック済みのコミットが使われる）

**コード例**:
```yaml
# Good: 40文字 SHA + バージョンコメント（書き換え不可・可読性維持）
steps:
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
    with:
      persist-credentials: false
  - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1  # v7.1.0
    with:
      node-version: 24

# Bad: フローティングタグ（タグ書き換えリスク）
  - uses: actions/checkout@v7
```

**pinact 設定例（`.pinact.yaml`）**:

pinact が自動で読む設定ファイルは `.pinact.yaml` / `.github/pinact.yaml` / `.pinact.yml` / `.github/pinact.yml` で、ルートの `pinact.yaml` は読まれない（読まれないと `min_age` が静かに効かない）。`version`（スキーマバージョン）も必須。

```yaml
# .pinact.yaml
version: 3
# 最低 7 日以上経過したコミットのみ許可（直後のマルウェア混入を防ぐ。pinact v4.0.0+）
min_age:
  value: 7
# 特定の条件下でスキップするルール（組織内アクション等）
rules:
  - ignore: true
    conditions:
      - expr: ActionRepoOwner == "your-org"
```

**出典引用**:
> "require version comments alongside commit SHAs to prevent ambiguity about fork commits"
> ([pinact v4 — GitHub Actions のバージョンピン留めツール](https://zenn.dev/shunsuke_suzuki/articles/pinact-v4-guide)) ※2026-05-26に実際にfetch成功

> "Actions pinned to commit SHAs (40-character hex) rather than version tags like @v1"
> ([サプライチェーン攻撃対策の「実効」を継続検証するGitHub監査基盤を内製した話](https://zenn.dev/smartround_dev/articles/478c195bf914b6), セクション "GitHub Actions Security") ※2026-05-26に実際にfetch成功

**出典**:
- [GitHub ActionsのSHA Pinningだけで本当に大丈夫ですか？](https://zenn.dev/nishino_hiroki/articles/d7570d3bb3408f) (Zenn nishino_hiroki、SHA Pinning の守備範囲外: 実行時取得バイナリ・可変タグのコンテナ・composite 内参照) ※2026-10-10に実際にfetch成功
- [pinact: Configuration File](https://github.com/suzuki-shunsuke/pinact/blob/main/docs/config.md) (pinact 公式、自動検出される設定ファイル名・`version: 3`・`min_age` / `rules`) ※2026-10-25 確認
- [Managing GitHub Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository) (GitHub Docs、「Require actions to be pinned to a full-length commit SHA」は GitHub 製・自組織の action にも適用、reusable workflow はタグ参照可、lockfile のロック済み依存は要件を満たす。組織設定のページも同じ記述) ※2026-10-25 確認
- [GitHub Actions policy now supports blocking and SHA pinning actions](https://github.blog/changelog/2025-08-15-github-actions-policy-now-supports-blocking-and-sha-pinning-actions/) (GitHub Changelog 公式、Enforce SHA pinning。未ピン留めの action を使う workflow は失敗する) ※2026-10-25 確認
- [GitHub Actions の Enforce SHA Pinning の検証](https://zenn.dev/shunsuke_suzuki/articles/github-actions-enforce-sha-pinning) (Zenn shunsuke_suzuki、pinact 作者の検証。action が内部で使う action も検査され、実行時の `Set up job` で失敗する) ※2026-10-25 確認

> "問題は、Action が動き始めてから外から何か実行ファイルを取得するような場合です。"
> ([GitHub ActionsのSHA Pinningだけで本当に大丈夫ですか？](https://zenn.dev/nishino_hiroki/articles/d7570d3bb3408f), セクション "SHA Pinning で守れないもの") ※2026-10-10に実際にfetch成功

**バージョン**: GitHub Actions 全バージョン / pinact v4+（設定スキーマ v3）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 10. テストシャーディングと paths-filter で CI を高速化する

`strategy.matrix.shard` でテストスイートを並列分割し、`dorny/paths-filter` で変更ファイルに関連するジョブのみを条件実行することで、CI の総実行時間を大幅に短縮する。

**根拠**:
- シャーディングにより Playwright / Vitest のテスト実行時間を最大 1/N に短縮できる
- `dorny/paths-filter` により無関係のジョブをスキップし、不要なコンピュートコストを削減できる
- 両者の組み合わせで「速さ × 無駄のなさ」を両立し、開発者体験を維持しながらコストを抑えられる
- 必須チェック（required status checks）に指定した workflow を workflow 単位の `on.<event>.paths` で絞ると、起動しなかった PR ではチェックが "Pending" のまま残り、PR を merge できなくなる。スキップされた job は "Success" と報告されるため、必須チェックのある workflow は起動させたうえで job の `if`（`dorny/paths-filter` の出力など）で飛ばす（GitHub 公式）
- 移行後の再発防止として、ブランチ保護の必須チェックを API で読み、その check を出す workflow のトリガーに `paths` / `branches` があれば失敗する lint を CI に置いた事例が報告されている（必須チェックの workflow は全 PR で起動させ、変更ファイルの判定は workflow 内の job で行う）
- ただし、`needs` で依存する job が失敗すると依存側の job はスキップされ、必須チェックでも merge を止めない場合がある（GitHub 公式）。`needs: changes` + `if` で条件実行する job をそのまま必須チェックにすると、`changes`（paths-filter）が落ちたときにテストの job がスキップ（= Success）になり、テストなしで merge できてしまう。必須チェックには、`if: ${{ always() }}` で常に走り、`needs` の結果（`success` / `failure` / `cancelled` / `skipped`）に `failure` か `cancelled` があれば失敗する集約 job を 1 つだけ指定する
- 1台の runner で `workers` を増やしても CPU / メモリの上限は変わらないため、`matrix.shard` で runner ごと分散させたほうが実効速度が上がる（総 runner-minutes は増えるが wall-clock は縮む、というトレードオフを意図的に取る）
- CI では Vite を `dev` サーバーではなく `preview` サーバーで起動すると、ランタイムのモジュール変換オーバーヘッドを避けられる
- Playwright の `--shard` は `fullyParallel: true` でなければファイル単位で割り当て、件数で均すだけで実行時間は見ない（公式 Sharding docs）。1 件あたりの重さが違うと件数が揃っても時間は揃わず、4 分割で 15〜39 分、8 分割でも最長 33.8 分に偏った事例が報告されている。`fullyParallel: true` にできないなら、CI で json reporter からファイルごとの実測時間を取り、長いファイルから順に最も軽い分割へ入れる（LPT 法）割り当てでファイルを位置引数として渡すと、6 分割で 15〜22 分に揃い全体が 45.8 分から 25〜27 分になったと報告されている
- シャードしても速くならないときは、最初のジョブの開始から最後のジョブの終了までの時刻を並べ、最後まで残ったジョブが何を待っていたかを見る。Next.js アプリの E2E を 4 シャードに分けた事例では、シャードが lint・ビルドの `checks` ジョブを `needs` で待っていたことと、`playwright install chromium --with-deps` の所要時間が同じワークフロー内で 20 秒〜2 分 17 秒とばらついていたことが残りの待ち時間で、各シャードが自前でアプリを起動できるので `needs` を外して同時に開始し、ブラウザーと OS 依存パッケージ入りの Playwright 公式 Docker イメージに切り替えて、成功した 1 回の実行で 6 分 44 秒 → 3 分 12 秒になったと報告されている（キャッシュやレポート統合の変更も含む）
- 固定秒数の `sleep` ではなく実際のヘルスチェックで Docker / アプリの起動完了を待つと、無駄な待ち時間と不安定さの両方を減らせる
- ARM64 向け Docker イメージを x86_64 runner + QEMU エミュレーションでビルドすると、QEMU が ARM 命令を x86 命令へ逐次変換するオーバーヘッドが CPU バウンドな処理（`next build` 等）に直撃する。GitHub Actions のネイティブ ARM64 runner（`ubuntu-24.04-arm` 等）に切り替えて QEMU を撤去すると、エミュレーションのオーバーヘッドそのものがなくなる
- ブラウザーなど別の軸と掛け合わせた matrix では、`--shard` の分母に `strategy.job-total` を使わない。`job-total` は matrix 全体のジョブ数なので（GitHub Docs）、3 ブラウザー × 3 シャードだと分母が 9 になり、`--project=chromium` の 4/9〜9/9 はどのジョブも実行しない。82 件中 35 件しか選ばれていなかった事例が報告されている。分母は `shardTotal` のような固定値を matrix に置き、`--list` で全シャードの合計と全件を突き合わせる（テストが実行されないだけなので CI は落ちない）

**テストシャーディング**:
```yaml
jobs:
  e2e:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        # Bad: shard: [1/4, 2/4, ...] を artifact 名に使うと "/" が禁止文字で upload が失敗する
        shardIndex: [1, 2, 3, 4]  # 4並列で実行時間を 1/4 に
        shardTotal: [4]
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: ./.github/actions/setup   # Rule #1 の Composite Action
      - run: pnpm exec playwright install --with-deps
      # blob reporter で出力し、後段のジョブで merge-reports する
      - run: pnpm exec playwright test --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }} --reporter=blob
      - uses: actions/upload-artifact@v7
        if: ${{ !cancelled() }}
        with:
          name: blob-report-${{ matrix.shardIndex }}
          path: blob-report/
          retention-days: 1
```

シャードごとの blob レポートは、`needs: [e2e]` のジョブで `actions/download-artifact`（`pattern: blob-report-*`、`merge-multiple: true`）でまとめて取得し、`npx playwright merge-reports --reporter html ./all-blob-reports` で 1 つの HTML レポートにする（Playwright 公式の Sharding ページの手順）。

**paths-filter で条件実行**:
```yaml
jobs:
  changes:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: read   # pull_request では REST API で変更ファイルを取得するため必要
    outputs:
      frontend: ${{ steps.filter.outputs.frontend }}
      backend: ${{ steps.filter.outputs.backend }}
    steps:
      - uses: dorny/paths-filter@v4   # 実運用では SHA でピン留めする（Rule #9）
        id: filter
        with:
          filters: |
            frontend:
              - 'src/**'
              - 'package.json'
              - 'pnpm-lock.yaml'
            backend:
              - 'api/**'

  test-frontend:
    needs: changes
    if: ${{ needs.changes.outputs.frontend == 'true' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: ./.github/actions/setup
      - run: pnpm test

  # Good: 必須チェックにはこの集約 job だけを指定する（条件実行する job をすべて needs に並べる）
  # Bad: test-frontend 自体を必須チェックにする（changes が失敗すると test-frontend はスキップ = Success で merge できる）
  ci-ok:
    needs: [changes, test-frontend]
    if: ${{ always() }}
    runs-on: ubuntu-latest
    steps:
      - name: 依存 job の失敗・キャンセルを検出する
        if: ${{ contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled') }}
        run: exit 1
```

**アンチパターン**:
- すべての PR で全テストを直列実行する → モノレポやテストが増えるにつれ CI が 10 分超になる
- シャード数を一度設定したまま放置する → テスト増加に伴い 1 シャードが肥大化するため、定期的に実行時間を計測して調整する
- 分割間の偏りをシャード数の追加だけで直そうとする → 件数割りのままでは重いファイルが集まった分割が遅いまま残る。`fullyParallel: true` か実測時間での割り当てで均す
- 割り当てたファイル一覧が空のまま `playwright test` を位置引数なしで呼ぶ → 全テストが流れる。件数を確かめてから実行する
- 必須チェックに指定した workflow に `on.pull_request.paths` を付ける → 対象外の変更だけの PR がチェック待ちのまま merge できなくなる
- `needs: changes` + `if` で条件実行する job をそのまま必須チェックにする → paths-filter の job が失敗するとテストの job がスキップ（Success）扱いになり、テストなしで merge できる

**出典引用**:
> "shardingで並列数を増やすことでPlaywrightのテスト実行時間を効果的に短縮できます"
> ([CIを高速化するテクニック集](https://zenn.dev/mandenaren/articles/ci_speedup_techniques), Zenn) ※2026-06-04に実際にfetch成功

> "一台の GitHub Actions runner で workers を増やしても、CPU とメモリの上限は変わりません。"
> ([Playwright の E2E CI を4分割し、3時間13分から25分に短縮した](https://zenn.dev/thaddeusjiang/articles/ci-e2e-runtime-optimization), セクション "workers ではなく sharding を使った理由") ※2026-08-21に実際にfetch成功

> "`next build` のステップだけで1106秒(≒ 約19分)かかっている" / "QEMUはARM命令をx86命令に逐次変換して実行するので、CPU実行そのものにオーバーヘッドが乗る"
> ([Next.jsのDockerビルド時間を約19分短縮した話](https://zenn.dev/rb_engineering/articles/b642bdb5206cb9), セクション "紐解いていく" / "なぜQEMUを使っていたのか") ※2026-09-11に実際にfetch成功

> "If a workflow is skipped due to path filtering, branch filtering, or a commit message, then checks associated with that workflow will remain in a "Pending" state. A pull request that requires those checks to be successful will be blocked from merging."
> ([Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), セクション "Example: Including paths") ※2026-11-18に実際にfetch成功

> "ただし必須チェックの workflow を paths で起動させないと、check が Pending のまま残り、PR は merge できません"
> ([なぜ GitHub Actions の無料枠対策は、テストを削る前に paths とトリガーを見直すのか](https://qiita.com/YujiNaramoto/items/331339edb8896b442a36), セクション "paths に寄せる理由と、付けてはいけない場合") ※2026-11-18に実際にfetch成功

> "Use always() with needs for required checks that depend on other jobs."
> ([Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks), セクション "Handling skipped but required checks") ※2026-11-22 確認

**出典**:
- [CIを高速化するテクニック集](https://zenn.dev/mandenaren/articles/ci_speedup_techniques) (Zenn) ※2026-06-04 fetch
- [Playwright: Sharding](https://playwright.dev/docs/test-sharding) (Playwright 公式、テスト並列分割。`shardIndex` / `shardTotal` の matrix・blob レポートの upload と merge-reports) ※2026-10-25 確認
- [Playwright の E2E CI を4分割し、3時間13分から25分に短縮した](https://zenn.dev/thaddeusjiang/articles/ci-e2e-runtime-optimization) (Zenn、3時間13分→25分の実測改善、Vite preview サーバー化とヘルスチェック導入を含む) ※2026-08-21 fetch
- [Next.jsのDockerビルド時間を約19分短縮した話](https://zenn.dev/rb_engineering/articles/b642bdb5206cb9) (Zenn、QEMU エミュレーションからネイティブ ARM64 runner への切り替えで `next build` を含むビルド&プッシュが24m43s→5m35sに短縮) ※2026-09-11 fetch
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) (GitHub Docs、path filtering でスキップされた workflow のチェックは Pending のまま残る) ※2026-11-18 fetch
- [About status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks) (GitHub Docs、スキップされた job は Success と報告され、必須チェックでも merge を妨げない) ※2026-11-18 fetch
- [なぜ GitHub Actions の無料枠対策は、テストを削る前に paths とトリガーを見直すのか](https://qiita.com/YujiNaramoto/items/331339edb8896b442a36) (Qiita、無料枠対策で workflow の `paths` を使うときの必須チェックとの衝突) ※2026-11-18 fetch
- [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks) (GitHub Docs、失敗した job に依存する job はスキップされ merge を止めない場合があり、他の job に依存する必須チェックには `needs` と `always()` を使う) ※2026-11-22 確認
- [Contexts reference — needs context](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts) (GitHub Docs、`needs.<job_id>.result` は `success` / `failure` / `cancelled` / `skipped`) ※2026-11-22 確認
- [GitHub ActionsのCIスキップを実証。必須チェックで止まるPRと集約gateを比較した](https://qiita.com/Shiro_Shihi/items/06bd8c41baa2956dcd39) (Qiita Shiro_Shihi、workflow 単位の `paths` で必須チェックの check run が作られず `mergeable_state: blocked` になることと、`always()` + `needs.<job>.result` の集約 gate が失敗・キャンセルで fail closed になることを検証リポジトリで確認) ※2026-11-26 fetch
  > "テストの失敗ではなく、pathsでworkflow自体が起動しなかったためです。"
  > (セクション 冒頭)
- [We added a paths filter to our integration workflow and a one line hotfix could not merge for forty minutes](https://dev.to/sergey_shinder_ab2d943365/we-added-a-paths-filter-to-our-integration-workflow-and-a-one-line-hotfix-could-not-merge-for-forty-338h) (dev.to Sergey Shinder、必須チェックの workflow にトリガー filter が付いていないかを検査する lint) ※2026-12-07 fetch
  > "A lint step reads our branch protection rules through the API and fails if any required check comes from a workflow with paths or branches on its trigger."
  > (セクション 冒頭)
- [Playwright: Sharding — Balancing Shards](https://github.com/microsoft/playwright/blob/main/docs/src/test-sharding-js.md) (Playwright 公式 docs ソース、`fullyParallel` の有無で割り当ての粒度が変わり、なしではファイル単位) ※2026-11-29に実際にfetch成功
  > "Without the fullyParallel setting, Playwright Test defaults to file-level granularity, meaning entire test files are assigned to shards"
- [Playwrightの分割は件数で割る。15分と39分に割れた4分割を、実測の時間で割り直し、CIを46分から26分前後にした](https://zenn.dev/nishi0001/articles/ci-e2e-shard-by-duration) (Zenn nishi0001、CI でファイル別の実測時間を取り LPT 法で割り当て直した実測) ※2026-11-29 fetch
  > "Playwrightが、時間でなく件数で割っているためです。"
  > (セクション 冒頭)
- [Playwrightを6並列にしても6分台。GitHub Actionsの待ち時間を約3分に縮めた話](https://qiita.com/gerrard15/items/aa584d7780810752e367) (Qiita gerrard15、シャードの `needs` 待ちとブラウザー準備のばらつきの切り分け) ※2026-12-01 fetch
  > "ばらついていたのは、テスト開始前のブラウザーとOS依存パッケージの準備でした。"
  > (セクション "テストが始まる前に、ブラウザーの準備で2分17秒")
- [Contexts reference — strategy context](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts) (GitHub Docs、`strategy.job-total` は matrix のジョブ総数) ※2026-12-21に実際にfetch成功
  > "The total number of jobs in the matrix."
  > (セクション "strategy context")
- [Why three Playwright shards selected only 35 of 82 tests](https://dev.to/bojieitsit/why-three-playwright-shards-selected-only-35-of-82-tests-5e1c) (dev.to Andrei Bogoslovskii、`--list` でシャードの取りこぼしを数えた検証) ※2026-12-21に実際にfetch成功
  > "The project filter gives Playwright just the Chromium suite to divide into nine pieces."
  > (セクション "Which jobs share a suite?")

**バージョン**: GitHub Actions 全バージョン、dorny/paths-filter v4
**確信度**: 中(コミュニティ記事、実績多数)
**最終更新**: 2026-12-21

---

### 11. 同一ジョブ内の独立したステップは `parallel:` キーワードで並列実行し、ジョブ分割せずに待ち時間を削る

Rule #10 の test sharding / paths-filter は「ジョブを分割」して並列化するが、ジョブ分割にはランナー起動のオーバーヘッドが伴う。デプロイの複数ステップのように**同一ランナー・同一ジョブ内で完結する独立した処理**は、GitHub Actions の `background` / `wait` / `wait-all` / `cancel` / `parallel` キーワードでステップレベルの並列実行に切り替えることで、ジョブを増やさずに待ち時間を削れる。`parallel:` は複数ステップをまとめて `background` 化し、直後に `wait` を挟む糖衣構文。

**根拠**:
- GitHub 公式が 2026-06-25 にステップレベル並列実行機能（`background`/`wait`/`wait-all`/`cancel`/`parallel`）を GA した
- ジョブ分割による並列化（Rule #10）は新規ランナーの起動コストがかかるが、ステップ並列はジョブコンテキストを共有したまま同一ランナー内で完結する
- 独立した複数サービスへのデプロイのように「ジョブに分けるほどではないが直列で待つ理由もない」処理に向く
- 同一ランナーに処理を詰め込みすぎると CPU・メモリの奪い合いで逆に遅くなることが実測で確認されている。ステップ並列は「ジョブ分割 vs ステップ並列」の判断軸を増やすものであり、無条件にジョブ分割の代替にはならない

**コード例**:
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      # AWS の認証（Rule #7 の OIDC）は省略。サードパーティ action は実運用では SHA でピン留めする（Rule #9）

      # 独立した2つのECSデプロイステップを同一ジョブ内で並列実行
      - parallel:
          - name: Deploy web service
            uses: aws-actions/amazon-ecs-deploy-task-definition@v2
            with:
              task-definition: web-task-def.json
              service: web-service
              cluster: production

          - name: Deploy worker service
            uses: aws-actions/amazon-ecs-deploy-task-definition@v2
            with:
              task-definition: worker-task-def.json
              service: worker-service
              cluster: production
```

**判断軸（ジョブ分割 vs ステップ並列）**:
- 別ランナーで独立に失敗させたい／ログを完全分離したい → ジョブ分割（Rule #10 の matrix）
- 同一ジョブのコンテキスト（checkout 済みファイル・環境変数）を共有したまま待ち時間だけ削りたい → ステップ並列（`parallel:`）
- 1 ランナーに詰め込みすぎて CPU/メモリを奪い合っていないか、実行時間を計測して確認する

**出典引用**:
> "`parallel` takes a group of steps and converts them to `background` steps with a `wait` after, enabling you to easily run multiple steps in parallel."
> ([Actions steps can now be run in parallel](https://github.blog/changelog/2026-06-25-actions-steps-can-now-be-run-in-parallel/), GitHub Changelog) ※2026-07-11に実際にfetch成功

> "直列だった頃は概ね8分前後だったものが、並列化後は3分前後になりました。"
> ([GitHub Actions の並列実行機能でデプロイを8分→3分に短縮した](https://zenn.dev/hatsu/articles/github-actions-steps-parallel), セクション "実戦①：本番ECSデプロイの並列化") ※2026-07-11に実際にfetch成功

> "同一ランナーに処理を詰め込みすぎると、CPUやメモリの奪い合いで逆に遅くなることも実測で確認できました。"
> ([GitHub Actions の並列実行機能でデプロイを8分→3分に短縮した](https://zenn.dev/hatsu/articles/github-actions-steps-parallel), セクション "job並列（needs / matrix）との使い分け") ※2026-07-11に実際にfetch成功

**出典**:
- [Actions steps can now be run in parallel](https://github.blog/changelog/2026-06-25-actions-steps-can-now-be-run-in-parallel/) (GitHub Changelog 公式、2026-06-25) ※2026-07-11 fetch
- [GitHub Actions の並列実行機能でデプロイを8分→3分に短縮した](https://zenn.dev/hatsu/articles/github-actions-steps-parallel) (Zenn、実測ベンチマークと job 並列との使い分け) ※2026-07-11 fetch

**バージョン**: GitHub Actions（2026-06-25 以降、`background`/`wait`/`wait-all`/`cancel`/`parallel` GA）
**確信度**: 高（公式 changelog + 実測ベンチマーク）
**最終更新**: 2026-10-25

---

### 12. ジョブ単位・1分未満切り上げの課金ルールを踏まえ、細切れワークフローの分割を避ける

GitHub Actions の課金は「ジョブ単位」で発生し、実行時間は**1分未満切り上げ**で計算される。数秒で終わる処理でも、別ワークフロー・別ジョブに分割していると、その都度 1 分単位で消費される。

**根拠**:
- 実処理が数秒でも、ワークフローを分割している数だけ「1分」が積み上がる（例: 4 ワークフローがそれぞれ 3 秒の curl を実行 → 実処理合計 12 秒でも課金は 1分 × 4 = 4分）
- 課金対象は private リポジトリでの GitHub ホステッド runner の利用で、公開リポジトリの標準 runner と self-hosted runner は無料。無料枠（GitHub Free は月 2,000 分）を使い切ったときの挙動は支払方法と予算の設定で変わる。支払方法が未登録なら以降の実行はブロックされ、登録済みなら超過分が課金される（予算で上限をかけられる）。使用量が 90% / 100% に達するとメールで通知されるが、見落とすと無関係なスケジュールジョブ（バックアップ・デプロイ等）も巻き添えで止まり、気づくまで時間がかかる
- 同じ処理を行うなら、ワークフロー／ジョブを分割せず 1 ジョブ内に複数ステップとしてまとめる方が、切り上げ回数を減らせる
- 組織全体で無料枠が尽きかけている場合は「実行時間を削る」前に効く順にコストを絞る: (1) `paths` フィルタとジョブのゲーティングでトリガー条件自体を絞る（最も効果が大きい）、(2) 課金単位（ジョブ単位・1分未満切り上げ）に処理の粒度を合わせて端数の無駄を減らす、(3) それでも足りない場合にキャッシュ・並列化で実処理時間を削る、という順で着手する
- Settings 側の自動実行（dependency graph の自動ジョブ等）も無料枠を消費するため、必要な場合のみワークフローから明示的に呼び出す形に倒し、常時自動発火は無効化する

**コード例（課金分の再現計算）**:
```javascript
// jobs: GET /repos/{owner}/{repo}/actions/runs/{run_id}/jobs のレスポンスの jobs 配列
// Bad: run の updated_at から run 単位で 1 回だけ切り上げる（ジョブ数ぶんの切り上げが消えて過小に見積もる）
// Good: ジョブごとに 1 分未満を切り上げてから合算する
function billableMinutes(jobs) {
  return jobs
    .filter((job) => job.started_at && job.completed_at)
    .map((job) => (Date.parse(job.completed_at) - Date.parse(job.started_at)) / 1000)
    .filter((secs) => secs > 0)
    .reduce((sum, secs) => sum + Math.ceil(secs / 60), 0);
}
```

**コード例（組織全体の消費内訳を可視化する）**:
```bash
# 直近の run 群からジョブ単位の消費分数を合算する
gh api "repos/{owner}/{repo}/actions/runs/{run_id}/jobs?per_page=100" \
  --jq '[.jobs[] | select(.started_at != null and .completed_at != null)
         | ((.completed_at|fromdateiso8601)-(.started_at|fromdateiso8601))
         | select(.>0) | (./60|ceil)] | add // 0'

# トリガーイベント別の実行回数内訳（絞り込み対象の特定に使う）
gh api "repos/{owner}/{repo}/actions/runs?created=2026-08-01..2026-08-10&per_page=100" \
  --paginate --jq '.workflow_runs[].event' | sort | uniq -c | sort -rn
```

**出典引用**:
> "4ワークフロー × 3秒 = 実処理12秒 → 課金は 1分 × 4ジョブ = 4分"
> ([GitHub Actionsの無料枠が「3秒のcurl」で溶けた話 — 課金はジョブ単位・1分未満切り上げ](https://qiita.com/my-agent-works/items/8d99600d1185938a375d), セクション "3秒のcurlが4分に化ける") ※2026-08-15に実際にfetch成功

> "課金対象はジョブごとの実行時間を分単位に切り上げた合計"
> ([GitHub Actions の無料枠が枯れた日：org 全体の分を数え直す](https://zenn.dev/propagandist/articles/0025-github-actions-org-minutes-budget), セクション "手順1") ※2026-08-18に実際にfetch成功

**出典**:
- [GitHub Actionsの無料枠が「3秒のcurl」で溶けた話 — 課金はジョブ単位・1分未満切り上げ](https://qiita.com/my-agent-works/items/8d99600d1185938a375d) (Qiita、無料枠2,000分の36%を12秒相当の処理で消費した実例と静的失敗の挙動) ※2026-08-15に実際にfetch成功
- [GitHub Actions の無料枠が枯れた日：org 全体の分を数え直す](https://zenn.dev/propagandist/articles/0025-github-actions-org-minutes-budget) (Zenn、PROPAGANDIST CORPORATION所属著者、org全体の消費内訳可視化と3段階の絞り込み戦略) ※2026-08-18 fetch
- [Actions runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing) (GitHub Docs、「GitHub rounds the minutes and partial minutes each job uses up to the nearest whole minute.」) ※2026-10-25 確認
- [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) (GitHub Docs、公開リポジトリは無料・支払方法の有無による超過時の挙動・90% / 100% の通知) ※2026-10-25 確認

**バージョン**: GitHub Actions（private リポジトリの GitHub ホステッド runner の課金モデル）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 13. PR ごとに axe-core で WCAG 2.2 準拠チェックを自動化し、違反を検出したらマージをブロックする

ビルド済みアプリに対して axe-core ベースの自動スキャンを PR 時に実行し、違反を検出したら CI を失敗させる。ただし自動チェックが検出できるのは a11y 課題の5〜6割程度に留まり、キーボード操作性・フォーカス順序・alt テキストの質などは引き続き手動テストが必要——「フロアであってオーディットではない」と捉える。

**根拠**:
- axe-core は Deque Systems が開発する業界標準の a11y スキャンエンジンで、WCAG 2.2 AA ルールセットに対応する
- 自動スキャンを PR 時に走らせ、CI の Job Summary / annotation に違反箇所（CSS セレクタ）を出力すると、レビュー前に機械的に検知できるものは検知できる
- 元記事で紹介されている個別の GitHub Action はメンテナ・供給元の検証ができないサードパーティ製ラッパー単独ソースであるため、本リポジトリの既存 CI/CD ルール（サードパーティ Action の SHA ピン留め等）の方針に合わせ、`@axe-core/cli` など系譜の明確な公式寄りのツールを一次候補として採用し、記事の設定パターン（重大度によるしきい値、ビルド成果物に対する実行）のみを参考にする
- 自動チェックは a11y 課題の5〜6割程度しか検出できないため、「マージをブロックする最低ライン」として位置づけ、手動テスト・スクリーンリーダー確認を代替しない
- axe のタグはバージョンごとに分かれており、`wcag22aa` が付くのは WCAG 2.2 で追加されたルール（target-size 等）だけである。WCAG 2.2 AA 全体を検査するには `wcag2a,wcag2aa,wcag21a,wcag21aa,wcag22aa` をまとめて指定する
- `@axe-core/cli` の `--exit` は違反が 1 件でもあれば非ゼロで終了する。影響度（impact）で絞ってブロックしたい場合は、結果 JSON を `--save` で保存して impact を判定するステップを別に設ける
- `@axe-core/cli` は selenium-webdriver で headless Chrome を動かし、既定では依存の `chromedriver` パッケージのドライバを使う（4.14.0 では 152 系）。ランナーの Chrome とメジャーバージョンが違うと `SessionNotCreatedError`（`This version of ChromeDriver only supports Chrome version ...`）で止まる。2026-10 時点の GitHub ホストランナー（ubuntu-24.04）は Chrome と ChromeDriver がどちらも 155 系で、ChromeDriver は環境変数 `CHROMEWEBDRIVER` のディレクトリにあるため、`--chromedriver-path "$CHROMEWEBDRIVER/chromedriver"` で揃える。ChromeDriver が入っていない環境では、README が案内する `npx browser-driver-manager install chrome` で版の揃った Chrome for Testing と ChromeDriver を入れる（CLI は `~/.browser-driver-manager/.env` を読んで両方を使う）

**コード例**:
```yaml
# .github/workflows/a11y.yml
name: Accessibility Gate
on: [pull_request]

jobs:
  axe-scan:
    runs-on: ubuntu-latest
    steps:
      # 実運用では actions を SHA でピン留めする（Rule #9）
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      - run: npm ci && npm run build
      # output: "export" の静的書き出しが前提。SSR アプリは `npm start` などで起動する
      - run: npx serve out -l 4173 &
      - run: npx wait-on http://localhost:4173 --timeout 60000
      - name: Run axe-core CLI against build output
        # Bad: --tags wcag22aa だけだと WCAG 2.2 で追加されたルールしか検査しない
        # Good: 2.0 / 2.1 / 2.2 の A・AA タグをまとめて指定する
        # ChromeDriver はランナーの Chrome に合わせて入っているもの（$CHROMEWEBDRIVER）を使う。省略すると依存の chromedriver が使われ、版違いで失敗しうる
        run: npx @axe-core/cli http://localhost:4173 --tags wcag2a,wcag2aa,wcag21a,wcag21aa,wcag22aa --exit --chromedriver-path "$CHROMEWEBDRIVER/chromedriver"
```

**出典引用**:
> "Automated checks catch roughly half to two-thirds of accessibility defects...Treat this action as the floor, not the audit."
> ([A zero-config accessibility gate for GitHub Actions (axe-core, WCAG 2.2, one step)](https://dev.to/syntropydigital/a-zero-config-accessibility-gate-for-github-actions-axe-core-wcag-22-one-step-29jf), セクション "What it does not do") ※2026-09-19に実際にfetch成功

**出典**:
- [A zero-config accessibility gate for GitHub Actions (axe-core, WCAG 2.2, one step)](https://dev.to/syntropydigital/a-zero-config-accessibility-gate-for-github-actions-axe-core-wcag-22-one-step-29jf) (dev.to、設定パターンのみ参考。紹介されている個別 Action は単独ソースの検証不能なサードパーティ製のため未採用) ※2026-09-19 fetch
- [@axe-core/cli README](https://github.com/dequelabs/axe-core-npm/blob/develop/packages/cli/README.md) と [webdriver.ts](https://github.com/dequelabs/axe-core-npm/blob/develop/packages/cli/src/lib/webdriver.ts) (Deque 公式、`--chromedriver-path`、`browser-driver-manager` での Chrome と ChromeDriver の導入、既定は依存の `chromedriver` パッケージを使う) ※2026-10-25 確認
- [actions/runner-images: Ubuntu 24.04](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md) (GitHub 公式、Google Chrome と ChromeDriver の版、`CHROMEWEBDRIVER` 環境変数) ※2026-10-25 確認

**バージョン**: axe-core（WCAG 2.2 AA ルールセット）/ @axe-core/cli 4.14（依存の chromedriver は 152 系）
**確信度**: 中（axe-core 自体は業界標準だが、記事の具体的な実装は単独ソース）
**最終更新**: 2026-10-25

---

### 14. AIエージェントによるコミット量増加でCIが律速になる場合、まずゲートジョブを軽くしてからシャーディングする

AIコーディングエージェントの普及でPR・コミットの生成速度が上がり、検証（CI）がボトルネックになるケースが増えている。対処の優先順位は「まず全体をブロックする小さなゲートジョブ（lint・typecheck・変更検知等）を軽量化し、その後にテストシャーディングへ進む」。ゲートジョブが遅いままシャード数だけ増やしても、律速要因はゲート側に残る。

**根拠**:
- 後続の並列ジョブはすべてゲートジョブの完了を待つため、ゲートの所要時間はそのままクリティカルパスに乗る。シャード数を増やしてもこの待ち時間は短くならない（例: 8 シャードが 26 秒のゲートを待つと、8 本すべての結果が 26 秒ずつ遅れる）。`needs` で待っているジョブは起動前なので runner 時間は消費しない。ゲートが増やすのは壁時計の遅延（フィードバックが届くまでの時間）であり、runner 消費が増えるのはシャードごとに重複するセットアップのほう（次項以降）
- 変更検知・チェックアウトの浅い取得（`fetch-depth: 1` やsparse/blobless checkout）でゲートジョブ自体の所要時間を削減できる
- 静的チェック（lint/typecheck/format/依存監査）は互いに依存しないが、短いチェックごとにジョブを分ける（matrix で展開するのも同じ）とチェックアウト・依存インストールがジョブ数だけ重複する。1 ジョブの中で順に実行してセットアップを 1 回にまとめる（課金面は Rule #12、同一ジョブ内の並列化は Rule #11、テストシャーディングは Rule #10 を参照）
- セットアップコスト（依存インストール・キャッシュ復元）を十分削減できてから初めてテストシャーディングの効果が最大化される。セットアップが遅いままシャード数を増やすと、シャードごとに重複するセットアップコストが積み上がる
- ネイティブ実装のコンパイラ／型チェッカーへの切り替えや、フル型グラフ構築を避けるAST解析ベースのlintルール書き換えなど、ツールチェーン自体の高速化も律速緩和に効く

**コード例（短い静的チェックを 1 ジョブにまとめる）**:
```yaml
jobs:
  # Bad: lint / typecheck / format を別ジョブや matrix に分け、セットアップをジョブ数だけ繰り返す
  # Good: 1 ジョブにまとめ、チェックアウトと依存インストールを 1 回で済ませる
  fast-checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 1, persist-credentials: false }
      - uses: actions/setup-node@v7
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run format:check
      - run: npm run audit:deps
```

**出典引用**:
> "If eight test shards cannot start until one 26-second gate finishes, that gate is on the critical path eight times over."
> ([AI Coding Agents Made CI the Bottleneck. Here Is the Fix, Step by Step.](https://dev.to/jamilxt/ai-coding-agents-made-ci-the-bottleneck-here-is-the-fix-step-by-step-1koj), セクション "Lever 1: gate jobs, the tiny jobs that block everything") ※2026-09-22に実際にfetch成功

> "Agents have made it exponentially faster to ship code, but validating those changes hasn't quite kept up at the same rate."
> ([AI coding has made CI a bottleneck, so we reworked ours to keep up](https://linear.app/now/ci-bottleneck-reworked), セクション "Introduction") ※2026-09-22に実際にfetch成功

**出典**:
- [AI Coding Agents Made CI the Bottleneck. Here Is the Fix, Step by Step.](https://dev.to/jamilxt/ai-coding-agents-made-ci-the-bottleneck-here-is-the-fix-step-by-step-1koj) (dev.to jamilxt、計測→ゲート最適化→セットアップ削減→バッチ化→シャーディングの優先順位とYAML例) ※2026-09-22に実際にfetch成功
- [AI coding has made CI a bottleneck, so we reworked ours to keep up](https://linear.app/now/ci-bottleneck-reworked) (Linear公式ブログ、sparse/blobless checkout・ネイティブ型チェッカーへの切替・AST解析ベースのlint書き換え・7つの短いチェックを2ジョブにバッチ化した実例) ※2026-09-22に実際にfetch成功

**バージョン**: GitHub Actions（全プラン共通）
**確信度**: 高（Linear公式ブログ + dev.to、異なる著者2記事・コード例あり）
**最終更新**: 2026-10-25

---

### 15. 2026-09-23 に Node 20 が GitHub Actions から撤去済み — `node20` を宣言するアクションを棚卸しして `node24` 対応版へ更新する

GitHub は 2026-09-23 に Actions ランナーから Node 20 を完全に撤去し、JavaScript アクションは Node 24 で実行される。
`runs.using: node20` のまま更新されていないアクション（古いメジャータグ・SHA ピン留めされた旧版・サードパーティの composite アクション内部のピン留め）は動作しなくなる可能性があるため、Dependabot / Renovate の自動 PR が届かない参照を含めて棚卸しする。
GitHub 公式（first-party）アクションは Node 24 対応済みなので、最新版へ更新する。

**根拠**:
- GitHub 公式 changelog で「Node 20 は GitHub Actions で利用不可」「ランナーは JavaScript アクションに Node 24 を使う」と明言されており、一時回避策は残っていない（回避用環境変数に頼る運用は終了）
- Node 24 は macOS 13.4 以前と ARM32 を公式サポートしないため、該当するセルフホストランナーは別途対応が必要
- SHA ピン留め（本ファイル Rule #9）は不変性を保証する一方で、**旧版に固定されたまま更新が止まる**リスクを持つ。ピン留めしたら定期更新（Renovate 等）とセットで運用する
- 個人ブログの実測では、宣言が `node20` でもランナーが Node 24 を選ぶ挙動が報告されている（公式記述は「動作しなくなる」で表現が異なるため、挙動差は自環境の実行ログで確認する）

**コード例**:
```bash
# 利用中アクションの runs.using を確認する（第三者の記事で紹介された手順）
gh api "repos/actions/checkout/contents/action.yml?ref=v4" --jq .content | base64 -d | grep using:

# 組織内の node20 宣言を検索する
gh search code node20 --owner YOUR_ORG --filename action.yml
```
```yaml
# アクション自作者向け: action.yml のランタイムを更新して新リリースを出す
runs:
  using: node24   # Bad: node20
  main: dist/index.js
```

**出典引用**:
> "update its `runs.using` value to `node24` and publish a new release as soon as possible."
> ([Node 20 is no longer available in GitHub Actions](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions), GitHub Changelog, セクション "Recommended migration") ※2026-10-01に実際にfetch成功

**出典**:
- [Node 20 is no longer available in GitHub Actions](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions) (GitHub Changelog、公式) ※2026-10-01 fetch
- [GitHub Actions Removed Node 20. Find Every node20 Action You Still Run](https://dev.to/devopsdaily/github-actions-removed-node-20-find-every-node20-action-you-still-run-1eai) (dev.to、棚卸しコマンドと SHA ピン留め・composite 内部参照の盲点) ※2026-10-01 fetch

**バージョン**: GitHub Actions ランナー（2026-09-23 以降）
**確信度**: 高
**最終更新**: 2026-10-01

---

### 16. GitHub Actions の依存は workflow dependency lockfile（`actions.lock`）で固定し、CI で鮮度を検証する — reusable workflow の呼び出しは対象外なので完全長 SHA で固定する（2026-10-28 GA）

タグやブランチは後から動かせるため、同じ `uses:` 参照でも次回実行時に別コードを指しうる。GitHub が 2026-10-14 に public preview で公開し、2026-10-28 に一般提供（GA）とした workflow dependency lockfile は、レビュー済みのコミットを `.github/workflows/actions.lock` に記録し、workflow ファイル側は通常の参照のまま実行時は記録済みコミットを使わせる。Rule #9 の SHA ピン留めを `uses:` ごとに手で書き換える代わりに、推移的依存（アクション内部の `uses:`）まで一括で固定できる。ただし reusable workflow の呼び出し（`jobs.<job_id>.uses`）は lockfile では固定されないため、従来どおり完全長のコミット SHA で参照する（reusable workflow の中の依存は、その workflow を定義しているリポジトリの lockfile が固定する）。

**根拠**:
- 公式 changelog: ロックは「依存が安全か」を判定しない。`Locking does not determine whether the dependency itself is safe, so review dependencies before locking them.` — ロック前のレビューが前提
- 公式 docs は、lockfile を導入したリポジトリでは workflow ファイル内の SHA ピン留めは不要になるとしている（lockfile が対象にするアクションについて。reusable workflow の呼び出しは対象外）。ただし lockfile にない依存（未 onboard の workflow を含む）は従来どおり完全長 SHA が必要で、workflow 単位で段階的に移行する
- onboard 済み workflow は全依存に lockfile エントリが必要になる（公式）。依存を追加・削除したら `gh actions-lock` を再実行し、PR では `gh actions-lock --verify` で lockfile が古くないかを検証する。古いとエラーで終了するため、必須チェックにできる（公式）
- Dependabot version updates は onboard 済み workflow の lockfile エントリを同じ PR で再生成する。ロック更新が人手の作業にならない
- lockfile は「差分を読む人がいて初めてセキュリティ統制になる」。レビュー時は変更された `commit`、`owner_id` / `repo_id` の変化、新規の推移的 `uses:`、`workflows` セクションから消えた workflow を確認する
- reusable workflow の呼び出し（`jobs.<job_id>.uses`）は lockfile では固定されない。公式 docs は「固定するなら完全長のコミット SHA で参照する」としている（2026-12-03 時点の公式 docs。以前の版の本ルールは「呼び出しは lockfile に記録される」と書いていたが、公式の現行記述に合わせて修正した。第三者検証記事が拡張 v0.2.0 で job レベルの呼び出しが記録されなかったと報告していたのとも整合する）。reusable workflow の中の依存は呼び出し側の lockfile の対象外で、定義しているリポジトリの lockfile が担う（公式）。共有 workflow を置くリポジトリから先に onboard する
- 実行時、ロックしたコミットが記録したタグ・ブランチから到達できない場合（フォークにだけ存在するコミットや、タグの付け替えで外れたコミット）は、GitHub がその実行を拒否する（公式）。onboard 済みのアクションでは、SHA ピン留めだけでは防げないフォーク由来のコミット（impostor commit）を GitHub 側が実行時に弾く（OWASP GitHub Actions Security Cheat Sheet も同旨）
- lockfile が固定するのは「どのアクションのコードが動くか」だけで、入力値・シークレット・ランナーイメージは対象外（公式）
- 制約（GA 時点）: 対象は GitHub Enterprise Cloud（データレジデンシー含む）/ Team / Free で、GHES は含まれない（preview 時の公式 changelog。GA の changelog も同じプランを挙げている）。GA 後は Enterprise / organization / repository の管理者が「Require lockfile」ポリシーで導入を強制できる（公式 changelog）。コンテナイメージのタグがロックされない点は第三者検証記事による
- すでに `uses:` を SHA でピン留めしている workflow を onboard すると、拡張が `uses:` をタグ表記に書き換えたと報告されている（SHA は lockfile 側に移る）。PR では `uses:` の差分だけでなく `actions.lock` の `commit` が元の SHA と一致することを見る。同じ記事は、CI で使う拡張自体も `gh extension install github/gh-actions-lock --pin <版>` で固定している

**コード例**:
```bash
# Good: gh 拡張を導入し、workflow を 1 本ずつ onboard して lockfile を生成・コミット
gh extension install github/gh-actions-lock
# 生成物: .github/workflows/actions.lock（手編集しない）

# PR の CI では lockfile が最新かを変更なしで検証する（古いとエラーで終了するので、必須チェックにできる）
gh actions-lock --verify
```

```yaml
# .github/workflows/actions.lock（生成物の抜粋）
workflows:
    '.github/workflows/release.yml':
        - 'actions/checkout@v4.4.0'
dependencies:
    'actions/checkout@v4.4.0':
        ref: 'v4.4.0'
        commit: 'sha1-11d5960a326750d5838078e36cf38b85af677262'
        owner_id: ...
        repo_id: ...
```

```yaml
# reusable workflow の呼び出しは lockfile の対象外 — 完全長 SHA で固定する
jobs:
  deploy:
    # Good
    uses: octo-org/shared-workflows/.github/workflows/deploy.yml@0123456789abcdef0123456789abcdef01234567 # v2.3.0
    # Bad: lockfile があってもタグの付け替えで別コードが動く
    # uses: octo-org/shared-workflows/.github/workflows/deploy.yml@v2
```

**アンチパターン**:
- lockfile を生成しただけでレビューせずマージする（悪意ある更新を固定化しうる）
- `@v7` や `@v7.0.1` のようなタグ参照のまま放置する（タグは force push で書き換えられうる。2026 年 3 月の `aquasecurity/trivy-action` への攻撃では、ほとんどのバージョンタグが書き換えられたと報告されている）
- onboard していない workflow があるのに「SHA ピン留めは不要になった」と判断して Rule #9 を外す
- lockfile を入れたからと reusable workflow の呼び出しを `@v1` / `@main` のまま残す（lockfile では固定されない）

**出典引用**:
> "Locking does not determine whether the dependency itself is safe, so review dependencies before locking them."
> ([GitHub Actions: Workflow lockfiles in public preview](https://github.blog/changelog/2026-10-14-github-actions-workflow-lockfiles-in-public-preview/), GitHub changelog 本文) ※2026-10-24に実際にfetch成功

> "A lockfile is only a security control if someone reads the diff."
> ([What Are GitHub Actions Lockfiles, and Do They Replace SHA Pinning?](https://dev.to/alisa_hester_1/what-are-github-actions-lockfiles-and-do-they-replace-sha-pinning-3kg0), セクション "Verifying and reviewing changes") ※2026-10-24に実際にfetch成功

> "Lockfiles help protect against unexpected dependency changes, but they don’t determine whether a dependency is safe. Review dependencies before locking them."
> ([GitHub Actions workflow lockfiles are generally available](https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/), GitHub Changelog 本文) ※2026-10-29に実際にfetch成功

**出典**:
- [GitHub Actions: Workflow lockfiles in public preview](https://github.blog/changelog/2026-10-14-github-actions-workflow-lockfiles-in-public-preview/) (GitHub Changelog 公式、機能概要・有効化手順・対象プラン) ※2026-10-24に実際にfetch成功
- [GitHub Actions workflow lockfiles are generally available](https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/) (GitHub Changelog 公式、2026-10-28 に GA。Require lockfile ポリシー・stale 検証・Dependabot 連携) ※2026-10-29に実際にfetch成功
- [GitHub Actions で checkout@v7 のようなバージョン指定を書くのはやめよう！ 時代は actions.lock！](https://zenn.dev/progate/articles/24b1140180300c) (Zenn / Progate Tech Blog、タグ書き換え事例と、lockfile が内部アクションの依存まで固定できる点の解説) ※2026-10-29に実際にfetch成功
- [What Are GitHub Actions Lockfiles, and Do They Replace SHA Pinning?](https://dev.to/alisa_hester_1/what-are-github-actions-lockfiles-and-do-they-replace-sha-pinning-3kg0) (dev.to、`--verify` 検証・レビュー観点・reusable workflow の制約を第三者検証) ※2026-10-24に実際にfetch成功
- [Locking action dependencies in a repository's workflows](https://docs.github.com/en/actions/how-tos/secure-your-work/lock-workflow-dependencies) (GitHub Docs、onboard 済み workflow では Dependabot の version update が同じ PR で lockfile エントリを再生成する。workflow の onboard は Dependabot が代行しない。reusable workflow の依存は定義側のリポジトリの lockfile が担い、共有 workflow のリポジトリから先に onboard する) ※2026-10-25 確認
- [Workflow dependency lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles) (GitHub Docs、onboard 済み workflow は全依存が lockfile に必要。推移的依存と reusable workflow を固定し、reusable workflow の中の依存は定義側の lockfile。lockfile を導入したリポジトリでは workflow ファイル内の SHA ピン留めは不要) ※2026-10-25 確認
- [Workflow dependency lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles) (GitHub Docs、2026-12-03 再確認: reusable workflow の呼び出し `jobs.<job_id>.uses` は固定されず完全長 SHA で参照する。フォークにだけ存在する・到達できないコミットは実行時に拒否。入力値・シークレット・ランナーイメージは対象外) ※2026-12-03に実際にfetch成功
  > "It doesn't pin calls to reusable workflows (`jobs.<job_id>.uses`). To pin a reusable workflow, reference it by its full commit SHA."
- [docs: add workflow dep lockfile guidance to GitHub Actions cheat sheet (#3083)](https://github.com/OWASP/CheatSheetSeries/commit/77be18837a107ccf5cbcefc9d6b148b4e6f1f44e) (OWASP GitHub Actions Security Cheat Sheet、lockfile は reusable workflow を固定しない・impostor commit を実行時に拒否・Require lockfile ポリシー) ※2026-12-03に実際にfetch成功
  > "Lockfiles do **not** pin reusable workflow calls (`jobs.<job_id>.uses`). Keep pinning those to a full commit SHA."
- [Enforcing lockfiles for action dependencies](https://docs.github.com/en/actions/how-tos/administer/enforce-workflow-lockfiles) (GitHub Docs、PR で `gh actions-lock --verify` を実行し、lockfile が古いとエラーで終了するので必須チェックにできる) ※2026-10-25 確認
- [GitHub Actions の workflow lockfile を導入した話](https://zenn.dev/yamap_dev/articles/a3fe8e5c0e32b0) (Zenn / YAMAP テックブログ、SHA 固定からの移行と `--verify` ワークフローの例) ※2026-12-21に実際にfetch成功
  > "SHA で固定していた uses: は拡張によってタグ表記に書き換えられました。"
  > (セクション "uses: がタグ表記に戻る")

**バージョン**: GitHub Actions workflow dependency lockfiles（public preview 2026-10-14〜、GA 2026-10-28〜）/ `gh-actions-lock` 拡張（pre-1.0）
**確信度**: 高（機能、ロック前レビューの前提、SHA ピン留めとの関係、`--verify`、reusable workflow の呼び出しが固定されない点、フォーク由来コミットの実行時拒否、Dependabot による再生成は GitHub 公式。コンテナイメージのタグと拡張 v0.2.0 の挙動は第三者検証記事のみ。GA 済みだが拡張は pre-1.0 のため仕様変更の可能性あり）
**最終更新**: 2026-12-21

---

### 17. 本番の認証情報は Repository secrets ではなく Environment secrets に置き、environment に Deployment branches（`main` のみ）・Required reviewers・Prevent self-review を設定する

リポジトリに write 権限を持つアカウントは、Repository secrets を実質的に読める。write 権限のトークンやボットアカウントが侵害されると、`main` を経由せず任意のブランチに push したワークフロー（`on: push`）からシークレットを持ち出せる。
本番デプロイの認証情報は `environment: production` を参照するジョブだけが使える Environment secrets に移し、environment 側の保護ルール（使えるブランチ・承認者・自己承認の禁止・管理者バイパスの禁止）を**リポジトリ設定で**強制する。ワークフロー YAML の `on.push.branches` を絞るだけでは、侵害されたブランチ上のワークフロー定義そのものが信用できないため防げない。

**根拠**:
- 公式は、write 権限を持つユーザーはリポジトリに設定されたすべてのシークレットを読めると明記している
- Environment secrets は environment を参照するジョブにだけ渡り、承認が必要な environment では承認されるまでジョブはシークレットにアクセスできない（公式）。Deployment branches and tags はワークフロー実行の `GITHUB_REF` と照合されるため、`main` に限定すれば一時ブランチからは使えない
- Prevent self-review を有効にすると、デプロイを開始したユーザーは自分では承認できない（公式）。単一アカウントの侵害だけでは承認まで通らない
- 2026-12 の HashiCorp の CI 侵害では、侵害されたボット 2 件が一時ブランチに `on: push` のワークフローやテストコードを push し、デフォルトブランチを変更しないまま複数リポジトリからシークレットを持ち出したと報告されている。ブランチ保護は保護対象ブランチへの変更を制御するもので、他のブランチ上のワークフロー実行は止めない
- プラン制約がある（公式）: GitHub Free では private リポジトリで Environment secrets を使えない。Required reviewers と管理者バイパスの禁止は、Free / Pro / Team では public リポジトリのみ。private リポジトリで承認を強制するには Enterprise が必要
- self-hosted runner は environment を使っても隔離されないため、Environment secrets も Repository secrets と同じ扱いで守る（公式）
- LLM の API キーを使う PR 判定ワークフローでも同じ。判定用ワークフローだけを `pull_request_target` で既定ブランチのコードに固定しても、キーが Repository secrets に残っていれば同じリポジトリの PR が追加した別のワークフローから使える場合があると報告されている。Deployment branches は `Protected branches only` ではなく `Selected branches and tags` で `main` を名前指定する（保護規則が増えれば許可対象も増え、保護規則が無ければ全ブランチが許可されるため）

**コード例**:
```yaml
# Bad: 本番トークンを Repository secrets に置く
#  → write 権限のある侵害アカウントが、任意ブランチの on: push ワークフローから読める
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}

# Good: environment を参照するジョブだけが Environment secrets を受け取る
# リポジトリ設定 Settings → Environments → production:
#   Deployment branches and tags: Selected branches → main
#   Required reviewers: 信頼できる担当者 / Prevent self-reviews: 有効
#   Allow administrators to bypass configured protection rules: 無効
permissions:
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: ./deploy.sh
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }} # production の Environment secret
```

**アンチパターン**:
- `on.push.branches: [main]` を書いたことで、本番シークレットが他のブランチから守られたと考える
- Deployment branches を「No restriction」のまま Environment secrets に移す（どのブランチのジョブからも参照できる）
- 「Protected branches only」を選んだが、リポジトリにブランチ保護ルールが 1 つも無い（公式: その場合は全ブランチがデプロイできる）

**出典引用**:
> "Any user with write access to your repository has read access to all secrets configured in your repository."
> ([Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use), セクション "Use secrets for sensitive information") ※2026-12-08に実際にfetch成功

> "If the environment requires approval, a job cannot access environment secrets until one of the required reviewers approves it."
> ([Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments), セクション "Environment secrets") ※2026-12-08に実際にfetch成功

> "Branch Protectionによるソースコードの保護と、GitHub Actionsの実行環境の保護は別の問題であるということです。"
> ([Branch Protectionだけでは防げない？Write権限侵害に備えるGitHub Actions多層防御](https://zenn.dev/nrkr/articles/d5daafce235b0c), セクション "なぜWrite権限の侵害がGitHub Actionsにとって危険なのか") ※2026-12-08に実際にfetch成功

**出典**:
- [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) (GitHub Docs、write 権限者は全シークレットを読める・required reviewers で Environment secrets を保護) ※2026-12-08に実際にfetch成功
- [Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) (GitHub Docs、Required reviewers / Prevent self-review / Deployment branches and tags / 管理者バイパス / Environment secrets とプラン制約) ※2026-12-08に実際にfetch成功
  > "users who initiate a deployment cannot approve the deployment job, even if they are a required reviewer."
- [Branch Protectionだけでは防げない？Write権限侵害に備えるGitHub Actions多層防御](https://zenn.dev/nrkr/articles/d5daafce235b0c) (Zenn、write 権限侵害時に可能な操作の整理と、Environment secrets・起動条件・トークン権限・OIDC 信頼ポリシー・Rulesets の多層防御) ※2026-12-08に実際にfetch成功
- [【2026年12月】HashiCorp CI/CD環境への不正アクセスとリリース署名鍵の流出懸念](https://zenn.dev/tetsurou/articles/hashicorp-ci-supply-chain-attack-2026) (Zenn、侵害ボットによる一時ブランチ上の `on: push` ワークフロー・テストコード経由の持ち出しと、ブランチ保護で防げなかった理由。ベンダー分析の紹介) ※2026-12-08に実際にfetch成功
  > "ブランチ保護ルールは main 等の保護対象ブランチに対する変更を制御するものであり"
- [PRを判定するCIを、そのPRに書き換えさせない](https://zenn.dev/miyakona/articles/pr-ci-trust-boundary) (Zenn、LLM 判定用キーを Environment secrets へ移し `main` だけを名前指定で許可した移行手順と、`Protected branches only` との違い) ※2026-12-10 fetch
  > "コードを固定しても、APIキーがリポジトリのシークレットに残っていれば、同じリポジトリのPRで追加した別のワークフローから利用できる場合があります。"
  > (セクション "キーの置き場所も、PRの外へ移す")

**バージョン**: GitHub Actions（Environment secrets・保護ルールの可否はプランと public / private で異なる）
**確信度**: 高（シークレットの可視範囲・Environment secrets・保護ルールの挙動とプラン制約は GitHub 公式。侵害事例は第三者の報告）
**最終更新**: 2026-12-10

---

### 18. `schedule` トリガーは遅延・欠損を前提に、毎時 00 分を避けて `timezone` を明示し、取りこぼした枠はジョブ側の判定で回収する

GitHub Actions の `on.schedule` は時刻の保証ではない。負荷が高い時間帯（毎時 00 分を含む）には遅れ、負荷が十分に高いとキュー内のジョブが捨てられることがある。分を 00 以外にずらし、`timezone` に IANA 名を書いて UTC からの手計算をやめる。「N 日ごと」のような間隔は cron の日付欄（`*/3`）で表さず、毎日起動してジョブの中で基準日からの経過日数で対象かどうかを決める。起動が 1 回欠けても、次の起動で直近の未処理枠を拾えるようにしておく。

**根拠**:
- 公式: `schedule` は高負荷時に遅延し、毎時 00 分は高負荷の時間帯に含まれる。負荷が十分高ければキュー内のジョブがドロップされることもあり、遅延を減らすには毎時の別の分に設定するよう求めている
- 公式: 既定は UTC で、`timezone` に IANA タイムゾーン文字列を指定できる。夏時間のあるタイムゾーンでは、spring-forward で飛ばされた時刻の実行は次の有効な時刻に繰り下がる。実行されるのは既定ブランチの最新コミット、最短間隔は 5 分
- 公式: public リポジトリでは 60 日間リポジトリの活動がないと scheduled workflow が自動で無効になる。長く触らない定期実行を public リポジトリに置くなら、無効化を検知する仕組みか別の起動手段を用意する
- cron の日付欄は「月の何日か」なので、`*/3` は月ごとに 1, 4, 7, …, 31 日を選び、月替わりで連日実行になる（Qiita Tao-pyth の検証）。毎日起動して経過日数 `// 3` で枠番号を出し、最後に成功した枠番号と比べれば、月をまたいでも基準日がずれず、欠けた起動の分も次の起動で回収できる
- 遅延・欠損が許されない処理は、`schedule` ではなく外部の定刻スケジューラ（AWS EventBridge Scheduler / Cloud Scheduler など）から `workflow_dispatch` を起動する構成が勧められている（Qiita Ryanxxyy）。この場合も実行の記録と再実行の判断はジョブ側に持たせる

**コード例**:
```yaml
# .github/workflows/report.yml
on:
  schedule:
    # Good: 00 分を避け、日本時間で毎日起動する（間隔の判定はジョブ側）
    - cron: '23 4 * * *'
      timezone: 'Asia/Tokyo'
  workflow_dispatch: # 取りこぼし時の手動起動・外部スケジューラからの起動用

# Bad: 毎時 00 分に集中させ、UTC からの手計算と日付欄の */3 で「3 日ごと」を表す
# on:
#   schedule:
#     - cron: '0 19 */3 * *'
```

```python
# scripts/pending_slot.py — 基準日から 3 暦日ごとの枠のうち未処理の直近枠を返す
from datetime import date

ANCHOR = date(2027, 1, 28)
INTERVAL_DAYS = 3

def pending_slot(today: date, last_success: int | None) -> int | None:
    age = (today - ANCHOR).days
    if age < 0:
        return None
    slot = age // INTERVAL_DAYS
    if last_success is not None and slot <= last_success:
        return None  # 処理済み
    return slot  # 前回の起動が欠けていても直近の枠を拾う
```

**アンチパターン**:
- `schedule` の起動時刻を締め切りのある処理（請求・監査・定時通知）の保証として扱う
- 未処理の枠を記録せず「今日が対象日なら処理する」だけで判定し、対象日の起動が欠けたら次の枠まで何もしない
- 全期間分が必要な処理（請求など）で、直近 1 枠だけを回収する判定を使う（未処理の枠を別途記録して順に処理する）

**出典引用**:
> "The schedule event can be delayed during periods of high loads of GitHub Actions workflow runs. High load times include the start of every hour. If the load is sufficiently high enough, some queued jobs may be dropped."
> ([Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), セクション "schedule") ※2026-12-16に実際にfetch成功

> "毎日起動し、処理対象かどうかをプログラム側で判定すると、月をまたいでも基準日が変わりません。"
> ([GitHub Actionsの */3 はなぜ月末にずれるのか：3暦日ごとの処理と実行漏れ対策](https://qiita.com/Tao-pyth/items/3862e32c02aed437c685), セクション "月が替わると */3 の数え直しが起きる") ※2026-12-16に実際にfetch成功

**出典**:
- [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) (GitHub 公式 docs、`schedule` の遅延・ドロップ、`timezone`、DST の繰り下げ、60 日で無効化、最短 5 分) ※2026-12-16に実際にfetch成功
  > "By default, scheduled workflows run in UTC. You can optionally specify a timezone using an IANA timezone string for timezone-aware scheduling."
- [GitHub Actionsの */3 はなぜ月末にずれるのか：3暦日ごとの処理と実行漏れ対策](https://qiita.com/Tao-pyth/items/3862e32c02aed437c685) (Qiita、日付欄 `*/3` の月替わりのずれと、経過日数での枠判定・直近の未処理枠の回収。合成データでの判定検証) ※2026-12-16に実際にfetch成功
- [GitHub Actions の cron（schedule）が遅れる・60日で止まる原因と定刻実行の対策](https://qiita.com/Ryanxxyy/items/7a6d0add55ee50cd57e7) (Qiita、00 分を避ける・`timezone: 'Asia/Tokyo'`・外部スケジューラから `workflow_dispatch` を起動する構成) ※2026-12-16に実際にfetch成功
  > "注意点として、0 分ちょうどを避けて 7 9 * * 1-5 や 13 9 * * 1-5 のようにずらすだけでも遅延はかなり減ります。"

**バージョン**: GitHub Actions（`timezone` キーは 2026-12-16 時点の公式 docs に記載）
**確信度**: 高（遅延・ドロップ・`timezone`・60 日の無効化は GitHub 公式。日付欄のずれと枠判定は異なる著者の 2 記事 + コード例）
**最終更新**: 2026-12-16

---

### 19. キャンセルの SIGINT はステップの入口プロセスにしか送られない前提で、止めたいプロセスは `exec` で入口に据え、Docker コンテナの後片付けは `if: always()` のステップと次回起動前の掃除の 2 か所で行う

workflow run をキャンセルすると、ランナーは `run` ステップの入口プロセス（bash 等）に SIGINT を送り、7500 ms 待って SIGTERM、さらに 2500 ms 待ってプロセスツリーを kill する。`bash → make → docker run` のように入口の下に処理がぶら下がっていると、中断の合図を受け取って後片付けするのは入口の bash だけになり、`docker run --rm --init` を付けてもデーモンが動かすコンテナが残ったと報告されている。
中断処理を持つツール（Terraform 等）は `exec` で入口プロセスと置き換えて合図を直接受け取らせ、合図が届かない構成（Docker デーモン配下のコンテナ等）は、決まった名前を付けて `if: always()` の後片付けステップで消し、ランナーごと落ちた場合に備えて次の起動前にも同じ名前で消す。

**根拠**:
- 公式 docs は、キャンセル時の SIGINT / SIGTERM の送り先を「ステップの入口プロセス」（JavaScript action は node、コンテナ action は docker、`run` はシェル）としている。孫プロセスに合図が届くかは入口プロセスの振る舞い次第になる
- `always()` は「キャンセルされても実行される」と公式に定義されており、ジョブがキャンセルされても後片付けのステップを走らせられる。一方で後片付けステップ自体もランナー停止時は動かないため、次回起動前の掃除と組み合わせる
- Zenn の記事では、Linux ランナーで `bash → make → docker run` の lint をインストール中にキャンセルした回だけ、末尾の `if: always()` ステップがコンテナを見つけて削除した（成功した回は `--rm` で消えていた）。成功時のログだけを見ていると残骸に気づけない
- 同記事では `run: exec terraform plan -input=false` にすると、キャンセル時に Terraform 自身が `Interrupt received` を出して約 2.4 秒で終了したと報告されている（確認は plan の 1 回のみ。apply の中断は未検証）。SIGTERM 後 2500 ms でプロセスツリーが kill されるため、中断処理が長いツールは猶予内に終わらない場合がある

**コード例**:
```yaml
# Good: 中断処理を持つツールは exec で入口プロセスに据える
- name: Plan
  run: exec terraform plan -input=false

# Good: 合図が届かないコンテナは決まった名前で起動し、キャンセル・失敗後も消す
- name: Lint
  run: |
    docker rm -f "lint-${RUNNER_NAME}" 2>/dev/null || true   # 前回ランナーごと落ちた残骸を先に消す
    docker run --rm --name "lint-${RUNNER_NAME}" my-lint-image yarn lint
- name: Remove lint container
  if: always()
  continue-on-error: true
  run: docker rm -f "lint-${RUNNER_NAME}" 2>/dev/null || true

# Bad: 入口の bash → make → docker CLI の先にあるコンテナへ合図が届く前提で --rm / --init に任せる
- name: Lint
  run: make frontend.lint.docker   # 中で docker run --rm --init ...
```

**アンチパターン**:
- `docker run --init` を付ければ CI のキャンセルでもコンテナが止まると考える（`--init` はコンテナ内の PID 1 の問題で、ランナーから Docker CLI まで合図が届くかとは別）
- 後片付けステップを `if: success()`（既定）のままにし、キャンセル・失敗の回に何も消さない
- 成功した回のログだけで「後片付け不要」と判断する（キャンセルした回で残るものを確認する）

**出典引用**:
> "For steps that need to be canceled, the runner machine sends SIGINT/Ctrl-C to the step's entry process"
> ([Workflow cancellation reference](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-cancellation), セクション "Workflow cancellation reference") ※2026-12-18に実際にfetch成功

> "ランナーの実装を読むと、キャンセル時にはまずステップとして起動したプロセスの PID に SIGINT を送っていました。"
> ([GitHub Actions をキャンセルしたあと、Docker のコンテナと Terraform のロックはどうなるか](https://zenn.dev/yamamotosaishu/articles/actions-cancel-docker-terraform), セクション "ランナーが合図を送る PID") ※2026-12-18に実際にfetch成功

**出典**:
- [Workflow cancellation reference](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-cancellation) (GitHub 公式 docs、SIGINT → 7500 ms → SIGTERM → 2500 ms → プロセスツリー kill、`if` 条件の再評価) ※2026-12-18に実際にfetch成功
  > "If the process doesn't exit within 7500 ms, the runner will send SIGTERM/Ctrl-Break to the process, then wait for 2500 ms for the process to exit."
- [Evaluate expressions in workflows and actions — always](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions) (GitHub 公式 docs、`always()` はキャンセル時も実行される) ※2026-12-18に実際にfetch成功
  > "Causes the step to always execute, and returns true, even when canceled."
- [GitHub Actions をキャンセルしたあと、Docker のコンテナと Terraform のロックはどうなるか](https://zenn.dev/yamamotosaishu/articles/actions-cancel-docker-terraform) (Zenn、`bash → make → docker run` でキャンセル時にコンテナが残る観測、決まった名前での後片付け、`exec terraform plan`) ※2026-12-18に実際にfetch成功
  > "exec を付けると、いまのシェルが同じ PID のまま Terraform に置き換わります。"

**バージョン**: GitHub Actions（GitHub-hosted / self-hosted runner 共通の公式仕様。記事の検証は Linux ランナー）
**確信度**: 高（シグナルの送り先と猶予時間、`always()` の挙動は GitHub 公式。Docker / Terraform での観測は 1 記事）
**最終更新**: 2026-12-18

---

### 20. `run:` でコマンドを `| tee` や `| tail` につなぐときは `shell: bash` を明示し、テストの失敗をパイプで隠さない

Linux / macOS のランナーで `shell` を書かないと、`bash` は `-e` だけで起動され、`pipefail` は付かない。`npm test | tee test.log` はテストが失敗しても `tee` の終了コード 0 が返り、ステップは成功になる。`shell: bash` と書けば `-eo pipefail` で実行され、パイプの途中の失敗でもステップが落ちる。
ワークフロー全体に効かせるなら `defaults.run.shell: bash` を 1 か所に書く。

**根拠**:
- GitHub 公式 docs: 既定の fail-fast は `set -e` で、`shell: bash` を指定すると `-o pipefail` も適用される
- `set -e` はパイプラインの最後のコマンドの終了コードしか見ない。`false | tail -n1` の後の行は `-e` だけでは実行され、`-eo pipefail` では止まる（bash で確認）
- 副作用がある: `grep` が 1 行も見つけられないときの終了コード 1 と、`head` が先に終わって左のコマンドが止められたときの 141 も失敗になる。その行だけ、出力をファイルに書いて終了コードを控える形に変える

**コード例**:
```yaml
# Good: ワークフロー全体で pipefail を有効にする
defaults:
  run:
    shell: bash

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      # checkout と setup は #1 の Composite Action
      - run: npm test | tee test.log

      # Good: grep の「見つからない」を失敗にしたくないときは、終了コードを先に控える
      - run: |
          code=0
          npm run lint > lint.log 2>&1 || code=$?
          grep "warning" lint.log || true
          exit "$code"
```

```yaml
# Bad: shell の指定が無いので、npm test が失敗しても tee の成功でステップが通る
steps:
  - run: npm test | tee test.log
```

**アンチパターン**:
- `set -e` があるからパイプの失敗でも止まると考える
- Composite Action の `run` を、呼び出し元の `defaults.run` に任せる（Composite Action の `run` ステップには `shell` の指定が必須）

**出典引用**:
> "When shell: bash is specified, -o pipefail is also applied to enforce early exit from pipelines that generate a non-zero exit status."
> ([Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), セクション "Exit codes and error action preference") ※2026-12-23に実際にfetch成功

> "Linux では、何も書かないと set -e だけが付き、結果の表の set -e の行と同じく止まりません。"
> ([AIが失敗に気づけない書き方を、AI自身が3回に1回していた](https://zenn.dev/husenn/articles/exit-code-hidden-by-pipe), セクション "3. GitHub Actions では shell: bash を書く") ※2026-12-23に実際にfetch成功

**出典**:
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) (GitHub 公式 docs、`shell` ごとの起動コマンドと fail-fast の既定) ※2026-12-23に実際にfetch成功
- [Metadata syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax) (GitHub 公式 docs、Composite Action の `runs.steps[*].shell`) ※2026-12-23に実際にfetch成功
- [AIが失敗に気づけない書き方を、AI自身が3回に1回していた](https://zenn.dev/husenn/articles/exit-code-hidden-by-pipe) (Zenn Oskra、`tail` / `tee` / `grep` につないだときの終了コードの比較と、`pipefail` の副作用) ※2026-12-23に実際にfetch成功

**バージョン**: GitHub Actions（Linux / macOS ランナー）。Windows の既定は PowerShell
**確信度**: 高（`shell: bash` の挙動は GitHub 公式。パイプの終了コードは bash で確認）
**最終更新**: 2026-12-23

---

### 21. PR の CI 結果は「どのコミットを検査したか」を SHA で確かめる — `pull_request` の既定は PR の先端ではなく、取り込み先と合わせたテスト用マージコミットを検査する

`pull_request` イベントの `GITHUB_SHA` は PR ブランチの最新コミットではなく、取り込み先にマージした場合を試すコミットを指す。`actions/checkout` も既定ではこれを取得する。手元で通るテストが CI だけで落ちたら、まず `main` 側の変更との組み合わせを疑う。
既定のまま組み合わせを検査し、`ref` を PR の先端に変えて緑にしない。先端だけを検査すると、`main` で改名された関数を呼ぶ変更のような、競合なしで壊れるマージを見逃す。

**根拠**:
- GitHub 公式 docs: `pull_request` の `GITHUB_SHA` は PR のマージブランチの最後のマージコミット。先端の SHA は `github.event.pull_request.head.sha` で取る
- GitHub 公式 docs: 必須チェックは最新のコミットで通っている必要があり、以前のコミットの成功では満たされない。テスト用マージコミットに結果が付いていればそちらが、無ければ先端が判定に使われる。PR のマージ欄に "Showing checks for the merge commit" と出ていれば前者
- 修正を push した直後に届く成功通知は、1 つ前のコミットのものでありうる。PR 番号とチェック名は同じなので、SHA を見ないと区別できない
- 競合なくマージできても、片方が改名した関数をもう片方が呼んでいると、両ブランチ単独では通るテストがマージコミットでだけ落ちる（2 つの記事が別々の例で説明している）

**コード例**:
```yaml
# Good: 既定の checkout（テスト用マージコミット）で検査し、どの SHA を検査したかをログに残す
on: pull_request

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7 # 実際には SHA でピン留めする（#9）
      - name: 検査したコミットを記録する
        env:
          PR_HEAD: ${{ github.event.pull_request.head.sha }}
        run: echo "head=$PR_HEAD event_sha=$GITHUB_SHA checkout=$(git rev-parse HEAD)"
      - run: npm ci && npm test
```

```yaml
# Bad: CI だけで落ちるからと先端を検査する（main と合わせたときの壊れ方が見えなくなる）
- uses: actions/checkout@v7
  with:
    ref: ${{ github.event.pull_request.head.sha }}
```

```bash
# PR の先端とテスト用マージコミットの SHA を取り、それぞれに付いたチェックを見る（マージ前の PR）
gh api "repos/OWNER/REPO/pulls/123" --jq '{head: .head.sha, test_merge: .merge_commit_sha, mergeable}'
gh api "repos/OWNER/REPO/commits/<SHA>/check-runs" --jq '.check_runs[] | [.name, .status, .conclusion] | @tsv'
```

`mergeable` が `null` の間は GitHub が計算中なので、少し待って取り直す。先端で切り分けたいときは、既定のジョブを残したまま比較用のジョブを足す。

**アンチパターン**:
- エージェントやレビュアーが「CI は緑」とだけ報告する（対象の SHA とチェック名を添える）
- REST API でマージを自動化するときに `sha` を指定しない（判断した後に push されたコミットまで取り込みうる。`sha` には PR の先端を渡す）

**出典引用**:
> "Note that GITHUB_SHA for this event is the last merge commit of the pull request merge branch."
> ([Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), セクション "pull_request") ※2026-12-24に実際にfetch成功

> "For an open, mergeable pull request (PR) on GitHub.com, GITHUB_SHA in a pull_request run identifies a temporary test merge commit."
> ([Why Doesn’t GITHUB_SHA Match the Last Commit on My Pull Request?](https://dev.to/learningpathx/why-doesnt-githubsha-match-the-last-commit-on-my-pull-request-53lh), 冒頭) ※2026-12-24に実際にfetch成功

> "SHAが変わっていれば、新しいSHAの結果を確認します。"
> ([そのCIはどのコミットで通ったか。GitHubのPRで確かめる](https://zenn.dev/innovatelink/articles/github-ci-check-commit), セクション "マージ前に、見ていたSHAをもう一度確かめる") ※2026-12-24に実際にfetch成功

**出典**:
- [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) (GitHub 公式 docs、`pull_request` の `GITHUB_SHA` / `GITHUB_REF`) ※2026-12-24に実際にfetch成功
- [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks) (GitHub 公式 docs、必須チェックがどちらのコミットで判定されるか) ※2026-12-24に実際にfetch成功
- [REST API endpoints for pull requests](https://docs.github.com/en/rest/pulls/pulls) (GitHub 公式 docs、`mergeable` とマージ前後の `merge_commit_sha`、マージ時の `sha`) ※2026-12-24に実際にfetch成功
- [そのCIはどのコミットで通ったか。GitHubのPRで確かめる](https://zenn.dev/innovatelink/articles/github-ci-check-commit) (Zenn InnovateLink、`gh api` で SHA とチェックを照合する手順) ※2026-12-24に実際にfetch成功
- [Why Doesn’t GITHUB_SHA Match the Last Commit on My Pull Request?](https://dev.to/learningpathx/why-doesnt-githubsha-match-the-last-commit-on-my-pull-request-53lh) (dev.to LearningPathX、マージコミットでだけ落ちるテストのローカル再現) ※2026-12-24に実際にfetch成功

**バージョン**: GitHub Actions（`pull_request` イベント）
**確信度**: 高（GitHub 公式 docs + 異なる著者の 2 記事）
**最終更新**: 2026-12-24

---

### 22. リリース・デプロイのジョブは `ubuntu-latest` ではなく `ubuntu-26.04` のように OS の版を指定し、使うツールは `setup-*` で入れる

`ubuntu-latest` は版の固定ではなく、GitHub が指し先を変えるラベルで、いまは Ubuntu 26.04 を指す。
切り替えは 1〜2 か月かけて段階的に進むため、その間は同じコミットを再実行しても別のイメージに当たりうる。
環境が変わると困るジョブは OS の版を指定し、Node.js などはイメージの既定に頼らず `setup-node` などで明示する。

**根拠**:
- runner-images の README では `ubuntu-latest` と `ubuntu-26.04` が同じイメージを指し、`-latest` の移行は 1〜2 か月かけて段階的に行うと説明されている。意図しない移行を避けるには OS の版を指定するよう案内している
- 24.04 から 26.04 で、イメージの既定は Node.js 22 → 24、npm 10 → 11、Python 3.12 → 3.14、Docker Client 28 → 29 に変わった（2026-12-26 時点の各イメージの一覧）。Mercurial・Pulumi・Miniconda・Julia・Fastlane・Lerna・Newman・Parcel は 26.04 の一覧に無い
- 記事は、切り替えの期間を 2026-10-19〜11-19 と紹介している。移行中に「再実行したら通った」のは、前のイメージに当たっただけの可能性がある。どのイメージで動いたかは、実行ログの "Set up job" で確かめる
- 版を指定しても中身は固定されない。イメージのソフトウェアは毎週更新される。GA のイメージは最大 2 世代までの提供なので、指定した版も定期的に上げる

**コード例**:
```yaml
jobs:
  # Good: 環境が変わると困るジョブは OS の版とツールの版を両方指定する
  release:
    runs-on: ubuntu-26.04
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: actions/setup-node@v7
        with: { node-version: '24' }
      - run: npm ci && npm run build

  # Good: 早めに気づきたいジョブは -latest のままにする（必須チェックにしない）
  canary:
    runs-on: ubuntu-latest
    continue-on-error: true
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: actions/setup-node@v7
        with: { node-version: '24' }
      - run: npm ci && npm test

  # Bad: -latest と、イメージに入っている Node.js の既定に頼る
  # （ラベルの移行で Node.js のメジャーバージョンが変わる）
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci && npm run build
```

**アンチパターン**:
- 差分が無いのに落ちたジョブを、再実行で通ったからと「不安定なテスト」として片付ける
- イメージに入っていた CLI を、インストールせずに使い続ける
- matrix の `[ubuntu-latest, windows-latest, macos-latest]` を、版を固定した構成だと考える

**出典引用**:
> "To avoid unwanted migration, users can specify a specific OS version in the yaml file"
> ([actions/runner-images README](https://github.com/actions/runner-images/blob/main/README.md), セクション "Latest Migration Process") ※2026-12-26に実際にfetch成功

> "It looks like a version pin. It is not one"
> ([GitHub Actions ubuntu-latest: What the Ubuntu 26 Migration Breaks](https://dev.to/parsajiravand/github-actions-ubuntu-latest-what-the-ubuntu-26-migration-breaks-lfl), 冒頭) ※2026-12-26に実際にfetch成功

**出典**:
- [actions/runner-images README](https://github.com/actions/runner-images/blob/main/README.md) (GitHub 公式、ラベルとイメージの対応・`-latest` の移行の進め方・サポート方針) ※2026-12-26に実際にfetch成功
- [Ubuntu 26.04](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2604-Readme.md) / [Ubuntu 24.04](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md) のイメージ一覧 (GitHub 公式、入っているツールと版の比較) ※2026-12-26に実際にfetch成功
- [GitHub Actions ubuntu-latest: What the Ubuntu 26 Migration Breaks](https://dev.to/parsajiravand/github-actions-ubuntu-latest-what-the-ubuntu-26-migration-breaks-lfl) (dev.to Parsa J、移行期間と、固定するジョブ・しないジョブの分け方) ※2026-12-26に実際にfetch成功

**バージョン**: GitHub ホストランナー（`ubuntu-latest` = Ubuntu 26.04、2026-12 時点）
**確信度**: 高
**最終更新**: 2026-12-26

---

### 23. `failure` の実行はログを読む前にジョブ数を確かめ、0 件ならコードの失敗として扱わない — フォーク PR の承認待ちは 30 日で `failure` になる

実行（run）の結果が `failure` でも、ジョブが 1 つも動いていないことがある。
フォークからの PR でメンテナーの承認を待つ実行は、30 日を過ぎると期限切れになり `failure` と記録される。ワークフローの構文エラーもジョブ 0 件の `failure` になる。
CI の失敗率を集計するときや、失敗の調査をエージェントに任せるときは、先にジョブ数で分ける。

**根拠**:
- GitHub 公式 docs: 承認待ちが 30 日を超えた実行は期限切れになり、失敗として記録される。期限切れであることは実行ページの注釈に出る
- 1 記事が 3 つの公開リポジトリで自分の `failure` 306 件を調べたところ、300 件はジョブが 0 件だった。`status=failure` の件数をそのまま失敗数とすると、大きく見誤る
- 同記事によると、`gh run view` の "This run likely failed because of a workflow file issue." は、ジョブが 0 件で `failure` なら出る推測の文で、原因を調べた結果ではない
- 作成から `failure` までの時間で見当を付けられる。すぐなら構文エラー、30 日なら承認の期限切れ、その間なら PR が先にマージ・クローズされていないかを見る（最後の動きは記事の観察で、公式の記載は見つかっていない）
- ジョブはあるのにステップが 0 件なら、ランナーが割り当てられていない可能性がある。ログは空だが、理由はチェックの注釈に残る。1 記事では、`macos-latest` のジョブが 15 分待って `cancelled` になる例が 2 日間で 36 回中 17 回あり、注釈には GitHub 側の容量不足と出ていた。PR の必須の検査を空きの少ない OS に頼らず、`main` への push や定期実行に分ける方法がある（その OS だけで壊れる変更は、マージ後に見つかる）

**コード例**:
```bash
# Good: ジョブ数を確かめてから調べ方を決める
REPO=owner/repo RUN_ID=123456789
if [ "$(gh api "repos/$REPO/actions/runs/$RUN_ID/jobs" --jq .total_count)" -eq 0 ]; then
  # 時間の差と、実行ページの注釈（期限切れ / Invalid workflow file）で切り分ける
  gh api "repos/$REPO/actions/runs/$RUN_ID" --jq '{created_at, updated_at, html_url}'
else
  gh run view "$RUN_ID" --repo "$REPO" --log-failed
fi

# Good: 一度も始まらなかったジョブは、ログではなく注釈を読む（ジョブの ID がチェックの ID を兼ねる）
gh api "repos/$REPO/actions/runs/$RUN_ID/jobs" --jq '.jobs[] | select(.steps | length == 0) | .id' |
  while read -r job; do gh api "repos/$REPO/check-runs/$job/annotations" --jq '.[].message'; done

# 期限切れになる前に、承認待ちの実行を一覧する
gh run list --repo "$REPO" --status action_required --limit 100

# Bad: failure の件数を、そのままテストやビルドの失敗数として数える
gh api "repos/$REPO/actions/runs?status=failure" --jq .total_count
```

**アンチパターン**:
- ジョブ 0 件の `failure` を見て、変更していないワークフローファイルを直そうとする
- 一覧から赤い × を消すために、中身を確認せずにフォーク PR の実行を承認する（承認は外部のコードを動かす前の確認。#6 も参照）

**出典引用**:
> "Workflow runs that have been awaiting approval for more than 30 days expire and are marked as failed."
> ([Approving workflow runs from forks](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks), 冒頭) ※2026-12-27に実際にfetch成功

> "ジョブが動いて失敗したのは、6件だけです。"
> ([GitHub Actionsの「failure」306件のうち、300件はジョブが0件だった。期限切れをAPIで見分ける](https://zenn.dev/nishi0001/articles/github-actions-failure-zero-jobs), セクション "306件のうち300件は、何も動いていなかった") ※2026-12-27に実際にfetch成功

**出典**:
- [Approving workflow runs from forks](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks) (GitHub 公式 docs、承認待ちの期限と注釈) ※2026-12-27に実際にfetch成功
- [GitHub Actionsの「failure」306件のうち、300件はジョブが0件だった。期限切れをAPIで見分ける](https://zenn.dev/nishi0001/articles/github-actions-failure-zero-jobs) (Zenn 西原一輝、件数の内訳・時間での見分け方・`gh` の推測文) ※2026-12-27に実際にfetch成功
- [Half my pull requests failed CI, and the logs were empty](https://dev.to/ahmed_manai/half-my-pull-requests-failed-ci-and-the-logs-were-empty-3o4p) (dev.to ahmed manai、ランナーが割り当てられなかったジョブの見分け方と macOS の検査の分離) ※2026-12-29に実際にfetch成功
  > "A job that never starts has no log, but it does have annotations, on its check run:" (セクション "The reason was in the annotations")

**バージョン**: GitHub Actions 全般
**確信度**: 高（30 日の期限切れは公式。時間での見分け方は 1 記事の観察）
**最終更新**: 2026-12-29

---

### 24. `workflow_dispatch` の boolean 入力は `inputs.*` で読み、`github.event.inputs.*` を `if:` にそのまま書かない

`github.event.inputs.*` の値はすべて文字列なので、チェックを外しても `'false'` という空でない文字列になり、`if:` では真と扱われる。本番デプロイや削除の確認用チェックボックスでは、外したつもりの処理が動く。
boolean の型が保たれる `inputs.*` を使う。既存の都合で文字列側を使うなら `== 'true'` と比較する。

**根拠**:
- 公式 docs は、`github.event.inputs` では全入力が文字列、`inputs` では boolean 入力が Boolean になると書いている（number などほかの型は `inputs` でも文字列）
- 条件式で偽になるのは `false`・`0`・`-0`・`""`・`''`・`null` だけで、ほかは真になる（公式 docs）。`'false'` は偽の一覧に入らない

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
    # Good: Boolean のまま評価される
    if: ${{ inputs.deploy }}
    # Good: 文字列側を使うなら明示的に比較する
    # if: ${{ github.event.inputs.deploy == 'true' }}
    # Bad: 'false' も空でない文字列なので常に実行される
    # if: ${{ github.event.inputs.deploy }}
    runs-on: ubuntu-26.04
    steps:
      - run: echo "deploy"
```

**確認方法**: 実際の処理をつなぐ前に、ログを出すだけのジョブで、チェックあり・なしの両方を実行する。

**出典引用**:
> "the workflow also receives the inputs in the github.event.inputs context, where all input values are strings."
> ([Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), セクション "on.workflow_dispatch.inputs") ※2026-12-28に実際にfetch成功

> "falsy values (false, 0, -0, "", '', null) are coerced to false and truthy (true and other non-falsy values) are coerced to true."
> ([Evaluate expressions in workflows and actions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions), セクション "Literals") ※2026-12-28に実際にfetch成功

**出典**:
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) (GitHub 公式 docs、`inputs` と `github.event.inputs` の型の違い) ※2026-12-28に実際にfetch成功
- [Evaluate expressions in workflows and actions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions) (GitHub 公式 docs、偽と扱われる値) ※2026-12-28に実際にfetch成功
- [GitHub Actionsでチェックを外したのに実行される？ boolean入力と文字列のfalse](https://qiita.com/DaisukeNishi/items/4cca32476e5d93b53e71) (Qiita DaisukeNishi、落とし穴の説明と直し方。実行しての検証はなし) ※2026-12-28に実際にfetch成功

**バージョン**: GitHub Actions 全般
**確信度**: 高
**最終更新**: 2026-12-28

---

### 25. 意図してスキップすることがあるジョブの後ろには、`if:` で `!cancelled()` と依存ジョブの結果を明示する — 既定のままだとデプロイまで黙ってスキップされる

`needs` のあるジョブに `if:` を書かないと `success()` が補われ、依存先が 1 つでもスキップされると後ろのジョブもスキップされる。テストを条件付きで飛ばすようにした日から、実行は成功のまま本番デプロイだけが止まる。
後ろのジョブには `!cancelled()` で始まる `if:` を書き、依存ジョブの結果を名前で確かめる。スキップを許すのは、自分で決めた理由のときだけにする。

**根拠**:
- 公式 docs: ジョブが失敗またはスキップされると、それを `needs` に持つジョブはすべてスキップされる。影響は、その地点から先の依存の連鎖全体に及ぶ
- 公式 docs: `if` に状態確認の関数が無ければ `success()` が自動で付く。`needs.test.result == 'skipped'` とだけ書いても `success()` が残るので、式の結果に関係なくスキップされる
- 1 記事の再現では、`test` を意図してスキップすると `if:` の無いデプロイは `skipped`、条件を明示したデプロイは `success` になり、実行全体はどちらも成功と表示された
- `always()` はキャンセルした実行でも動くのでデプロイには使わない。公式 docs も、成否にかかわらず動かしたいときは `!cancelled()` を勧めている
- デプロイ以外でも、「テスト済み」の印を残すジョブのように、成功を記録するだけのジョブで同じことが起きる

**コード例**:
```yaml
jobs:
  plan:
    runs-on: ubuntu-26.04
    outputs:
      run_tests: ${{ steps.p.outputs.run_tests }}
    steps:
      - id: p
        run: echo "run_tests=false" >> "$GITHUB_OUTPUT" # 例: PR で同じコードを検査済み
  test:
    needs: plan
    if: ${{ needs.plan.outputs.run_tests == 'true' }}
    runs-on: ubuntu-26.04
    steps:
      - run: echo "test"
  deploy:
    needs: [plan, test]
    # Good: 許すスキップを、plan が不要と決めた場合だけに絞る
    if: >-
      ${{ !cancelled()
          && needs.plan.result == 'success'
          && (needs.test.result == 'success'
              || (needs.test.result == 'skipped' && needs.plan.outputs.run_tests == 'false')) }}
    # Bad: if を書かない → test がスキップされると deploy もスキップされ、実行は成功と表示される
    runs-on: ubuntu-26.04
    steps:
      - run: echo "deploy"
```

**アンチパターン**:
- `if: ${{ !cancelled() }}` だけを書く（テストが失敗してもデプロイする）
- `needs.test.result != 'failure'` で済ませる（想定していない理由のスキップも通す）

必須チェックに指定するジョブでの `needs` とスキップの扱いは #10 を参照。

**出典引用**:
> "If a job fails or is skipped, all jobs that need it are skipped unless the jobs use a conditional expression that causes the job to continue."
> ([Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), セクション "jobs.<job_id>.needs") ※2026-12-29に実際にfetch成功

> "a skipped job doesn't count as successful."
> ([GitHub Actions: the day you skip a job on purpose, your deploy silently stops](https://dev.to/frugalci/github-actions-the-day-you-skip-a-job-on-purpose-your-deploy-silently-stops-3p0j), セクション "Why it happens") ※2026-12-29に実際にfetch成功

**出典**:
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) (GitHub 公式 docs、失敗・スキップが依存の連鎖に伝わる) ※2026-12-29に実際にfetch成功
- [Evaluate expressions in workflows and actions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions) (GitHub 公式 docs、`success()` の自動付与と `!cancelled()` の推奨) ※2026-12-29に実際にfetch成功
- [GitHub Actions: the day you skip a job on purpose, your deploy silently stops](https://dev.to/frugalci/github-actions-the-day-you-skip-a-job-on-purpose-your-deploy-silently-stops-3p0j) (dev.to Frugal CI、2 つの書き方を同じワークフローで比べた結果) ※2026-12-29に実際にfetch成功

**バージョン**: GitHub Actions 全般
**確信度**: 高（伝わり方と `success()` の自動付与は公式。実行結果は記事の再現）
**最終更新**: 2026-12-29

---
