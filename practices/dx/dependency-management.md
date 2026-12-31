# 依存管理のベストプラクティス

依存の版の固定、範囲の決め方、不要な依存の整理、手元での修正を扱う。

> 脆弱性への対応、更新の自動化、インストール時の守りは [`security/dependency-security.md`](../security/dependency-security.md) を参照。

## ルール

### 1. lockfile をコミットし、パッケージマネージャーと Node.js の版も固定する

lockfile をリポジトリに入れ、CI では lockfile を書き換えないインストールを使う。パッケージマネージャーは `packageManager`、Node.js は 1 つのファイルで版を決める。

**根拠**:
- `package.json` の範囲指定だけでは、インストールした日によって入る版が変わる
- lockfile があっても、OS やパッケージマネージャーの版が違えば結果は変わりうる。道具の版もそろえる
- pnpm は、`packageManager` に書いた版を自分で取得して実行する。Corepack は Node.js 25 以降に同梱されないが、pnpm だけならなくてよい
- npm は `packageManager` を見ても自分を切り替えない。`devEngines.packageManager` を書くと、範囲外の版での実行を止められる
- CI で `lockfile` の不一致が出たら、手元でインストールし直して差分をコミットする。`--no-frozen-lockfile` で通さない
- 手元の `npm ci` だけが通るなら、`npm config get legacy-peer-deps` を調べる。`~/.npmrc` で `true` だと peer の競合が無視され、CI でだけ失敗することがある
- その設定を外して `npm install --package-lock-only` で lockfile を作り直す。外せないなら、プロジェクトの `.npmrc` に書いてコミットし、CI とそろえる
- lockfile の競合は、手で編集しない。`package.json` の競合を直してから `pnpm install` で作り直し、差分を確認する

**コード例**:
`package.json`（pnpm の場合）

```json
{
  "private": true,
  "packageManager": "pnpm@12.31.0",
  "engines": { "node": ">=24" }
}
```

`package.json`（npm の場合）

```json
{
  "private": true,
  "devEngines": {
    "runtime": { "name": "node", "version": "^24.0.0", "onFail": "error" },
    "packageManager": { "name": "npm", "version": "^11.0.0", "onFail": "error" }
  }
}
```

```bash
# Good: lockfile と package.json が合わなければ失敗する
pnpm install --frozen-lockfile   # npm なら npm ci
```

```bash
# Bad: CI の中で lockfile を書き換え、手元と違う版で検査する
pnpm install --no-frozen-lockfile
```

CI での準備の書き方は [`ci-cd/github-actions.md`](../ci-cd/github-actions.md) #1 を参照。

**出典**:
- [pnpm install](https://pnpm.io/cli/install) (pnpm、--frozen-lockfile と CI の既定) ※2026-12-31 確認
- [pmOnFail](https://pnpm.io/settings/cli#pmonfail) (pnpm、packageManager の版の取得) ※2026-12-31 確認
- [devEngines](https://docs.npmjs.com/cli/v12/configuring-npm/package-json#devengines) (npm) ※2026-12-31 確認
- [Corepack](https://github.com/nodejs/corepack) (Node.js、同梱される版) ※2026-12-31 確認
- [npm ci passed on my machine and failed in CI. The cause was one line in ~/.npmrc](https://dev.to/abhishekjaiswals/npm-ci-passed-on-my-machine-and-failed-in-ci-the-cause-was-one-line-in-npmrc-539g) (dev.to abhishekjaiswals、原因の調べ方と直し方) ※2027-01-01 確認

**バージョン**: pnpm 11+ / npm 10.9+（`devEngines`）/ Node.js 24+
**確信度**: 高
**最終更新**: 2027-01-01

---

### 2. 依存の範囲指定は互換性の約束として読み、メジャー更新は小さく分けて進める

アプリの版は lockfile で固定されるので、`package.json` の範囲は「どこまでの更新を受け入れるか」を表す。メジャー更新は、移行ガイドを読み、変更の種類ごとに分けて進める。

**根拠**:
- `^` の意味は 0 系で変わる。`^18.3.0` は 19.0.0 未満、`^0.2.0` は 0.3.0 未満になる
- TypeScript はマイナー版でも型エラーが増えることがある。`~` にして、上げるときに確かめる
- 公開するライブラリでは、範囲が利用者の選べる版を決める。狭くしすぎると、同じ依存が二重に入る
- 一度に何版も上げるときは、版ごとではなく「変更の種類ごと」に直す。同じ箇所を何度も書き換えずに済む
- 更新のボットは、エラーを出さずに止まることがある。PR が一定期間来ていないことに気づける仕組みを用意する
- 自動マージの範囲と待機期間は [`security/dependency-security.md`](../security/dependency-security.md) #2

**コード例**:
```json
{
  "dependencies": {
    "next": "~16.5.3",
    "zod": "^4.6.7"
  },
  "devDependencies": {
    "typescript": "~6.0.3"
  }
}
```

```markdown
<!-- Good: メジャー更新の PR を分ける順序 -->
1. 今の版でも動く書き方へ直す（非推奨の警告を消す）
2. 公式の codemod だけを適用する（機械的な差分）
3. 版を上げ、残りの破壊的変更を直す
4. 主要な画面を E2E と画像の比較で確かめる
```

```json
{
  "dependencies": {
    "next": "latest"
  }
}
```

Bad: `latest` では、lockfile を作り直したときにメジャー版が上がる。

**出典**:
- [Semantic Versioning](https://semver.org/) (0 系の扱い) ※2026-12-31 確認
- [node-semver](https://github.com/npm/node-semver) (npm、`^` と `~` の範囲) ※2026-12-31 確認
- [Upgrading](https://nextjs.org/docs/app/guides/upgrading) (Next.js、codemod と移行ガイド) ※2026-12-31 確認
- [Renovateが3週間PRを出していなかった](https://zenn.dev/playpark/articles/renovate-oom-schedule-watchdog) (Zenn、ボットが止まった事例) ※2026-12-31 確認

**バージョン**: ツールに依存しない
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. 利用側と同じ実体を使う必要がある依存は `peerDependencies` に置く

React のコンポーネントを配るパッケージでは、`react` を `peerDependencies` に宣言し、開発用に `devDependencies` にも入れる。`dependencies` には入れない。

**根拠**:
- コンポーネントが使う React と、`react-dom` が使う React が別の実体だと、Hook の呼び出しが失敗する。版が同じでも、実体が 2 つあれば起きる
- `dependencies` に入れると、利用側の版と合わないときに 2 つ目が入る
- 対応すると宣言した版は、すべて CI で試す。`^18 || ^19` と書くなら、両方で動かす
- `pnpm dedupe` は、互いに受け入れられる範囲の中で版をまとめる。範囲が合わない依存は解消できない
- `overrides` は範囲を無視して版を差し替えるだけで、動く保証はない。使うなら #5 のパッチと同じように、理由と消す条件を残す

**コード例**:
```json
{
  "name": "@acme/ui",
  "peerDependencies": {
    "react": "^18.3.0 || ^19.0.0"
  },
  "devDependencies": {
    "react": "^19.3.1"
  }
}
```

```yaml
# Good: pnpm-workspace.yaml。peer の不一致をインストールの失敗にする
strictPeerDependencies: true
```

```bash
# どこから 2 つ目の React が入ったかを調べる
pnpm -r why react
```

```json
{
  "name": "@acme/ui",
  "dependencies": {
    "react": "^18.3.0"
  }
}
```

Bad: 利用側が React 19 なら、18 と 19 の両方が入る。

**出典**:
- [Rules of Hooks: Duplicate React](https://react.dev/warnings/invalid-hook-call-warning) (React、実体が複数あるときの失敗) ※2026-12-31 確認
- [peerDependencies](https://docs.npmjs.com/cli/v12/configuring-npm/package-json#peerdependencies) (npm) ※2026-12-31 確認
- [Peer dependency settings](https://pnpm.io/settings/peer-dependencies) (pnpm、strictPeerDependencies) ※2026-12-31 確認
- [pnpm dedupe](https://pnpm.io/cli/dedupe) (pnpm) ※2026-12-31 確認

**バージョン**: pnpm 11+（設定は `pnpm-workspace.yaml`）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. 使われていない依存・ファイル・export は Knip で見つけ、使い道を確かめてから消す

Knip を CI で動かし、使われていないコードと依存を増やさない。報告は「参照が見つからない」という意味なので、設定ファイルや CLI からの利用を確かめてから消す。

**根拠**:
- 使わない依存も、インストールの時間と、脆弱性や乗っ取りの経路を増やす
- Knip は、Next.js や Vitest などの設定を読み、入口のファイルを自動で見つける。一覧を手で書く前に、そのまま動かして差を見る
- 通常の実行では、テストからだけ使われているコードは「使用中」になる。`--production` は、`!` を付けた本番用の入口だけから調べるので、テスト専用になったコードも見つかる
- 誤検出を `ignoreDependencies` に入れるときは、理由を書く。広い除外は、本当に不要なものも隠す
- 既に多数の報告がある場合は、`--include dependencies` のように種類を絞って始める

**コード例**:
```jsonc
// Good: knip.jsonc。自動で見つからない入口だけを足す
{
  "$schema": "https://unpkg.com/knip@6/schema-jsonc.json",
  "entry": ["scripts/*.ts", "src/worker.ts!"],
  "project": ["scripts/**/*.ts", "src/**/*.{ts,tsx}!"],
  // Dockerfile の中の CLI として使う
  "ignoreDependencies": ["dotenv-cli"]
}
```

```bash
pnpm knip                # テストや開発用の設定も含めて調べる
pnpm knip --production   # 本番の入口から使われるものだけを調べる
```

```jsonc
// Bad: 報告を消すためにまとめて除外し、不要な依存も見えなくなる
{ "ignoreDependencies": [".*"] }
```

**出典**:
- [Configuration](https://knip.dev/reference/configuration) (Knip) ※2026-12-31 確認
- [Production mode](https://knip.dev/features/production-mode) (Knip、`!` を付ける対象) ※2026-12-31 確認
- [Handling issues](https://knip.dev/guides/handling-issues) (Knip、誤検出の確かめ方) ※2026-12-31 確認

**バージョン**: Knip 6+（`depcheck` は開発終了）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 5. 依存の不具合を手元で直すときは、パッチをファイルに残し、消す条件を決める

`node_modules` を直接編集せず、`pnpm patch` で差分をファイルにする。上流への報告と、パッチを消す条件を一緒に記録する。

**根拠**:
- `node_modules` の編集は、次のインストールで消え、ほかの人や CI には届かない
- パッチは対象の版に結び付く。版を固定して指定し、更新で当たらなくなったときに気づけるようにする
- 上流にマージされても、修正版が公開され、それを導入するまでは消せない。導入後にパッチなしでテストを通してから消す
- 例外を握りつぶして動いたように見せる変更は、パッチにしない。原因を直すか、使う側で避ける
- `overrides` で版を差し替える場合も同じ。対象を `親>子` の形で絞り、全体に効かせない

**コード例**:
```bash
# Good: 表示されたフォルダーで編集し、差分を patches/ に保存する
pnpm patch some-lib@2.4.1
pnpm patch-commit '<表示されたパス>'
```

```yaml
# Good: pnpm-workspace.yaml
patchedDependencies:
  # 日付の解析で例外になる不具合。https://github.com/example/some-lib/pull/123
  # この修正を含む版を入れたら消す
  some-lib@2.4.1: patches/some-lib@2.4.1.patch

overrides:
  # parent-lib が要求する古い child-lib だけを差し替える
  'parent-lib>child-lib': 3.2.1
```

```bash
# Bad: 次のインストールで消え、CI では直っていない
sed -i '' 's/throw err/return null/' node_modules/some-lib/dist/index.js
```

npm には同等の機能がないので `patch-package`、Yarn 2 以降では `yarn patch` を使う。

**出典**:
- [pnpm patch](https://pnpm.io/cli/patch) (pnpm) ※2026-12-31 確認
- [pnpm patch-commit](https://pnpm.io/cli/patch-commit) (pnpm) ※2026-12-31 確認
- [Overrides](https://pnpm.io/settings/dependency-resolution#overrides) (pnpm、対象を親で絞る書き方) ※2026-12-31 確認
- [patch-package](https://github.com/ds300/patch-package) (npm で使う場合) ※2026-12-31 確認

**バージョン**: pnpm 11+（10 以前は `package.json` の `pnpm` に書く場合もある）
**確信度**: 高
**最終更新**: 2026-12-31

---
