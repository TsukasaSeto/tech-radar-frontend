# コードレビューのベストプラクティス

PR レビューはチームの最重要コミュニケーション。レビュアー / 著者の負担を最小化しつつ、品質を担保するルールを設計する。

## ルール

### 1. PR タイトルは Conventional Commits 形式、ラベルでカテゴリを示す

PR タイトルは `<type>(<scope>): <summary>` 形式（Conventional Commits）で統一する。
`feat` / `fix` / `chore` / `docs` / `refactor` / `test` / `perf` / `build` / `ci` / `style` のいずれか。

**根拠**:
- 一目で「機能追加 / バグ修正 / リファクタ」が分かる
- 自動 changelog 生成・semantic-release との統合が容易
- レビュー優先度の判断材料になる（`fix(security)` は最優先 等）
- GitHub の検索で `type:bug` のように絞り込める

**フォーマット**:
```
<type>(<scope>)?: <summary>

[optional body]

[optional footer]
```

| type | 用途 |
|---|---|
| `feat` | 新機能（ユーザー向け） |
| `fix` | バグ修正 |
| `chore` | ビルド・依存・運用変更 |
| `docs` | ドキュメント |
| `refactor` | リファクタリング（機能変更なし） |
| `test` | テスト追加・修正 |
| `perf` | パフォーマンス改善 |
| `build` | ビルドシステム変更 |
| `ci` | CI 設定変更 |
| `style` | フォーマッタ・lint（機能変更なし） |
| `revert` | 過去コミットの取り消し |

**例**:
```
feat(auth): add password reset flow
fix(checkout): prevent double submission on slow networks
chore(deps): bump react to 18.3.1
refactor(api): extract retry logic into shared hook
perf(images): switch to AVIF for hero images
```

**Breaking change の表示**:
```
feat(api)!: change response format for /users endpoint

BREAKING CHANGE: Response is now { data: User[], pagination } instead of User[].
Migration: replace `data.map(...)` with `data.data.map(...)`.
```

**GitHub Actions で強制**:
```yaml
# .github/workflows/lint-pr-title.yml
name: Lint PR Title
on:
  pull_request:
    types: [opened, edited, reopened, synchronize]

jobs:
  lint:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: read
    steps:
      # 実運用ではサードパーティ action を SHA でピン留めする（`practices/ci-cd/github-actions.md` #7）
      - uses: amannn/action-semantic-pull-request@v6
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          types: |
            feat
            fix
            chore
            docs
            refactor
            test
            perf
            build
            ci
            style
            revert
          scopes: |
            auth
            checkout
            api
            ui
            deps
            images
          requireScope: false
          # 上の例に合わせて、小文字始まり・末尾ピリオドなしを要求する
          subjectPattern: ^(?![A-Z]).+[^.]$
          subjectPatternError: |
            Subject must not start with an uppercase letter and must not end with a period.
```

**ラベル運用**:
```yaml
# .github/labeler.yml — pathベースで自動ラベリング
"area: auth":
  - changed-files:
      - any-glob-to-any-file: ['src/features/auth/**']

"area: ci":
  - changed-files:
      - any-glob-to-any-file: ['.github/workflows/**']

"dependencies":
  - changed-files:
      - any-glob-to-any-file: ['package.json', 'pnpm-lock.yaml']
```

```yaml
# .github/workflows/labeler.yml
name: PR Labeler
on:
  pull_request_target:
    types: [opened, synchronize]

jobs:
  label:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/labeler@v7
        with:
          repo-token: ${{ secrets.GITHUB_TOKEN }}
```

**判定軸**:
- PR タイトルが Conventional Commits ＝ release-notes 自動生成と直結
- ラベルは検索 / 優先度判定 / ラベルを条件にした独自の自動化で活用する。レビュアーの自動割り当て（CODEOWNERS）は変更ファイルのパスで決まり、ラベルは使われない
- scope は省略可だが、大規模リポジトリでは推奨

**出典**:
- [Conventional Commits](https://www.conventionalcommits.org/) (Conventional Commits)
- [amannn/action-semantic-pull-request](https://github.com/amannn/action-semantic-pull-request) (amannn、v6 の `permissions: pull-requests: read` と `subjectPattern` の例) ※2026-10-25 確認
- [actions/labeler](https://github.com/actions/labeler) (GitHub、`contents: read` / `pull-requests: write`) ※2026-10-25 確認
- [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) (GitHub Docs、コードオーナーは自分が所有するコードを変更する PR でレビューを依頼される) ※2026-10-25 確認

**バージョン**: パターン
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. レビュー観点を「正しさ・可読性・保守性・性能」の 4 軸で構造化する

PR レビューは思いつきで指摘せず、4 つの観点を順番にチェックする。
これにより重要な抜けを防ぎ、レビューの粒度が安定する。

**根拠**:
- レビューを「読み流して気付いた点を書く」だけだと観点が偏る
- 4 軸でチェックリスト化すれば、新メンバーのレビュー品質も均一化できる
- 「正しさ」が最優先、その後に他の軸を見ることで重要な指摘を見逃さない
- 1 PR で全観点を満たすのが理想だが、scope を限定するなら "正しさ + 可読性" だけでも OK

**4 軸チェックリスト**:

#### 1. 正しさ（Correctness）
- [ ] 仕様通りに動作するか（issue / spec と一致）
- [ ] エッジケース（null / undefined / empty / 大量データ）を考慮しているか
- [ ] エラーハンドリングが妥当か（throw / Result / silent fail の選択）
- [ ] 型が緩すぎないか（`any` / `as` の濫用）
- [ ] テストカバレッジが十分か（happy path + 主要なエラーパス）
- [ ] レース条件・無限ループ・メモリリークがないか

#### 2. 可読性（Readability）
- [ ] 命名が直感的か（`naming.md` ルール準拠）
- [ ] 関数 / コンポーネントの責任が単一か
- [ ] ネストが深すぎないか（3 階層を超えたら抽出を検討）
- [ ] 1 ファイル / 1 関数が大きすぎないか
- [ ] コメントは「なぜ」を説明しているか（「何を」はコードで自明にする）

#### 3. 保守性（Maintainability）
- [ ] 既存パターンと整合しているか（既存コードとの一貫性）
- [ ] 依存関係の方向が正しいか（layer 違反がないか）
- [ ] 暗黙的な前提（implicit knowledge）が文書化されているか
- [ ] 「次の人が変更しやすい」構造か
- [ ] 不要な抽象化がないか（YAGNI 違反）

#### 4. 性能（Performance）
- [ ] N+1 クエリ / ウォーターフォール fetch がないか
- [ ] 不要な re-render（`useMemo` / `useCallback` の使い所）がないか
- [ ] バンドルサイズへの影響（大きなライブラリの追加）
- [ ] Core Web Vitals への影響（LCP 画像・INP の重い処理）

**運用ルール**:
```markdown
## PR レビューフロー

1. **PR 著者**: PR 説明欄に "Self-review" 項目を入れて自己チェック
2. **レビュアー**: 4 軸の順番でチェック
   - 「正しさ」で blocker があれば、他の軸は見ずに即座に指摘
   - 「可読性」「保守性」「性能」は nit / suggestion / blocker のいずれかで marking
3. **PR 著者**: 全 blocker を解消 → re-request review
4. **レビュアー**: blocker 解消を確認 → approve
```

**指摘の粒度**（後述 Rule 3）と組み合わせて運用。

**1 PR あたりの目安サイズ**:
- < 200 行: 高速レビュー、blocker なしで approve しやすい
- 200-500 行: 通常のレビュー
- 500-1000 行: レビュー疲れが出る、分割を推奨
- > 1000 行: 分割必須（テスト・スタイル変更を別 PR に）

**著者のセルフレビュー（PR 作成前）**:
```markdown
## Self-review checklist (in PR description)
- [ ] テストが追加 / 更新されている
- [ ] 型エラーが解消している
- [ ] CI が green
- [ ] 関連ドキュメント（CLAUDE.md / README）を更新した
- [ ] スクリーンショット / 動画を添付した（UI 変更時）
- [ ] レビュアーがチェックすべき箇所をコメントで明示した
```

**出典**:
- [Google: Engineering Practices - Code Review](https://google.github.io/eng-practices/review/) (Google)
- [Conventional Comments](https://conventionalcomments.org/) (Conventional Comments)

**バージョン**: パターン
**確信度**: 高
**最終更新**: 2026-05-16

---

### 3. コメントは `nit:` / `suggestion:` / `blocker:` で重要度を明示する

レビューコメントの先頭にラベル（`nit:` / `suggestion:` / `blocker:`）を付け、対応の緊急度を伝える。
すべての指摘を merge 阻害要因と扱うとレビュースピードが落ちる。

**根拠**:
- 「`button` のクラス名を変えてほしい」と「`unauthorized access` が通る」は緊急度がまったく違う
- ラベルなしだと著者は全コメントを blocker と解釈しがち
- Conventional Comments という業界スタンダードがあり、いくつかのチームで実証済み
- 過剰な fix 要求はレビュー疲れを招き、本質的な指摘の質を下げる

**ラベル一覧**:

| ラベル | 意味 | 対応 |
|---|---|---|
| `blocker:` | merge 前に必須対応 | 修正 or 議論 |
| `issue:` | 重要だが議論余地あり | 議論 → 修正 or 棚上げ |
| `suggestion:` | こうしたほうが良い | 検討して採否 |
| `nit:` | 些細な改善（ピックアップ） | 著者の判断で対応 |
| `question:` | 確認 / 理解のため | 回答必須、コード変更は任意 |
| `praise:` | 良い実装への賞賛 | 対応不要、士気向上 |
| `thought:` | レビュアーの思考共有 | 対応不要 |

**コメント例**:
```markdown
blocker: ここで `await` が抜けています。Promise が return されないため
exception がレース条件で消えます。

suggestion: この関数は 50 行を超えていて 3 つの責任を担っています。
`validateInput` / `transformData` / `savePost` に分割すると test が書きやすくなりそうです。

nit: `userdata` のスペースを `userData` にしませんか？このファイル
内では camelCase で揃っているようです。

question: この feature flag のロールアウト計画はありますか？
PR 説明には書いてなかったので確認です。

praise: この `useCallback` の依存配列、めちゃくちゃ整理されていて
読みやすいです。

thought: 似たような pagination logic を `<UserList>` でも書いていた
気がします。共通化は次の PR で検討しても良さそう（今 PR ではスキップ OK）。
```

**「決定」の明示**（議論が紛糾した時の収束）:
```markdown
decision: Tech Lead として、ここは `Result<T, E>` パターンで統一する
方針にします（[architecture/error-handling.md](.../error-handling.md) 参照）。
今 PR ではこの 1 箇所だけ修正、残りは別 PR で。
```

**過剰なレビュー疲れを防ぐルール**:
- 1 PR で `blocker:` が 5 個以上 → PR 分割の合図
- `nit:` だらけのレビュー → ESLint / Prettier で自動化
- 同じ指摘が複数の PR で繰り返される → ドキュメント化 / 自動化を検討

**著者の対応**:
```markdown
> blocker: ここで `await` が抜けています...

ご指摘ありがとうございます。修正しました（commit abc1234）。

> suggestion: この関数は 50 行を超えていて...

✓ 分割しました（commit def5678）。

> nit: `userdata` のスペースを `userData` に...

✓ 直しました。

> question: feature flag のロールアウト計画は...

✓ 1% → 10% → 50% → 100% の段階展開を予定しています。詳細は
[#1234](https://...) を参照。今 PR では flag を `default: off` で
merge し、来週ロールアウトを開始します。
```

**自動チェックを優先する**:
- スペース / インデント / セミコロン → Prettier
- import 順序 / 未使用変数 → ESLint
- 型エラー → TypeScript
- 命名規約 → ESLint plugin

これらが自動化されていればレビュアーが指摘する手間が減り、人間は本質的な判断に集中できる。

**出典**:
- [Conventional Comments](https://conventionalcomments.org/) (Conventional Comments)
- [Google: Code Review Comments](https://google.github.io/eng-practices/review/reviewer/comments.html) (Google)

**バージョン**: パターン
**確信度**: 高
**最終更新**: 2026-05-16

---

### 4. レビュー自動化（reviewdog / danger）で ルーチン指摘を機械化する

「lint 失敗」「テスト不足」「PR description 未記入」のような機械的に判定できる指摘は自動化する。
人間のレビュアーは「判断が必要な部分」だけに集中させる。

**根拠**:
- 同じ指摘を毎 PR で書くのはレビュアー疲れと著者ストレスを両方招く
- 自動化できる指摘を機械的にコメントすれば、人間レビュアーの認知負荷が下がる
- `reviewdog` / `danger` は GitHub PR コメントとして lint 結果を投稿できる
- ルールが明文化される（pre-commit hook より「PR で見える」のが大事）

**reviewdog の設定**:
```yaml
# .github/workflows/reviewdog.yml
name: reviewdog
on: [pull_request]

# 実運用ではサードパーティ action を SHA でピン留めする（`practices/ci-cd/github-actions.md` #7）
jobs:
  eslint:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write  # github-pr-review のインラインコメントに必要
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      - uses: pnpm/setup@v3  # pnpm v11+ を package.json の packageManager のバージョンで導入
        with: { node-version-file: false, cache: true, install: false }  # Node は setup-node に任せ、install は次のステップで明示する
      - run: pnpm install --frozen-lockfile

      - uses: reviewdog/action-eslint@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          reporter: github-pr-review  # PR にインラインコメント
          eslint_flags: 'src/**/*.{ts,tsx}'
          fail_level: error

  textlint:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v7
      - uses: tsuyoshicho/action-textlint@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          reporter: github-pr-review
          filter_mode: added  # 新規追加行のみ
          textlint_flags: 'docs/**/*.md'
```

**Danger.js の設定**（より柔軟な PR チェック）:
```ts
// dangerfile.ts
import { danger, warn, fail, message, schedule } from 'danger';

// 新規作成されたファイル（テストや changeset は通常こちら）も含めて判定する
const changedFiles = [...danger.git.created_files, ...danger.git.modified_files];

// PR description が空ならエラー
if (!danger.github.pr.body || danger.github.pr.body.length < 30) {
  fail('PR description が短すぎます。何を / なぜ / どのようにテストしたかを書いてください。');
}

// 大きすぎる PR は warn
const totalChanges = danger.github.pr.additions + danger.github.pr.deletions;
if (totalChanges > 600) {
  warn(`この PR は ${totalChanges} 行の変更を含んでいます。分割を検討してください。`);
}

// テストが追加されていない feature PR は warn
const hasSourceChanges = changedFiles.some((f) => f.startsWith('src/') && !f.includes('.test.'));
const hasTestChanges = changedFiles.some((f) => f.includes('.test.'));
if (hasSourceChanges && !hasTestChanges) {
  warn('ソースファイルが変更されていますがテストが更新されていません。');
}

// 依存定義が変わったのに lockfile が更新されていなければ止める（scripts だけの変更は対象外）
schedule(async () => {
  if (!changedFiles.includes('package.json')) return;
  const pkgDiff = await danger.git.JSONDiffForFile('package.json');
  const depKeys = ['dependencies', 'devDependencies', 'peerDependencies', 'optionalDependencies'];
  if (depKeys.some((key) => key in pkgDiff) && !changedFiles.includes('pnpm-lock.yaml')) {
    fail('package.json の依存定義が変更されていますが pnpm-lock.yaml が更新されていません。`pnpm install` を実行してください。');
  }
});

// .env.example の変更時はリリースノートに記載が必要
if (changedFiles.includes('.env.example')) {
  message('🔔 環境変数が変更されました。リリースノートとデプロイ手順を確認してください。');
}

// CHANGELOG / RELEASE NOTES が更新されているか
if (hasSourceChanges && !changedFiles.some((f) => f.startsWith('.changeset/'))) {
  warn('機能変更には changeset の追加が必要です。`pnpm changeset` を実行してください。');
}
```

```yaml
# .github/workflows/danger.yml（danger を devDependencies に入れて実行する）
name: Danger
on: pull_request

jobs:
  danger:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write  # PR へのコメント
      statuses: write       # コミットステータスの更新
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      # 実運用ではサードパーティ action を SHA でピン留めする（`practices/ci-cd/github-actions.md` #7）
      - uses: pnpm/setup@v3  # pnpm v11+ を package.json の packageManager のバージョンで導入
        with: { node-version-file: false, cache: true, install: false }  # Node は setup-node に任せ、install は次のステップで明示する
      - run: pnpm install --frozen-lockfile
      - run: pnpm danger ci
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

fork からの PR では `GITHUB_TOKEN` が読み取り専用になり、コメントを投稿できない。投稿が要るなら、権限のあるワークフローを分ける（[`ci-cd/github-actions.md`](../ci-cd/github-actions.md) #4）。

バンドルサイズやカバレッジを投稿するときは、実際に測った値と、base との差だけを載せる。同じコメントを更新し、push のたびに増やさない。上限の検査は、コメントではなくジョブの失敗で行う（[`performance/bundle-size.md`](../performance/bundle-size.md) #3）。

**よく自動化される指摘**:

| 指摘 | 自動化手段 |
|---|---|
| ESLint / Prettier 違反 | reviewdog + ESLint |
| TypeScript エラー | reviewdog + tsc |
| 大きすぎる PR | Danger.js |
| テスト未追加 | Danger.js |
| Conventional Commits 違反 | action-semantic-pull-request |
| TODO コメント残し | Danger.js（regex） |
| `console.log` 残し | ESLint (`no-console`) |
| 翻訳キーの typo | textlint + custom rule |
| package.json + lockfile 不整合 | Danger.js |
| 機微情報の commit | gitleaks + reviewdog |
| 視覚的差分 | Chromatic / Percy（PR コメントに自動投稿） |

**指針**:
- 同じ指摘を 3 回以上したら自動化を検討する
- 機械的に検出できる指摘は人間が書かない（時間の無駄）
- ただし「自動化のためのスクリプトメンテナンス」が割に合うか定期的に評価
- 3ヶ月分・200件のレビュー指摘を分類した実測では、format 31% / lint 24% / naming 15% がツールで消せる領域で、合計約68%が自動修正の対象になった。`nit` コメントを書き続けると人間のレビュー観点が「粗探し」モードに固定されやすいため、機械的指摘をコメントで残さず自動修正コミットに置き換える設計が有効

**自動修正を PR コメントで終わらせず、コミットまで自動化する**（Biome の例）:
```yaml
# .github/workflows/auto-fix.yml
name: Auto Fix
on: pull_request

jobs:
  autofix:
    # fork からの PR には GITHUB_TOKEN で push できないので、同じリポジトリの PR に限る
    if: github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-latest
    permissions:
      contents: write  # PR ブランチへの push に必要
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.head_ref }}  # 既定の merge commit（detached HEAD）ではなく PR ブランチを checkout する

      - name: Biome check with safe fixes
        run: npx @biomejs/biome check --write .

      - name: Commit if changed
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git diff --quiet || (
            git add -A &&
            git commit -m "chore: auto-fix format and lint" &&
            git push
          )
```
`GITHUB_TOKEN` で push した commit では、`pull_request`（synchronize）の run が承認待ちで作られ、書き込み権限を持つユーザーが承認するまで CI が走らない。自動修正の commit でも CI を自動で走らせたい場合は、GitHub App のインストールトークンで push する。
AI 支援ツール（CodeRabbit 等）による修正は完全自動適用にせず、手動承認チェックボックスを挟むと安全。

> "指摘を書くのをやめて、直すのを機械にやらせる。"
> ([レビュー指摘を200件分類したら、7割は自動修正で消えるものだった](https://zenn.dev/kenimo49/articles/code-review-200-fixes-autofix-8-in-10), セクション "はじめに") ※2026-08-15に実際にfetch成功

**AI agent が作成した PR にも同じ自動ゲートを適用する**:
AI agent が生成した PR だからといって人間の PR よりレビューを簡略化しない。
むしろ「PR 前（ローカルでの diff サイズ確認）→ PR 中（lint/typecheck/test の必須化）→
公開前（critical path の手動確認）」の 3 段階ゲートを明示し、reviewdog / danger の
対象に AI agent 発の PR も含める。

> "人間が review できる差分に切れるかどうかでかなり決まります"
> ([AI agent が作ったコードを公開する前に、PR 経路へ security gate を差し込む](https://qiita.com/heftykoo/items/2ad35a96389a8d9897a4), セクション "PR中 gate") ※2026-06-30に実際にfetch成功

**出典**:
- [reviewdog](https://github.com/reviewdog/reviewdog) (reviewdog)
- [reviewdog/action-eslint](https://github.com/reviewdog/action-eslint) (reviewdog、`fail_on_error` は非推奨で `fail_level` を使う) ※2026-10-25 確認
- [Danger.js](https://danger.systems/js/) (Danger)
- [Danger.js: Dependencies](https://danger.systems/js/tutorials/dependencies.html) (Danger、`schedule` + `danger.git.JSONDiffForFile('package.json')` で依存定義の差分を見る) ※2026-10-25 確認
- [GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token) (GitHub Docs、「events triggered by the `GITHUB_TOKEN` will not create a new workflow run」と、`pull_request` の opened / synchronize / reopened は承認待ちの run になる例外) ※2026-10-25 確認
- [pnpm/setup](https://github.com/pnpm/setup) (pnpm、pnpm v11+ 向けのセットアップ action) ※2026-10-25 確認
- [AI agent が作ったコードを公開する前に、PR 経路へ security gate を差し込む](https://qiita.com/heftykoo/items/2ad35a96389a8d9897a4) (Qiita heftykoo、AI agent PR 向け3段階ゲート) ※2026-06-30に実際にfetch成功
- [レビュー指摘を200件分類したら、7割は自動修正で消えるものだった](https://zenn.dev/kenimo49/articles/code-review-200-fixes-autofix-8-in-10) (Zenn、200件分類の実測データと Biome 自動修正コミット化パターン) ※2026-08-15に実際にfetch成功

**バージョン**: reviewdog v0.20+, Danger.js v12+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 5. TypeScript/ESLint が拾えない構造的規約は `konsistent` で静的に強制する

「このパターンに一致するファイルは関数 X と Y を export する」のような、コード生成AIエージェントと人間の両方が守るべき構造的規約は、型システムや ESLint だけでは検出できない。プロジェクトルートの設定ファイルで規約を宣言し、CLI リンタで全ファイルを機械的にチェックすることで、AIエージェントが生成したコードも人間が書いたコードも同じ構造的一貫性を保てるようにする。

**根拠**:
- 型やESLintルールでは表現しづらい「ファイルパターンごとの必須export」のような規約を、プロジェクト固有ルールとして宣言的に定義できる
- エージェント生成コードのレビューで毎回同じ構造的指摘をする手間を機械化できる（Rule #4 の「同じ指摘を3回以上したら自動化」の一種）
- Vercel 自身の AI SDK / Chat SDK プロジェクトで実運用されている

**コード例**:
```json
{
  "version": "v1",
  "conventions": [
    {
      "name": "tools",
      "paths": "src/tools/*.ts",
      "must": {
        "exportValues": ["execute", "inputSchema"]
      }
    }
  ]
}
```

プロジェクトルートの `konsistent.json` に置き、`pnpm konsistent`（`konsistent check`）で検査する。型の export は `must.exportTypes`、パスの一部を `{name}` で受けて `${name}` で参照する書き方もある。設定ファイル自体の妥当性は `konsistent validate` で確かめる。

**出典引用**:
> "`konsistent` is a CLI linter for TypeScript codebases that enforces structural conventions, giving agents and humans the consistent context they need to implement features correctly."
> ([Enforce consistent code for agents and humans with konsistent](https://vercel.com/changelog/enforce-consistent-code-for-agents-and-humans-with-konsistent), セクション "Announcement") ※2026-07-01に実際にfetch成功

**出典**:
- [Enforce consistent code for agents and humans with konsistent](https://vercel.com/changelog/enforce-consistent-code-for-agents-and-humans-with-konsistent) (Vercel Changelog) ※2026-07-01に実際にfetch成功
- [vercel-labs/konsistent](https://github.com/vercel-labs/konsistent) (Vercel Labs、`konsistent.json` の `version` / `conventions[].paths` / `must.exportValues` / `must.exportTypes`) ※2026-10-25 確認
- [konsistent: Path patterns](https://github.com/vercel-labs/konsistent/blob/main/docs/reference/path-patterns.md) (Vercel Labs、glob とプレースホルダ) ※2026-10-25 確認

**バージョン**: konsistent 1.0.0-beta（Vercel Labs の実験的プロジェクト、2026-07-01 公開）
**確信度**: 高
**最終更新**: 2026-10-25
