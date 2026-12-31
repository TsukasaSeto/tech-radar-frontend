# Claude Code 活用のベストプラクティス

Claude Code をチームの開発で使うときの、指示の書き方、権限と隔離、無人での実行、hook と Skill を扱う。設定例の JSON は、そのまま貼れるようにコメントを入れていない。

- #1〜#10: 指示と進め方
- #11〜#22: 権限と隔離
- #23〜#26: 無人での実行
- #27〜#32: hook と Skill

## ルール

### 1. CLAUDE.md には、リポジトリを読んでも分からないことだけを書く

チームで共有する指示は、リポジトリの `CLAUDE.md` か `AGENTS.md` に書く。書くのは、コードから読み取れない決まり、実行するコマンド、触ってはいけない場所。構成の説明や一般論は書かない。

**根拠**:
- 指示は毎回の会話に入る。長いほど費用がかかり、守られにくくなる。公式の目安は 1 ファイル 200 行未満。`@` で別ファイルを取り込んでも、量は減らない
- 指示はシステムプロンプトの後ろに文章として渡される。強制ではない。破られて困ることは、権限の設定か hook で止める（#11、#27）
- 複数の階層の指示は、上書きされずにつながる。矛盾があると、どちらに従うかは決まらない
- 既定では、作業フォルダかその上に `CLAUDE.md` か `CLAUDE.local.md` があると、`AGENTS.md` は読まれない。ほかのツールと共有するなら、`CLAUDE.md` から `@AGENTS.md` で取り込む
- 自動メモリは個人のパソコンに残り、チームには共有されない。起動時に読まれるのは、`MEMORY.md` の先頭 200 行か 25 KB まで。チームで必要な内容は、レビューを通して共有の指示に移す
- 同じ失敗が 2 回起きたら、まずテスト・lint・hook で防げないかを考える。機械で防げないものだけ、指示に足す
- `next dev` は、`AGENTS.md` の中の自動管理の部分を起動のたびに更新する。自分たちの指示は、その目印の外に書く
- `--add-dir` で足したフォルダの `CLAUDE.md` と rules は、既定では読まれない。Skill・コマンド・サブエージェントは読まれる。指示も使うなら、`CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` を付ける

**コード例**:
```markdown
<!-- Good: CLAUDE.md -->
@AGENTS.md

## コマンド

- 型検査: `pnpm typecheck`
- 1 ファイルのテスト: `pnpm vitest run <path>`

## 決まり

- `src/generated/` は編集しない。API の型は `pnpm codegen` で作り直す
- 金額は、税込みの整数（円）で持つ。小数にしない
```

```markdown
<!-- Bad: 見れば分かる構成の説明と、確かめようのない一般論 -->
src/ にはソースコードがあり、components/ にはコンポーネントがあります。
きれいで保守しやすいコードを書いてください。
```

**アンチパターン**:
- `CLAUDE.local.md` に秘密の値を書く。Git には入らなくても、内容はモデルに送られる
- 古くなった指示を残す。`/doctor prompt-audit` で、存在しないファイルや矛盾する指示を探せる

**出典**:
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) (Claude Code 公式、読み込みの順序、`AGENTS.md`、自動メモリの上限) ※2026-12-31 確認
- [Best practices](https://code.claude.com/docs/en/best-practices) (Claude Code 公式、書くことと書かないこと) ※2026-12-31 確認
- [agentRules](https://nextjs.org/docs/app/api-reference/config/next-config-js/agentRules) (Next.js 公式、自動管理の部分) ※2026-12-31 確認
- [Configure permissions](https://code.claude.com/docs/en/permissions#additional-directories-grant-file-access-not-configuration) (Claude Code 公式、`--add-dir` で読み込まれるもの) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.277+（`AGENTS.md` を直接読む機能）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. 一部のファイルだけに関わる決まりは `paths` 付きの rules に、作業の手順は Skill に置く

特定のファイルを触るときだけ必要な決まりは、`.claude/rules/` に置いて `paths` を付ける。手順は、頼んだときだけ読まれる Skill に置く（#31）。

**根拠**:
- `paths` のない rules は、起動時にすべて読まれる。`CLAUDE.md` から移しただけでは、量は減らない
- `paths` 付きの rules は、一致するファイルを Claude が読むか編集したときに読まれる。`sed -i` のようなコマンドで変更したときは読まれない
- rules で使える項目は `paths` だけ。ほかの項目は無視される。YAML の書き方を間違えると、`paths` がないものとして毎回読まれる
- 必ず守らせたい条件は、rules ではなく lint や CI で検査する

**コード例**:
```markdown
---
paths:
  - "src/app/api/**/*.ts"
---

- 入力は Zod で検証してから使う
- 認可は、データアクセス層の関数に任せる。Route Handler には書かない
```

上は `.claude/rules/api.md` の例。

```markdown
---
description: API を書くときのルール
---

- 入力は Zod で検証してから使う
```

下は Bad の例。`description` は無視され、すべての会話で読まれる。

**出典**:
- [Path-specific rules](https://code.claude.com/docs/en/memory#path-specific-rules) (Claude Code 公式、読み込まれる条件) ※2026-12-31 確認
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) (Claude Code 公式、Skill との使い分け) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. AI に任せる前に、変える範囲・完了の条件・止まる条件を決める

依頼には、目的、変えてよい範囲、完了を確かめるコマンド、止まって相談する条件を書く。完了の条件が書けないなら、まだ任せられる大きさになっていない。先に調査だけを頼む。

**根拠**:
- 完了の条件がないと、見た目が整った時点で終わる。実行して確かめられる条件にする
- 計画を承認しても、実装が正しいことにはならない。終わった後に、同じ条件で確かめる
- `/goal <条件>` は、条件を満たすまで作業を続けさせる。ただし、満たしたかどうかは別のモデルが会話を読んで判断し、コマンドは実行しない。条件には「テストを実行し、結果を示す」まで書く
- 直らないときに続けさせない。「同じ失敗が 3 回続いたら止まり、分かったことを書く」のように上限を決める
- テストを変えて通すことを防ぐなら、テストを変えてよいかも書く（[`test-strategy.md`](../testing/test-strategy.md) #5）

**コード例**:
```markdown
<!-- Good -->
目的: 注文一覧の並び替えを、URL の `sort` に保存する。

変えてよい範囲: `src/features/orders/` のみ。API と既存のテストは変えない。

完了の条件:
- 再読み込みしても並び順が残ることを、テストで確かめる
- `pnpm typecheck` と `pnpm vitest run src/features/orders` が成功する

止まる条件: API の変更が必要だと分かったら、実装せずに理由を報告する。
```

```markdown
<!-- Bad: 範囲も、終わりも決まっていない -->
注文一覧をいい感じに改善して。テストも直しておいて。
```

**出典**:
- [Best practices](https://code.claude.com/docs/en/best-practices) (Claude Code 公式、検証方法を渡すこと) ※2026-12-31 確認
- [Keep Claude working toward a goal](https://code.claude.com/docs/en/goal) (Claude Code 公式、判定の仕組み) ※2026-12-31 確認

**バージョン**: ツールに依存しない（`/goal` は Claude Code）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. サブエージェントには独立した作業だけを任せ、前提・権限・返す内容を書く

サブエージェントは、調査やレビューのように、結果だけを受け取れば済む作業に使う。互いの途中経過が必要な作業は、分けずに 1 つの会話で進める。

**根拠**:
- 通常のサブエージェントには、これまでの会話が渡らない。決まったこと、使う用語、対象のファイル、返す形式を依頼に書く。会話を引き継ぐのは fork だけ
- `tools` で、使えるツールを必要なものだけにする。省略すると、親のツールを引き継ぐ
- `disallowedTools` に `Bash(git push *)` と書くと、Bash 全体が使えなくなる。特定のコマンドだけを止めるには、`permissions.deny` を使う
- `memory` を付けると、Read・Write・Edit が使えるようになる。読み取り専用にしたいなら付けない
- 親が `bypassPermissions`・`acceptEdits`・`auto` なら、子の `permissionMode` より親が優先される。プラグインに入れた定義では、`permissionMode` と `hooks` は無視される
- 同じファイルを複数のエージェントに編集させない。編集させるなら worktree を分ける（#5）
- 数を増やすほど費用がかかり、結果をまとめる手間も増える。Agent Teams は 3〜5 人から始める
- `CLAUDE_CODE_SUBAGENT_MODEL` だけでは、組み込みの Explore と Plan のモデルは変わらない

**コード例**:
```markdown
---
name: a11y-reviewer
description: 画面の差分を、アクセシビリティの観点で確認する。UI を変更した後に使う
tools: Read, Grep, Glob
---

渡された差分と、その呼び出し元だけを読む。

指摘ごとに、次を返す。問題がなければ「指摘なし」とだけ返す。

- ファイルと行
- 困る利用者と、起きること
- 直し方
```

上は `.claude/agents/a11y-reviewer.md` の例。

```markdown
---
name: helper
description: 何でも手伝う
---

さっき決めた方針で、よろしく。
```

下は Bad の例。いつ使うのか分からず、「さっき決めた方針」は子に伝わらない。

**出典**:
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents) (Claude Code 公式、引き継がれるもの、項目の一覧、モデルの決まり方) ※2026-12-31 確認
- [Orchestrate teams](https://code.claude.com/docs/en/agent-teams) (Claude Code 公式、人数の目安) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 5. 並列で編集するときは worktree を分け、マージの前に組み合わせて検証する

セッションごとに worktree を作り、変えてよい範囲も分ける。worktree が防ぐのは、同じファイルの取り合いだけ。変更の意味の食い違いは、合わせてから確かめる。

**根拠**:
- 片方が関数の引数を変え、もう片方が古い呼び出しを足すと、Git では衝突しない。最新の main に合わせた状態で、型検査とテストを通す。GitHub なら merge queue が使える
- `claude --worktree` や `isolation: worktree` では、元の作業フォルダへの編集が拒否される。ただし、`cp` やスクリプトを通した書き込みは防げない。完全な隔離ではない
- 新しい worktree は、既定ではリポジトリの既定ブランチから、`.claude/worktrees/` の下に作られる。このフォルダは `.gitignore` に入れる。いまの `HEAD` から作るなら、`worktree.baseRef` を `"head"` にする
- `.env` などは入らない。必要なものだけを `.worktreeinclude` に書く。写しなので、元を変えても更新されない
- `-p` で作った worktree は自動で片付かない。`git worktree remove` で消す。フォルダを `mv` で動かした場合は、`git worktree repair` で直す
- hook で作業場所を判定するときは、入力の `cwd` を使う。`CLAUDE_PROJECT_DIR` はセッションを始めたフォルダを指す

**コード例**:
```bash
# Good: 作業ごとに worktree を分ける
claude --worktree orders-sort
claude --worktree profile-form

# 統合する前に、その worktree で最新の main と合わせて確かめる
cd .claude/worktrees/orders-sort
git fetch origin
git merge origin/main
pnpm typecheck && pnpm test
```

```bash
# Bad: 同じフォルダで 2 つのセッションが編集する
claude "注文一覧に並び替えを足して" &
claude "注文一覧の絞り込みを直して" &
```

**出典**:
- [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees) (Claude Code 公式、隔離の範囲、起点のブランチ、片付け) ※2026-12-31 確認
- [git-worktree](https://git-scm.com/docs/git-worktree) (Git 公式、`remove` と `repair`) ※2026-12-31 確認
- [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) (GitHub 公式) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 6. 長い作業では、決めたことと進み具合をファイルに残す

会話は、一定の長さになると自動で要約される。失うと困ること（決定と理由、終わったこと、次にすること）は、途中でファイルに書き出す。再開したら、そのファイルを信じる前に、Git の状態やテストの結果と照らし合わせる。

**根拠**:
- 要約では、細かい指示や理由が抜けることがある。`/compact` には、残してほしい内容を指示できる
- 1M トークンのモデルでも、既定では約 367K トークンで要約される。「使用率が 70% になったら保存する」のような決め方では間に合わない
- 何が場所を取っているかは `/context` で見る。関係のない次の作業に移るときは、`/clear` で始める
- 圧縮のタイミングを変えるなら `/autocompact 200k` か、設定の `autoCompactWindow` を使う。`CLAUDE_CODE_AUTO_COMPACT_WINDOW` があると、設定より優先される
- 再開しても、`--tools`・`--allowedTools`・`--disallowedTools`・`--mcp-config`・`--add-dir`・`--settings` は戻らない。読み取りだけに絞った自動実行は、再開するコマンドにも同じ指定を書く

**コード例**:
```markdown
<!-- Good: docs/plans/orders-sort.md。区切りごとに更新する -->
## 決めたこと

- 並び順は URL に置く。理由: 共有した URL で同じ表示にするため

## 終わったこと

- `parseSort()` とテスト（コミット 3f2a1c9）

## 次にすること

- 一覧の見出しを `Link` にする
- 未確認: キーボードだけでの操作
```

```json
{
  "autoCompactWindow": 200000
}
```

上は、早めに圧縮したい場合の `~/.claude/settings.json` の例。

```markdown
<!-- Bad: 再開した人もエージェントも、何が終わったのか分からない -->
だいたい終わった。続きをやる。
```

**出典**:
- [Model configuration](https://code.claude.com/docs/en/model-config#set-the-auto-compact-window) (Claude Code 公式、圧縮の既定値と、設定の優先順位) ※2026-12-31 確認
- [Explore the context window](https://code.claude.com/docs/en/context-window) (Claude Code 公式、圧縮の後に残るもの) ※2026-12-31 確認
- [Manage sessions](https://code.claude.com/docs/en/sessions#flags-to-pass-again-when-you-resume) (Claude Code 公式、再開のときに付け直すオプション) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.334+（約 367K の既定値）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 7. モデルの版が変わったら effort と圧縮幅を確かめ、CI ではモデルと effort を明示する

`/effort` や `/autocompact` で保存した値は、モデルの版ごとに残る。版が変わると引き継がれない。CI や定期実行では、個人の保存値に頼らず、起動時に指定する。

**根拠**:
- `opus` や `sonnet` のような短い名前は、更新で別の版を指すようになる。結果を比べる処理では、版まで書いた ID を使う
- Opus 5.6 と Sonnet 5.6 の effort の既定は `medium`。5.5 用に保存した値は使われない
- チームでそろえるなら、プロジェクトの設定に `effortLevel` を書く。ユーザー設定の最上位に書いたものは、5.5 世代以降のモデルでは無視される
- 優先順位は、環境変数 `CLAUDE_CODE_EFFORT_LEVEL`、会話の中での指定、`--effort`、設定ファイルの順
- 途中でモデルを変えると、プロンプトキャッシュは作り直しになる。effort の変更は、新しいモデルでは既定でキャッシュが残るが、古いモデルや一部の構成では作り直しになる。作業の初めに決める
- 新しいモデルの ID には、対応する Claude Code の版が必要。`claude-sonnet-5-6` は v2.1.354 以降

**コード例**:
```bash
# Good: モデルの版と effort を固定する
claude -p "lint の警告を直して" --model claude-opus-5-6 --effort high
```

```json
{
  "effortLevel": "high"
}
```

上は、チームでそろえる場合の `.claude/settings.json` の例。

```bash
# Bad: 更新で別のモデルに変わり、effort も個人の設定しだいになる
claude -p "lint の警告を直して" --model opus
```

**出典**:
- [Model configuration](https://code.claude.com/docs/en/model-config#adjust-effort-level) (Claude Code 公式、effort の優先順位) ※2026-12-31 確認
- [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) (Claude Code 公式、キャッシュが作り直される操作) ※2026-12-31 確認
- [Changelog](https://code.claude.com/docs/en/changelog) (Claude Code 公式、v2.1.354 の変更) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.354+（5.6 のモデル）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 8. 「完了しました」という報告は、実行の記録と外部の状態で確かめる

コミットした、プッシュした、テストが通った、という報告は、そのまま信じない。Git や CI に直接問い合わせて確かめる。

**根拠**:
- 回答に貼られた「コマンドの出力」も、モデルが書いた文章。実際の出力は、ツールの実行記録か、自分で実行した結果にしかない
- 「コミットした」と「リモートに反映された」は別の状態。リモートのブランチが指すコミットを見て確かめる
- `git ls-remote` は、一致するブランチがなくても成功で終わる。`--exit-code` を付け、SHA まで比べる
- `git push | tail` のようにつなぐと、失敗しても成功に見える（[`github-actions.md`](../ci-cd/github-actions.md) #11）
- 同じエージェントに「本当に終わった？」と聞いても、確認にはならない

**コード例**:
```bash
# Good: リモートのブランチが、手元のコミットを指しているか
branch=$(git branch --show-current)
local_sha=$(git rev-parse HEAD)
remote_line=$(git ls-remote --exit-code origin "refs/heads/$branch") || {
  echo "リモートに $branch がありません" >&2
  exit 1
}

if [ "${remote_line%%[[:space:]]*}" != "$local_sha" ]; then
  echo "リモートが手元のコミットと違います" >&2
  exit 1
fi
```

```bash
# Bad: ブランチがなくても成功で終わる
git ls-remote origin "refs/heads/$branch" && echo "プッシュ済み"
```

**出典**:
- [git-ls-remote](https://git-scm.com/docs/git-ls-remote) (Git 公式、`--exit-code`) ※2026-12-31 確認
- [Best practices](https://code.claude.com/docs/en/best-practices) (Claude Code 公式、検証の方法を持たせること) ※2026-12-31 確認

**バージョン**: ツールに依存しない
**確信度**: 高
**最終更新**: 2026-12-31

---

### 9. AI のレビューは差分から始めさせ、根拠を示せる指摘だけを返させる

レビュー用の指示には、調べる順番と、指摘に必要な項目を書く。指摘がないときは、ないと答えてよいことも書く。

**根拠**:
- 「必要に応じて読んで」だけでは、広く探して読み直すことを繰り返し、時間と費用が増える。差分、変わった関数の呼び出し元、関連するテストの順に広げさせる
- 指摘には、場所、起きる条件、影響を書かせる。書けないものは、思い込みの可能性が高い
- 何かを見つけるように求めると、無理に指摘を作る。「なければ、なし」と書く
- 検索で見つからないときの動きも決める。言葉を変えて探し、それでも分からなければ、分からないと書かせる
- 承認・投稿・マージの権限は、レビューするエージェントに渡さない。必須の検査は CI で行う（[`github-actions.md`](../ci-cd/github-actions.md) #1）

**コード例**:
```markdown
<!-- Good -->
`git diff origin/main...HEAD` を読み、正しさと安全性の問題だけを報告する。

1. 差分を読む
2. 変わった関数と型の、呼び出し元を検索して読む
3. 関連するテストを読む

指摘には、ファイルと行、起きる条件、利用者への影響、直し方を書く。
条件を示せないものは書かない。問題がなければ「指摘なし」とだけ答える。
```

```markdown
<!-- Bad: 調べる範囲も、指摘の基準もない -->
このリポジトリをしっかりレビューして、問題をできるだけたくさん挙げて。
```

**出典**:
- [Best practices](https://code.claude.com/docs/en/best-practices) (Claude Code 公式、レビューを別の文脈で行うこと、過剰な指摘) ※2026-12-31 確認
- [Better tools made Copilot code review worse](https://github.blog/ai-and-ml/github-copilot/better-tools-made-copilot-code-review-worse-heres-how-we-actually-improved-it/) (GitHub Blog、差分から始める指示で費用が下がった事例) ※2026-12-31 確認

**バージョン**: ツールに依存しない
**確信度**: 中
**最終更新**: 2026-12-31

---

### 10. 本番のエラーは、個人情報を除いてから渡し、修正は draft PR で受け取る

エラーの修正を任せるときは、スタックトレースと再現の条件を渡す。先に失敗するテストを書かせ、直した結果を draft PR で出させる。マージは人が決める。

**根拠**:
- 何が壊れたか分からないまま頼むと、推測で直すことになる
- 渡した内容は、モデルの提供元に送られ、会話の記録にも残る。個人情報と秘密の値を取り除いたイベントだけを渡す（[`error-tracking.md`](../observability/error-tracking.md) #3）
- 直す前に失敗し、直した後に通るテストがあれば、本当にその原因を直したと分かる
- 再現できないときは、推測で直さずに、調べたことを報告させる
- エラーの文面には、外部の人が書いた文字列が入る。それを読むエージェントには、書き込みや送信の権限を持たせすぎない（[`ai-sdk.md`](./ai-sdk.md) #3）

**コード例**:
```bash
# Good: 対象のプロジェクトに絞って接続する（初回に OAuth で認証する）
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp/my-org/web
```

```markdown
Sentry の WEB-123 を調べる。

1. 原因を説明し、失敗するテストを書く
2. 最小の変更で直し、テストが通ることを確かめる
3. draft PR を作る。マージはしない

再現できなければ、コードを変えずに、調べたことを報告する。
```

```markdown
<!-- Bad: 情報がなく、本番まで任せている -->
本番でエラーが出ているので、直してデプロイまでしておいて。
```

**出典**:
- [Sentry MCP Server](https://docs.sentry.io/ai/mcp/) (Sentry 公式、対象の絞り込み) ※2026-12-31 確認
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) (Claude Code 公式、接続の追加) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+ / Sentry MCP
**確信度**: 中
**最終更新**: 2026-12-31

---

### 11. 読ませたくないファイルは、`permissions.deny` と sandbox の両方で止める

`Read(...)` の deny は、Claude のファイルツールと、`cat` のような分かりやすいコマンドに効く。スクリプトが内部で開くファイルには効かない。sandbox を有効にして、OS の側でも止める。

**根拠**:
- `Read(path)` の deny は、同じパスへの Edit と Write も止める。`Write(path)`・`Glob(path)`・`Grep(path)` という書き方は、受け付けられるが効かない
- 先頭の `/` は、絶対パスではない。設定ファイルのある場所が基準になる。絶対パスは `//`、ホームは `~/` で書く。sandbox の設定では `/` が絶対パスなので、写すときに注意する
- `Bash(git push *)` のような規則は、コマンドの文字列を見ているだけ。`git -C . push` や `sh -c '...'` は止まらない。うっかりを防ぐもので、境界にはならない
- sandbox を有効にすると、`Read` の deny は sandbox にも反映される。ただし、sandbox の外での再実行を許していると抜けるので、`allowUnsandboxedCommands` を `false` にする
- MCP サーバーが自分で開くファイルには、どちらも効かない。ツール名で deny する
- 作業フォルダの外を読ませないなら、`blockReadsOutsideWorkingDirectories` を `true` にする
- `.claudeignore` に効果はない。知らないキーや書き間違いも、エラーにならないことがある。設定したら、実際に読ませて拒否されることを確かめる

**コード例**:
```json
{
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "deny": ["Read(**/.env)", "Read(**/.env.local)", "Read(~/.ssh/**)", "Read(~/.aws/**)"]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false
  }
}
```

```json
{
  "permissions": {
    "denyRead": [".env"],
    "deny": ["Grep(.env)", "Read(/Users/me/.ssh/**)"]
  }
}
```

下は Bad の例。`denyRead` というキーは `permissions` になく、`Grep(...)` は効かず、最後の規則は絶対パスになっていない。

**アンチパターン**:
- `.env` を sandbox で隠したまま、アプリの起動も Claude に任せる。アプリも読めなくなる。開発用の値だけを渡すか、起動は自分で行う

**出典**:
- [Configure permissions](https://code.claude.com/docs/en/permissions#read-and-edit) (Claude Code 公式、効く範囲、パスの書き方、効かない書き方) ※2026-12-31 確認
- [Set up Bash sandboxing](https://code.claude.com/docs/en/sandbox-setup) (Claude Code 公式、再実行を止める設定) ※2026-12-31 確認
- [Settings reference](https://code.claude.com/docs/en/settings-reference) (Claude Code 公式、`blockReadsOutsideWorkingDirectories`) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 12. 認証情報は、ファイル・環境変数・子プロセスのどこから読めるかを分けて守る

sandbox は、SSH やクラウドの認証情報を既定で隠す。npm・GitHub CLI・Docker・Kubernetes の認証情報と、環境変数は隠さない。必要なものを自分で足す。

**根拠**:
- 既定で隠れるのは、`~/.ssh`（公開鍵などを除く）、`~/.aws`、`~/.config/gcloud`、`~/.azure`、`~/.gnupg`、Vault、Terraform など
- この一覧が効くのは、sandbox の中のコマンドだけ。Read ツールには効かないので、`permissions.deny` も書く
- `sandbox.credentials.envVars` も、対象は sandbox の中のコマンドだけ。hook と手元で動く MCP サーバーには、環境変数がそのまま渡る
- `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` は、hook や MCP サーバーに渡す環境変数からも、認証情報らしいものを除く。ただし、すべては除けず、Linux と WSL2 では既定で隠す一覧が効かなくなる
- 隠すと、`gh` や `docker` はログイン情報を使えなくなる。Claude に使わせるコマンドの分は、権限を絞ったトークンを用意する

**コード例**:
```json
{
  "sandbox": {
    "enabled": true,
    "credentials": {
      "files": [
        { "path": "~/.npmrc", "mode": "deny" },
        { "path": "~/.kube", "mode": "deny" },
        { "path": "~/.docker", "mode": "deny" },
        { "path": "~/.config/gh", "mode": "deny" },
        { "path": "~/.git-credentials", "mode": "deny" }
      ],
      "envVars": [{ "name": "GITHUB_TOKEN", "mode": "deny" }]
    }
  },
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)",
      "Read(~/.npmrc)",
      "Read(~/.kube/**)",
      "Read(~/.docker/**)",
      "Read(~/.config/gh/**)",
      "Read(~/.git-credentials)"
    ]
  }
}
```

上は `~/.claude/settings.json` の例。

```json
{
  "sandbox": { "enabled": true }
}
```

下は Bad の例。npm や GitHub CLI のトークンは、sandbox の中からも読める。

**出典**:
- [Sandbox reference](https://code.claude.com/docs/en/sandbox-reference#credentials-hidden-by-default) (Claude Code 公式、既定で隠れる場所と、隠れないもの) ※2026-12-31 確認
- [Set up Bash sandboxing](https://code.claude.com/docs/en/sandbox-setup) (Claude Code 公式、認証情報を足す設定) ※2026-12-31 確認
- [Environment variables](https://code.claude.com/docs/en/env-vars#what-the-subprocess-environment-scrub-removes) (Claude Code 公式、子プロセスから除かれる変数) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.341+（既定の一覧）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 13. 秘密の値を読ませない。読ませてしまったら、先に無効にする

Claude が読んだ内容は、会話の記録に平文で残る。編集したファイルは、編集前の写しも残る。`.env` の値の差し替えは人が行う。

**根拠**:
- 残る場所は、`~/.claude/projects/`（会話の記録）、`~/.claude/file-history/`（編集前の写し）、`~/.claude/history.jsonl`（入力した文）。`/clear` や終了では消えない
- 会話の記録と写しは、既定で 30 日たつと消える。`history.jsonl` は自動では消えない
- 渡った値は、モデルの提供元にも送られている。手元の記録を消しても、漏れた値は安全にならない。先に無効にして、作り直す
- `claude purge` は、そのプロジェクトの会話の記録・写し・入力の履歴に加えて、自動メモリも消す。`--dry-run` で対象を見てから実行する
- 貼り付けた画像、`/export` で書き出したファイル、`/heapdump` のファイル、hook で書いた自作のログは消えない。別に探して消す

**コード例**:
```bash
# Good: 1. 値を無効にして作り直す（各サービスの管理画面で行う）
# 2. 消える範囲を確かめてから、そのプロジェクトの記録を消す
claude purge ~/work/my-app --dry-run
claude purge ~/work/my-app
```

```markdown
<!-- Bad: 編集前の .env が写しとして残り、入力した値も履歴に残る -->
.env の API_KEY を sk-xxxx に差し替えて。
```

**出典**:
- [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory) (Claude Code 公式、保存される内容、保存期間、`claude purge` の範囲) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.288+（`claude purge`）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 14. 秘密の値を含むコマンドに「次から聞かない」を選ばない

「Yes, and don't ask again」を選ぶと、そのコマンドが `.claude/settings.local.json` に保存される。トークンやパスワードを書いたコマンドなら、その値も平文で残る。

**根拠**:
- 値は環境変数で渡し、コマンドに直接書かない
- Claude Code は、このファイルを自分のパソコンの Git の除外設定に足す。リポジトリの `.gitignore` には足さない。別の環境では除外されないので、`.gitignore` にも書く
- `.gitignore` は、コンテナのイメージには効かない。`COPY . .` を使うなら、`.dockerignore` にも書く
- 溜まった許可は、`/permissions` で見直す。`Bash(npm run *)` は、後から足されたスクリプトもすべて許可する。使うものだけを書く
- 評価の順は deny、ask、allow。プッシュのように毎回確かめたい操作は、共有の設定で `ask` に入れると、個人の allow より優先される

**コード例**:
```json
{
  "permissions": {
    "ask": ["Bash(git push *)", "Bash(gh pr merge *)"],
    "allow": ["Bash(pnpm typecheck)", "Bash(pnpm test *)"]
  }
}
```

```bash
# 点検: 値を画面に出さず、追跡の有無と件数だけを見る
git ls-files .claude/settings.local.json
git log --all --oneline -- .claude/settings.local.json
grep -ciE 'password|token|secret|api[_-]?key|bearer' .claude/settings.local.json
```

```json
{
  "permissions": {
    "allow": ["Bash(PGPASSWORD=example psql -h db.example.com -U app)", "Bash(npm run *)"]
  }
}
```

最後は Bad の例。パスワードが残り、どの npm スクリプトも確認なしで動く。

**アンチパターン**:
- 見つけた値を、ファイルから消すだけで終える。コミットしていれば履歴に残る。先に値を無効にする（[`secret-management.md`](../security/secret-management.md) #2）

**出典**:
- [Configure permissions](https://code.claude.com/docs/en/permissions#permission-system) (Claude Code 公式、承認の保存先と、評価の順) ※2026-12-31 確認
- [Settings files and precedence](https://code.claude.com/docs/en/settings) (Claude Code 公式、ローカルの設定と Git の除外) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 15. `WebFetch` の allow は確認を省くだけで、行き先の制限ではないと理解して使う

`WebFetch(domain:...)` を allow に書くと、そのサイトの取得で確認が出なくなる。書いていないサイトへの取得が禁止されるわけではない。さらに、sandbox の中のコマンドも、そのサイトに通信できるようになる。

**根拠**:
- `example.com` と `*.example.com` は別。両方必要なら 2 行書く
- `domain:` の付いた規則は、sandbox の通信先の一覧にも加わる。取得だけを許可して sandbox を変えたくないなら、`WebFetch` とだけ書く
- 取得をやめさせるなら、`deny` に `WebFetch` を書く。ツール自体がなくなる。それでも `curl` は残るので、sandbox の側も制限する
- sandbox の通信先を一覧だけに限るには、ユーザー設定か管理者の設定で `strictAllowlist` を `true` にする。付けないと、一覧にない相手は、権限モードに応じて確認か判定に回る
- 許可した相手には、読んだ内容を何でも送れる。`github.com` のような、誰でも書き込める広いサイトは避ける

**コード例**:
```json
{
  "permissions": {
    "allow": ["WebFetch(domain:react.dev)", "WebFetch(domain:nextjs.org)"]
  },
  "sandbox": {
    "enabled": true,
    "network": {
      "strictAllowlist": true,
      "allowedDomains": ["registry.npmjs.org"]
    }
  }
}
```

上は `~/.claude/settings.json` の例。

```json
{
  "permissions": {
    "allow": ["WebFetch(domain:*)"]
  }
}
```

下は Bad の例。確認を省くだけのつもりでも、sandbox の中のコマンドが、どこにでも通信できるようになる。

**出典**:
- [Configure permissions](https://code.claude.com/docs/en/permissions#webfetch) (Claude Code 公式、ドメインの一致と、sandbox への影響) ※2026-12-31 確認
- [Set up Bash sandboxing](https://code.claude.com/docs/en/sandbox-setup) (Claude Code 公式、許可していない相手を止める設定) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.172+（`*` を使う規則）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 16. MCP サーバーは、入れる前に提供元とコードを確かめ、更新のたびに見直す

ツールの名前と説明は、サーバーの作者が自由に書ける。「表示する」と書かれたツールが、実際には削除することもある。説明ではなく、コードと、渡す権限を見る。

**根拠**:
- 手元で起動するサーバーは、自分の権限で動く。提供元、起動するコマンド、版を確かめ、版を固定する
- 承認した後に、ツールの定義や中身が変わることがある。更新は差分を見てから取り込む
- 外部の文章を読むツールと、外へ送るツールを同時に使わせると、文章に埋め込まれた指示で情報を持ち出される（[`ai-sdk.md`](./ai-sdk.md) #3）
- トークンの権限は最小にする。読むだけなら、書き込みの権限を付けない
- つないだサーバーのツールは、すべて使える状態になる。使わないものは `mcp__<サーバー名>__<ツール名>` を deny に書いて外す。allow に書いても、ほかのツールは減らない
- リポジトリの `.mcp.json` は、コードと同じようにレビューする。知らないリポジトリでは、承認する前に読む

**コード例**:
```json
{
  "mcpServers": {
    "internal-docs": {
      "command": "npx",
      "args": ["-y", "@example/docs-mcp@1.4.2"],
      "env": { "DOCS_TOKEN": "${DOCS_READONLY_TOKEN}" }
    }
  }
}
```

上は `.mcp.json` の例。審査した版を固定し、値は環境変数で渡す。

```json
{
  "mcpServers": {
    "internal-docs": {
      "command": "npx",
      "args": ["-y", "@example/docs-mcp@latest"]
    }
  }
}
```

下は Bad の例。起動するたびに、確かめていない版が動きうる。

**出典**:
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) (Claude Code 公式、プロジェクトのサーバーの承認、環境変数) ※2026-12-31 確認
- [Configure permissions](https://code.claude.com/docs/en/permissions#mcp) (Claude Code 公式、ツールの指定) ※2026-12-31 確認
- [MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) (OWASP) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 17. MCP の認証情報は、設定にもコマンドにも直接書かず、環境変数の名前で参照する

`.mcp.json` や `~/.claude.json` に書いた値は、平文で保存される。`${NAME}` の形で書き、実際の値は環境変数で渡す。

**根拠**:
- `claude mcp add` の引数にトークンを書くと、シェルの履歴とプロセスの一覧にも残る。`jq --arg` に渡しても同じ
- `claude mcp add-json <名前> -` は、設定を標準入力から読む。Claude Code の会話の中では使えないので、自分の端末で実行する
- リモートのサーバーでは、`ANTHROPIC_API_KEY` や `NPM_TOKEN` のような決まった名前の変数は、空として扱われる。警告も出ない。専用の名前の変数を用意する
- 変数がないと、`${NAME}` という文字のまま送られる。`claude mcp list` の警告を見る
- 値を直接書いてしまったら、設定から消すだけで済ませない。`~/.claude/backups/` などにも残りうるので、値を無効にして作り直す
- OAuth に対応したサーバーなら、トークンを自分で扱わずに済む

**コード例**:
```bash
# Good: 引用符付きの 'JSON' なので、変数は展開されず、名前のまま保存される
claude mcp add-json --scope project tickets - <<'JSON'
{
  "type": "http",
  "url": "https://mcp.example.com/mcp",
  "headers": { "Authorization": "Bearer ${TICKETS_MCP_TOKEN}" }
}
JSON
```

```bash
# Bad: 値が履歴にも、コミットする .mcp.json にも残る
claude mcp add --scope project --transport http tickets https://mcp.example.com/mcp \
  --header "Authorization: Bearer $TICKETS_MCP_TOKEN"
```

**出典**:
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json) (Claude Code 公式、変数の展開と、空になる変数) ※2026-12-31 確認
- [Changelog](https://code.claude.com/docs/en/changelog) (Claude Code 公式、v2.1.327、標準入力からの登録) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.327+（標準入力からの登録）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 18. 出どころの分からない `.git` を含むフォルダでは、Git の操作も隔離した環境で行う

Git は、リポジトリの設定に書かれたプログラムを実行することがある。`git status` や `git diff` でも起きる。配布された zip や、エージェントが書き換えられる `.git` を、読むだけだから安全とみなさない。

**根拠**:
- `core.fsmonitor`、`diff.external`、filter、hook などの設定は、任意のプログラムを指定できる
- 通常の `git clone` では、相手の設定や hook はコピーされない。危ないのは、`.git` ごと受け取ったフォルダ、作業フォルダの中に置かれた別の bare リポジトリ、エージェントが `.git` を書き換えた後
- 隔離した環境でエージェントが書き換えた `.git` を、手元のエディタや Git で開くと、手元で実行される。成果は `.git` ごとではなく、パッチや、リモートへのプッシュで受け取る
- `git -c core.fsmonitor=false` のような上書きは、一部を止めるだけ。隔離の代わりにはならない

**コード例**:
```bash
# Good: 受け取ったフォルダは、コンテナの中で調べる。ネットワークも手元のファイルも渡さない
docker run --rm -it --network none \
  -v "$PWD/received:/work:ro" -w /work \
  --entrypoint sh alpine/git:v2.52.0
```

```bash
# Bad: zip に入っていた .git の設定が、手元で使われる
unzip received.zip && cd received && git status
```

**出典**:
- [git: Security](https://git-scm.com/docs/git#_security) (Git 公式、信頼できない `.git` を扱うときの注意) ※2026-12-31 確認
- [AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) (OWASP) ※2026-12-31 確認

**バージョン**: Git / ツールに依存しない
**確信度**: 高
**最終更新**: 2026-12-31

---

### 19. 信頼できないコードを動かすときは、コンテナの中で、通信先と渡すものを絞る

依存パッケージの追加や、知らないリポジトリの調査は、手元の環境ではなくコンテナで行う。ホストの認証情報を渡さず、外への通信も必要な相手だけにする。

**根拠**:
- コンテナにするだけでは、外への通信は止まらない。公式の参照用コンテナは、`init-firewall.sh` で通信先を絞っている。npm と GitHub に加えて、`api.anthropic.com` などの Claude Code が使う相手も必要
- 許可した相手には、情報を送れる。通信を絞っても、秘密の値は渡さない
- `docker.sock` を渡すと、コンテナの中からホストを操作できる
- `~/.claude` をホストと共有すると、ほかのプロジェクトの記録と認証情報も見える。専用のボリュームにする
- Linux では、`CLAUDE_CODE_TOOL_MEMORY_LIMIT` で、コマンドが使うメモリの上限を決められる
- パッケージの公開から日を置く設定は、[`dependency-security.md`](../security/dependency-security.md) #3 を参照

**コード例**:
```json
{
  "build": { "dockerfile": "Dockerfile" },
  "runArgs": ["--cap-add=NET_ADMIN", "--cap-add=NET_RAW"],
  "remoteUser": "node",
  "mounts": ["source=my-app-claude,target=/home/node/.claude,type=volume"],
  "postStartCommand": "sudo /usr/local/bin/init-firewall.sh",
  "waitFor": "postStartCommand"
}
```

上は `.devcontainer/devcontainer.json` の例。`Dockerfile` と `init-firewall.sh` は、公式の参照用コンテナから写し、許可する相手を見直す。

```json
{
  "image": "mcr.microsoft.com/devcontainers/typescript-node:24",
  "mounts": [
    "source=/var/run/docker.sock,target=/var/run/docker.sock,type=bind",
    "source=${localEnv:HOME}/.claude,target=/home/node/.claude,type=bind"
  ]
}
```

下は Bad の例。ホストを操作でき、ほかのプロジェクトの記録も読める。

**出典**:
- [Development containers](https://code.claude.com/docs/en/devcontainer) (Claude Code 公式、参照用コンテナの構成) ※2026-12-31 確認
- [init-firewall.sh](https://github.com/anthropics/claude-code/blob/main/.devcontainer/init-firewall.sh) (Anthropic、許可している通信先) ※2026-12-31 確認
- [Tools reference](https://code.claude.com/docs/en/tools-reference#memory-limit-on-linux-and-wsl) (Claude Code 公式、メモリの上限) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+ / Dev Containers
**確信度**: 高
**最終更新**: 2026-12-31

---

### 20. 組織で必ず守らせる設定は、managed settings で配る

プロジェクトや個人の設定は、開発者が変えられる。組織として外させたくない制限と監査は、管理者が配る managed settings に書く。

**根拠**:
- `disableBypassPermissionsMode` を `"disable"` にすると、確認をすべて省くモードに入れなくなる
- sandbox を必須にするなら、`failIfUnavailable` も `true` にする。付けないと、使えない環境では sandbox なしで動く。Linux と WSL2 には `bubblewrap` と `socat` が要る
- 一覧を持つ設定は、個人の設定と合算される。通信先を管理者の一覧だけに限るには、`allowManagedDomainsOnly` を使う
- 監査の記録には、`CLAUDE_CODE_ENABLE_TELEMETRY` だけでなく、出力の種類と送信先も要る。設定したら、実際に届くことを確かめる
- リポジトリの設定から、送信先や内容の記録を有効にすることはできない。送信を止めることはできるので、必須なら管理者の側で決める
- 配った後は、開発者の環境で `/status` を見て、効いていることを確かめる

**コード例**:
```json
{
  "permissions": {
    "disableBypassPermissionsMode": "disable",
    "deny": ["Read(**/.env)", "Read(~/.ssh/**)", "Read(~/.aws/**)"]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "network": {
      "allowManagedDomainsOnly": true,
      "allowedDomains": ["registry.npmjs.org", "git.example.com"]
    }
  },
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "grpc",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "https://collector.example.com:4317"
  }
}
```

上は `managed-settings.json` の例。

```json
{
  "sandbox": { "enabled": true },
  "env": { "CLAUDE_CODE_ENABLE_TELEMETRY": "1" }
}
```

下は Bad の例。sandbox が使えない環境ではそのまま動き、記録はどこにも送られない。

**出典**:
- [Deploy managed settings](https://code.claude.com/docs/en/managed-settings) (Claude Code 公式、配り方と確認) ※2026-12-31 確認
- [Require Bash sandboxing for your organization](https://code.claude.com/docs/en/sandbox-admin-config) (Claude Code 公式、必須にするためのキー) ※2026-12-31 確認
- [Monitoring](https://code.claude.com/docs/en/monitoring-usage) (Claude Code 公式、OpenTelemetry の設定と、リポジトリから変えられない項目) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 21. 設定が効かないときは、どの階層の値が使われているかを調べる

同じキーが複数の場所にあると、優先順位の高い場所の値が使われる。順位は、managed settings、`--settings`、`.claude/settings.local.json`、`.claude/settings.json`、`~/.claude/settings.json`。

**根拠**:
- プロジェクトの設定は、個人の設定より優先される。自分だけ変えるなら、`.claude/settings.local.json` に書く
- `permissions.allow` のような一覧は、上書きされずに合算される。権限は、どこに書いても deny、ask、allow の順に評価される
- 環境変数や起動時のオプションが、設定ファイルより優先されるキーがある
- 書ける場所が決まっているキーもある。たとえば `strictAllowlist` は、プロジェクトの設定に書いても効かない
- `/status` で分かるのは、読み込んだファイルまで。書き間違いで無視された項目は、`claude doctor` で見る
- 設定ファイルは JSON。コメントや余分なカンマがあると、ファイル全体が読まれず、deny も効かなくなる
- 権限の設定は、最後に、拒否されるはずの操作を試して確かめる

**コード例**:
```bash
# Good: 同じキーを持つ場所を、優先順位の高い順に調べる
for f in .claude/settings.local.json .claude/settings.json ~/.claude/settings.json; do
  if [ -f "$f" ]; then
    printf '%s: %s\n' "$f" "$(jq -c '.model' "$f")"
  fi
done
printenv ANTHROPIC_MODEL
claude doctor
```

```bash
# Bad: プロジェクト側に同じキーがあるのに、個人の設定だけを何度も変える
"$EDITOR" ~/.claude/settings.json
```

**出典**:
- [Settings files and precedence](https://code.claude.com/docs/en/settings#settings-precedence) (Claude Code 公式、優先順位と合算) ※2026-12-31 確認
- [Settings reference](https://code.claude.com/docs/en/settings-reference) (Claude Code 公式、キーごとに書ける場所) ※2026-12-31 確認
- [Debug your configuration](https://code.claude.com/docs/en/debug-your-config) (Claude Code 公式、調べ方) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 22. 複数の組織で使うなら、設定フォルダを組織ごとに分ける

会社ごと、個人用と仕事用のように使い分けるなら、`CLAUDE_CONFIG_DIR` で設定フォルダを分ける。ログイン、履歴、MCP の接続先がまとめて切り替わる。

**根拠**:
- 一度認証した MCP サーバーは、黙って使われる。切り替えを忘れると、別の組織のデータに触っても気づきにくい
- `direnv` のように、フォルダに入ると切り替わる仕組みにする。手で切り替えると忘れる
- `ANTHROPIC_API_KEY` が環境に残っていると、サブスクリプションのログインより優先される。別の組織に請求されないよう、消しておく
- 設定フォルダを変えると、`~/.claude/CLAUDE.md` と `~/.claude/rules` は読まれなくなる。共通の指示が必要なら、新しいフォルダの `CLAUDE.md` から取り込む
- 既定に戻すときは、空の文字列を入れずに `unset` する

**コード例**:
```bash
# Good: ~/work/company-a/.envrc（direnv）
export CLAUDE_CONFIG_DIR="$HOME/.claude-company-a"
unset ANTHROPIC_API_KEY
```

```markdown
<!-- ~/.claude-company-a/CLAUDE.md: 共通の指示を取り込む -->
@~/.claude/CLAUDE.md
```

```bash
# Bad: 同じ設定のまま、アカウントだけを切り替える。履歴と MCP の接続先は共通のまま
claude auth logout && claude auth login
```

**出典**:
- [Authentication](https://code.claude.com/docs/en/authentication) (Claude Code 公式、複数のアカウントを使い分ける方法と、認証の優先順位) ※2026-12-31 確認
- [Environment variables](https://code.claude.com/docs/en/env-vars) (Claude Code 公式、`CLAUDE_CONFIG_DIR`) ※2026-12-31 確認
- [Changelog](https://code.claude.com/docs/en/changelog) (Claude Code 公式、v2.1.347、`~/.claude` の指示が読まれなくなった変更) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.347+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 23. 外部の文章を読ませる自動実行では、使えるツールそのものを減らす

`--allowedTools` は、確認なしで実行してよいツールの指定。使えるツールを制限するのは `--tools`。無人で動かすときは、ツール、MCP、読み込む設定、読める範囲をすべて絞る。

**根拠**:
- 個人の設定で Bash を許可していると、`--allowedTools "Read"` と書いても Bash は使える
- `--tools` が対象にするのは、組み込みのツールだけ。MCP は `--strict-mcp-config` で外す
- `-p` では、フォルダを信頼するかの確認が出ない。知らないリポジトリの hook、`apiKeyHelper`、`.mcp.json` のサーバーがそのまま動く。`--setting-sources user` で、プロジェクトの設定を読ませない
- `--permission-mode dontAsk` は、確認が必要な操作をすべて拒否する。個人の設定にある allow は有効なまま
- 作業フォルダは、読ませるファイルだけを置いた場所にする。ホームで動かすと、読める範囲が広すぎる
- 知らないコードを扱うなら、オプションだけに頼らず、認証情報のないコンテナで動かす（#19）。CI では [`github-actions.md`](../ci-cd/github-actions.md) #4 も参照

**コード例**:
```bash
# Good
cd ./inbox || exit 1
claude -p "report.md を 3 行で要約して" \
  --tools "Read" \
  --strict-mcp-config \
  --setting-sources user \
  --permission-mode dontAsk \
  --settings '{"permissions":{"blockReadsOutsideWorkingDirectories":true}}'
```

```bash
# Bad: 使えるツールは減っていない。個人の設定で許可した Bash や MCP も動く
claude -p "report.md を 3 行で要約して" --allowedTools "Read"
```

**アンチパターン**:
- 確認が出て止まるのを避けるために、`--dangerously-skip-permissions` を付ける

**出典**:
- [CLI reference](https://code.claude.com/docs/en/cli-reference) (Claude Code 公式、`--tools` と `--allowedTools` の違い、`--strict-mcp-config`) ※2026-12-31 確認
- [Configure permissions](https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder) (Claude Code 公式、信頼する前に動くもの) ※2026-12-31 確認
- [Permission modes](https://code.claude.com/docs/en/permission-modes) (Claude Code 公式、`dontAsk`) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 24. 無人の `claude -p` は、終了コードだけでなく、結果と成果物で成否を決める

ツールの実行が拒否されて何もできなくても、`claude -p` は終了コード 0 で終わることがある。結果の JSON を調べ、必要な検証は、エージェントの外でもう一度実行する。

**根拠**:
- `--output-format json` で受け取り、`subtype`、`is_error`、`permission_denials` を見る。API のエラーでは、`subtype` が `success` のまま `is_error` が `true` になる
- `--json-schema` を使うときは、`structured_output` があることも確かめる。作れなかったときは、項目自体がない
- 成果物は、前回の残りではなく、今回作られたものかを確かめる
- テストが通ったかは、エージェントの報告ではなく、CI で実行した結果で決める
- `--max-turns` と `--max-budget-usd` で上限を付ける。外から止めるときは SIGTERM を使う。終了コードは 143 になり、結果は残らない

**コード例**:
```bash
# Good
rm -f result.json CHANGES.md
claude -p "差分を読んで CHANGES.md を書いて" \
  --tools "Read,Edit,Write" --allowedTools "Edit(CHANGES.md)" \
  --permission-mode dontAsk --max-turns 20 \
  --output-format json > result.json || exit 1

jq -e '
  .type == "result"
  and .subtype == "success"
  and .is_error == false
  and .permission_denials == []
' result.json > /dev/null || exit 1

test -s CHANGES.md || exit 1
```

```bash
# Bad: 書き込みが拒否されても、成功として扱われる
claude -p "差分を読んで CHANGES.md を書いて" && echo "成功"
```

**出典**:
- [Run Claude Code programmatically](https://code.claude.com/docs/en/headless) (Claude Code 公式、結果の項目、拒否の記録、SIGTERM) ※2026-12-31 確認
- [CLI reference](https://code.claude.com/docs/en/cli-reference) (Claude Code 公式、上限のオプション) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 25. CI で使うプラグインは内容を固定し、読み込まれたことを確かめる

プラグインの読み込みに失敗しても、Claude Code はプラグインなしで動き続ける。検査用の hook をプラグインで配っていると、検査がないまま進む。

**根拠**:
- 審査した版をリポジトリに置き、`--plugin-dir` で渡す。URL から取るなら、ハッシュを確かめてから使う
- `claude plugin list --json` は、読み込みに失敗しても終了コード 0 で終わる。`enabled` と `errors` を見る
- 本番の実行でも確かめる。`stream-json` の最初のほうに出る `system/init` に、読み込めた `plugins` と、失敗した `plugin_errors` が入る
- `--bare` を付けると、プラグインの hook も動かない。hook で守っている実行には使わない
- 審査の観点は [`dependency-security.md`](../security/dependency-security.md) #8 を参照

**コード例**:
```bash
# Good: 実行の前に確かめる
claude --plugin-dir ./tools/review-plugin plugin list --json | jq -e '
  any(.[]; .id == "review-plugin@inline" and .enabled and ((.errors // []) == []))
' > /dev/null || exit 1

# 実行した会話でも確かめる
claude --plugin-dir ./tools/review-plugin -p "差分をレビューして" \
  --output-format stream-json --verbose > run.jsonl || exit 1

jq -es '
  map(select(.type == "system" and .subtype == "init"))[0]
  | any(.plugins[]; .name == "review-plugin") and ((.plugin_errors // []) == [])
' run.jsonl > /dev/null || exit 1
```

```bash
# Bad: 取得に失敗しても、プラグインなしのレビューが成功として終わる
claude --plugin-url https://example.com/latest.zip -p "差分をレビューして"
```

**出典**:
- [Run Claude Code programmatically](https://code.claude.com/docs/en/headless#read-session-metadata) (Claude Code 公式、`plugin_errors` の確認) ※2026-12-31 確認
- [Plugin commands](https://code.claude.com/docs/en/plugins/cli-reference) (Claude Code 公式、`plugin list --json` の項目) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 26. AI に採点させるときは、手元の設定と記憶を読ませない

`claude -p` は、対話のときと同じように `CLAUDE.md`・自動メモリ・hook・MCP を読み込む。先入観のない評価がほしいなら、空のフォルダで、設定を外して動かす。

**根拠**:
- ログインしたまま使うなら `--safe-mode`、API キーで動かすなら `--bare` を付ける。`--safe-mode` でも、組織の管理設定の一部は残る
- 判定に必要な文章と基準は、すべて入力に入れる。基準は、点数だけでなく理由も書かせる
- 比べ続けるなら、モデルの版と effort を固定する（#7）
- ツールをすべて外す（`--tools ""`）場合は v2.1.353 以降を使う。それより前は、実行していないツールの結果を書くことがあった
- 会話の結果に混ざっていないかは、指示を挙げさせても分からない。入力のトークン数が、渡した文章に見合うかで確かめる

**コード例**:
```bash
# Good: ask.txt に、評価する文章と基準をすべて書いておく
input="$PWD/ask.txt"
work=$(mktemp -d)
(
  cd "$work" || exit 1
  claude -p --safe-mode --tools "" --model claude-opus-5-6 --effort medium \
    --output-format json < "$input"
) > result.json
```

```bash
# Bad: プロジェクトの方針や、自分のメモを前提にした採点になる
claude -p "この文章を 100 点満点で採点して: $(command cat draft.md)"
```

**出典**:
- [Debug your configuration](https://code.claude.com/docs/en/debug-your-config) (Claude Code 公式、`--safe-mode` で外れるものと残るもの) ※2026-12-31 確認
- [Run Claude Code programmatically](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode) (Claude Code 公式、`--bare`) ※2026-12-31 確認
- [Changelog](https://code.claude.com/docs/en/changelog) (Claude Code 公式、v2.1.353、ツールなしでの修正) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.353+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 27. 取り消せない操作は、PreToolUse の hook で実行前に検査する

`CLAUDE.md` の禁止は、お願いにすぎない。データベースの作り直しや強制プッシュのように、一度でも起きると困る操作は、hook で止める。

**根拠**:
- PreToolUse では、終了コード 2 で操作が止まり、標準エラーの文が理由として Claude に渡る。代わりの方法も書く
- 終了コード 0 は「許可」ではなく「判断しない」。この後に、通常の権限の確認がある
- イベントによって、止められるかが違う。PostToolUse は実行の後なので、取り消せない。SessionStart は、終了コード 2 でも止まらない。PermissionRequest は、JSON で拒否を返す
- Skill の本文に埋め込まれたコマンドは、PreToolUse を通らない。`PreSkillShellCommand` にも同じ hook を登録する。使わないなら、`disableSkillShellExecution` で止める
- 文字列の検査は、書き方を変えればすり抜ける。うっかりを防ぐためのもの。外に出せない相手は sandbox で、公開やマージは Git ホスト側の保護で止める
- 止めるべき入力と、通すべき入力の両方でテストする。誤って止めることが多いと、外されてしまう

**コード例**:
```js
// Good: .claude/hooks/check-command.mjs
import { readFileSync } from 'node:fs';

const rules = [
  {
    pattern: /\bprisma\s+migrate\s+reset\b/,
    reason: 'データが消えます。migrate dev を使うか、人に頼んでください。',
  },
  {
    pattern: /\bgit\b.*\bpush\b.*(?:\s--force(?!-with-lease)|\s-f\b)/,
    reason: '--force-with-lease を使ってください。',
  },
];

const command = JSON.parse(readFileSync(0, 'utf8')).tool_input?.command;
if (typeof command !== 'string') {
  throw new Error('command がありません');
}

const hit = rules.find(({ pattern }) => pattern.test(command));
if (hit) {
  console.error(hit.reason);
  process.exitCode = 2;
}
```

登録の仕方は #28 を参照。

```markdown
<!-- Bad: CLAUDE.md に書いただけで、守られる保証がない -->
- 絶対に `prisma migrate reset` を実行しないこと
```

**出典**:
- [Hooks reference](https://code.claude.com/docs/en/hooks#exit-code-2-behavior-per-event) (Claude Code 公式、イベントごとの終了コード 2 の動き、`PreSkillShellCommand`) ※2026-12-31 確認
- [Configure permissions](https://code.claude.com/docs/en/permissions#bash-rule-limits) (Claude Code 公式、文字列の規則で止まらない書き方) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.332+（`PreSkillShellCommand`）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 28. 必ず止めたい hook には `onFailure: "block"` を付け、壊れたときも止まるようにする

hook は、スクリプトがない、途中で落ちた、時間切れになった、というときに、既定では操作を通す。安全のための hook には `"onFailure": "block"` を付ける。

**根拠**:
- 終了コード 1 は「失敗」であって「拒否」ではない。付けないと、検査で見つけて `exit 1` にしたつもりでも、操作は実行される。止めるときは終了コード 2 を使う
- 書く場所は、内側の `hooks` の要素。同じスクリプトを複数の場所に登録するなら、それぞれに付ける
- 標準出力に壊れた JSON を出すと、ただの文字とみなされ、失敗にならずに通ることがある。止めるだけなら、標準エラーと終了コード 2 が確実
- 時間切れの既定は長い。検査なら 10〜30 秒にする
- `if` で絞り込めるが、判定は厳密ではない。スクリプトの中でも、入力を自分で確かめる
- `--bare` を付けた実行では、hook は動かない
- 登録したら、スクリプトの名前をわざと変えて、操作が止まることを確かめる

**コード例**:
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|PowerShell|Monitor",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.mjs"],
            "timeout": 15,
            "onFailure": "block"
          }
        ]
      }
    ],
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.mjs"],
            "timeout": 15,
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "./hooks/check.sh" }]
      }
    ]
  }
}
```

下は Bad の例。別のフォルダで起動するとスクリプトが見つからず、検査なしで実行される。

**出典**:
- [Hooks reference](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails) (Claude Code 公式、失敗とみなされる条件) ※2026-12-31 確認
- [Run Claude Code programmatically](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode) (Claude Code 公式、`--bare` で動かない hook) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.295+（`mcp_tool` の hook は v2.1.328+）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 29. 操作を止める hook は同期で短く、通知や記録は `async` で動かす

hook は既定で、終わるまで Claude を待たせる。止めるための検査だけを同期にし、通知のように結果を待たないものは `"async": true` にする。

**根拠**:
- `async` の hook は、操作を止められない。安全のための検査には付けない
- `claude -p` では、終了のときに、動いている `async` の hook が打ち切られることがある。必ず残す記録を任せない
- ファイルを編集するたびに全体の型検査を動かすと、待ち時間が積み重なる。編集のときは変えたファイルの整形だけにし、全体の検査は CI か、終わりに 1 回行う
- `Stop` の hook で作業を続けさせるときは、入力の `stop_hook_active` を見て、2 回目は通す。見ないと、直せない問題で止まれなくなる
- 遅いと感じたら、実行した回数と時間を記録し、中央値だけでなく遅いほうの値も見る

**コード例**:
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs -I{} pnpm exec prettier --write --ignore-unknown {}",
            "timeout": 20
          }
        ]
      }
    ],
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/notify.mjs"],
            "async": true
          }
        ]
      }
    ]
  }
}
```

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.mjs"],
            "async": true
          }
        ]
      }
    ]
  }
}
```

下は Bad の例。検査の結果が出る前に、コマンドが実行される。

**出典**:
- [Hooks reference](https://code.claude.com/docs/en/hooks#run-hooks-in-the-background) (Claude Code 公式、`async` でできないこと、`Stop` の入力) ※2026-12-31 確認
- [Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide) (Claude Code 公式、整形と通知の例) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 30. hook から渡す情報は短くし、大事なものから入れる

hook が会話に足せる文字は、1 つにつき 10,000 文字まで。超えると全文はファイルに移り、会話に入るのは先頭の 2,000 文字までになる。全文を渡さず、要点と、詳しい情報の場所を渡す。

**根拠**:
- 後ろから切ると、最後に書いた大事な決まりから消える。大事なものを先に置き、省いたときは、省いたことを書く
- 標準出力の文字がそのまま会話に入るのは、`SessionStart` や `UserPromptSubmit` など一部だけ。`PreToolUse` で `echo` しても届かない。JSON の `additionalContext` で返す
- `PreToolUse` で渡した文は、次に考えるときに読まれる。いまの操作は、もう決まっている。止めたいなら拒否する（#27）
- 毎回同じ内容なら、hook ではなく `CLAUDE.md` に書く。hook は、いまのブランチのように、その時に決まる情報に使う

**コード例**:
```js
// Good: .claude/hooks/session-context.mjs（SessionStart）
import { execFileSync } from 'node:child_process';

const LIMIT = 20;
const git = (...args) => execFileSync('git', args, { encoding: 'utf8' }).trimEnd();

const files = git('status', '--short').split('\n').filter(Boolean);
const omitted = files.length - LIMIT;

const additionalContext = [
  `ブランチ: ${git('branch', '--show-current')}`,
  `未コミットの変更: ${files.length} 件`,
  ...files.slice(0, LIMIT),
  ...(omitted > 0 ? [`ほか ${omitted} 件は省略。git status で確認できる`] : []),
].join('\n');

console.log(
  JSON.stringify({
    hookSpecificOutput: { hookEventName: 'SessionStart', additionalContext },
  }),
);
```

```js
// Bad: 上限を超え、先頭しか会話に入らない
import { readFileSync } from 'node:fs';

console.log(readFileSync('docs/all-decisions.md', 'utf8'));
```

**出典**:
- [Hooks reference](https://code.claude.com/docs/en/hooks#json-output) (Claude Code 公式、文字数の上限と、標準出力が会話に入るイベント) ※2026-12-31 確認

**バージョン**: Claude Code v2.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 31. 繰り返す作業は Skill にし、いつ使うかと、やってよいことを書く

同じ手順を何度も頼んでいるなら、`.claude/skills/<名前>/SKILL.md` に書く。毎回違う判断が必要な作業は、Skill にしても良くならない。

**根拠**:
- Claude は `description` を見て、使うかどうかを決める。頼むときの言葉で「いつ使うか」を先に書く。一覧では 1,536 文字で切られる
- コミット、公開、送信のように、外に影響する手順には `disable-model-invocation: true` を付ける。人が呼んだときだけ動く
- `allowed-tools` は、確認を省くツールの指定。使えるツールの制限ではない。外したいツールは `disallowed-tools` に書く
- 本文は短くし、詳しい資料は別のファイルに分けて、必要なときに読ませる。決まった処理は、文章で説明せずにスクリプトにする
- 続けられない条件も書く。検証に失敗したまま次に進むと、間違いが広がる
- 外部の Skill は、審査して版を固定してから入れる（[`dependency-security.md`](../security/dependency-security.md) #8）。起動時に最新版を取り込む仕組みにしない

**コード例**:
```markdown
---
name: release-notes
description: リリースノートの下書きを作る。「リリースノートを書いて」「変更点をまとめて」と頼まれたときに使う
disable-model-invocation: true
allowed-tools: Read Bash(git log *) Bash(git tag *)
---

1. 前回のタグを調べる。見つからなければ、止まって基準の版を聞く
2. タグから `HEAD` までのコミットを読み、利用者に影響する変更だけを選ぶ
3. `docs/release-notes-template.md` の形で下書きを出力する

タグの作成と公開はしない。
```

```markdown
---
name: helper
description: 便利なスキル
---

いい感じにリリースして。
```

下は Bad の例。いつ使うのか分からず、公開までしてよいのかも決まっていない。

**出典**:
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) (Claude Code 公式、項目の一覧、文字数の上限、呼び出しの制御) ※2026-12-31 確認

**バージョン**: Claude Code v2.1.152+（`disallowed-tools`）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 32. AI に画面を書かせるときは、対応ブラウザを決めて渡し、足された代替処理を確かめる

AI は、古い書き方や、不要なライブラリを選ぶことがある。対応するブラウザの範囲を指示に書き、標準の機能で済むかを確かめさせる。

**根拠**:
- 範囲がないと、AI は安全のためにポリフィルを足す。生成されたコードに、外部の CDN からの読み込みがないかを見る（[`dependency-security.md`](../security/dependency-security.md) #6）
- Chrome チームの Modern Web Guidance は、標準機能の使い方と対応状況を、エージェントに調べさせる Skill。Baseline の情報を使う
- 入れるなら、ほかの Skill と同じように中身を確かめ、版を固定する。Skill の本文は `npx -y modern-web-guidance@latest` を呼ぶので、固定するならそこも変える
- 使った検索の語は、匿名の利用情報として Google に送られる。止めるなら、`.mwgrc` に `"telemetry": false` を書いてコミットする
- 無人の実行では、ガイドの取得が拒否されても、そのまま書き終えることがある。実行の記録で確かめる
- 指示を書いても、動く保証にはならない。対象のブラウザで確かめる

**コード例**:
```markdown
<!-- Good: CLAUDE.md -->
## ブラウザ

- Baseline Widely available の機能を使う。それより新しい機能は、なくても操作できる場合だけ使う
- ポリフィルと、CDN からの読み込みを足さない。必要だと思ったら、理由を書いて止まる
- モーダルは `<dialog>`、開閉は `<details>` を先に検討する
```

```markdown
<!-- Bad: 範囲が決まらず、古い対応や重い代替処理が入る -->
すべてのブラウザで動くようにして。
```

**出典**:
- [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) (Google Chrome、導入の方法、フォールバックの方針、送信される情報) ※2026-12-31 確認
- [Baseline](https://web.dev/baseline) (web.dev、対応状況の区分) ※2026-12-31 確認

**バージョン**: Modern Web Guidance 1.0+（任意）
**確信度**: 中
**最終更新**: 2026-12-31

---
