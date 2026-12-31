# 依存セキュリティのベストプラクティス

> このファイルは、脆弱性の監査、更新の方針、インストール時の守り、SBOM、npm 以外の入手元（拡張機能・外部スクリプト・スキル）を扱う。
> lockfile、`packageManager`、メジャー更新の進め方は [`dx/dependency-management.md`](../dx/dependency-management.md) を参照。

## ルール

### 1. 既知の脆弱性は PR・main・毎日の定期実行で調べ、悪用の有無と到達できるかで直す順番を決める

コードを変えなくても、新しい脆弱性は後から見つかる。PR のときだけでなく、`main` に対しても毎日調べる。

直す順番は、次の順に確かめて決める。
1. すでに悪用されているか（CISA の KEV に載っているか）
2. 問題の機能を使っていて、外から届くか
3. 深刻度（CVSS）と、悪用される確率の予測（EPSS）

**根拠**:
- CVSS は脆弱性そのものの重さで、自分のアプリでの危険の大きさではない
- 直接の依存を上げても消えないときは、`pnpm why <パッケージ>` で親をたどる。親の更新、範囲を絞った `overrides`、メジャー更新の順に試す。`overrides` には、外す条件を書き残す
- `npm audit fix --force` は、メジャー版の変更も行う。`--dry-run` で内容を見て、テストを通してから採用する
- すぐ直せないものは、対象の ID・理由・担当・期限を決めて例外にする。期限が来たら見直す
- Node.js 本体と、npm に同梱された依存は、アプリの監査には出ない。ランタイムも更新の対象に入れる
- 修正版を配信した後に、もう一度調べて、消えたことを確かめる

**コード例**:
```yaml
# .github/workflows/audit.yml（action の固定は ci-cd/github-actions.md #7）
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: '17 0 * * *'

permissions:
  contents: read

jobs:
  audit:
    runs-on: ubuntu-26.04
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: pnpm/setup@v3
        with: { install: false }
      # Good: 監査だけならインストールは要らない。high 以上が残れば失敗する
      - run: pnpm audit --audit-level=high

      # Bad: 脆弱性も、監査自体の失敗も隠す
      # - run: pnpm audit || true
```

**出典**:
- [pnpm audit](https://pnpm.io/cli/audit) (pnpm公式、終了コードと例外の設定) ※2026-12-29 確認
- [npm audit](https://docs.npmjs.com/cli/v12/commands/npm-audit) (npm公式、`--force` の動作) ※2026-12-29 確認
- [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) (CISA) ※2026-12-29 確認
- [アップデートで消えない推移的依存の脆弱性を、pnpm overrides で壊さずに潰す](https://zenn.dev/devoctane/articles/pnpm-audit-zero-transitive-overrides-nextjs) (Zenn devoctane、`pnpm why` で親の完全固定を特定し、更新 → スコープ付き overrides → メジャー更新の順で audit 0 件にした事例) ※2026-11-26 fetch

**バージョン**: npm 12、pnpm 12（考え方は共通）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 依存の更新は自動で PR を作り、公開から日数がたった版だけを、種類ごとに決めた範囲で自動マージする

更新をためると、差分が大きくなって上げにくくなる。更新ポリシーの正本はこのルールで、メジャー更新の進め方は [`dx/dependency-management.md`](../dx/dependency-management.md) #2 を参照。

| 更新 | 対象 | 扱い |
|---|---|---|
| patch | すべて | 待機期間を過ぎた版を、CI が通れば自動マージ |
| minor | 開発用 | 同上 |
| minor | 本番用 | 人がレビューしてマージ |
| major | すべて（`@types/*` も含む） | 人が移行の手順を確認してマージ |
| セキュリティ修正 | すべて | 待機期間と予定の外で、すぐ PR を作る |

**根拠**:
- Renovate の `minimumReleaseAge` と Dependabot の `cooldown` は、公開からの日数を見る。PR を作ってからの待ち時間ではない
- 待機期間は、pnpm 側の設定（#3）より長くする。同じだと、少し遅れて公開された関連パッケージが pnpm の検査に残り、lockfile の更新が失敗することがある
- Dependabot の `cooldown` は、セキュリティ修正には適用されない
- Dependabot の通知は、GitHub Advisory Database でレビュー済みになってから出る。`npm audit` も同じように遅れる。重要な依存は、公式の発表も直接確かめる（#7）
- 当面上げない更新は `ignore` に入れ、理由と追跡する Issue をコメントで残す

**コード例**:
```json5
// renovate.json5
{
  extends: ['config:recommended'],
  timezone: 'Asia/Tokyo',
  schedule: ['before 9am on monday'],
  minimumReleaseAge: '8 days', // Good: pnpm 側の 7 日より長くする
  packageRules: [
    { matchDepTypes: ['devDependencies'], matchUpdateTypes: ['patch', 'minor'], automerge: true },
    { matchDepTypes: ['dependencies'], matchUpdateTypes: ['patch'], automerge: true },
    { matchUpdateTypes: ['major'], automerge: false },
  ],
  // セキュリティ修正は、予定と待機期間の外で PR を作る
  vulnerabilityAlerts: { schedule: ['at any time'], minimumReleaseAge: null },
}

// Bad: 種類を区別せず、すべて自動マージする
// { automerge: true }
```

Dependabot は PR を作るだけなので、自動マージは別に設定する。

**出典**:
- [Renovate: Configuration Options](https://docs.renovatebot.com/configuration-options/) (Mend 公式、`minimumReleaseAge` は版ごとの公開からの経過時間、`vulnerabilityAlerts` は repo スコープで既定 `minimumReleaseAge: null`・`prCreation: "immediate"`) ※2026-10-25 確認
- [Dependabot options reference](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference) (GitHub 公式、`cooldown` は version updates のみで security updates には適用されない) ※2026-10-25 確認
- [GitHub Advisory Database](https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/github-advisory-database) (GitHub 公式 docs、unreviewed の advisory では Dependabot alert を作らない) ※2026-12-16に実際にfetch成功
- [pnpm + Renovate で役割を分けて、依存パッケージを守るモノレポ運用](https://zenn.dev/reality_tech/articles/pnpm-renovate-202612) (Zenn / REALITY Tech、Renovate と pnpm の待機期間を同じ長さにすると lockfile 更新が境目で失敗し、Renovate 側を長くした) ※2026-12-03 fetch

**バージョン**: Renovate、Dependabot v2
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. インストールは「待機期間・スクリプトの許可・入手元の制限」で守り、設定をリポジトリに書いて CI でも同じにする

乗っ取られたパッケージは、公開後すぐに取り込まれ、インストール時のスクリプトで認証情報を盗むことが多い。取り込みを遅らせ、スクリプトは許可したものだけを動かす。

| 守り | pnpm 12 | npm 12 |
|---|---|---|
| 待機期間 | `minimumReleaseAge`（分） | `min-release-age`（日） |
| スクリプト | 既定で止まる。`allowBuilds` で許可 | 既定で止まる。`allowScripts` で許可 |
| 未確認のスクリプト | 既定でインストールが失敗 | `strict-allow-scripts=true` で失敗 |
| git や URL からの依存 | 既定で、直接の依存だけ許可（`blockExoticSubdeps`） | 既定で止まる（`allow-git`、`allow-remote`） |

**根拠**:
- pnpm の待機期間は既定で 1 日だが、条件に合う版が無いと新しい版に戻る。自分で値を書くと、戻らずに失敗する
- 設定は `pnpm-workspace.yaml` に書く。pnpm 11 以降は `.npmrc` から認証とレジストリの設定しか読まない。手元のグローバル設定だけにすると、CI と動作が分かれる
- 待機期間の除外は、パッケージ名だけでなく版まで指定する。緊急の修正を入れたら、期間が過ぎた後に消す
- スクリプトを止めても、読み込んだときに動くコードは防げない。テストやビルドのジョブに、公開用や本番用の認証情報を渡さない。公開は専用のジョブで行う（[`ci-cd/github-actions.md`](../ci-cd/github-actions.md) #9）
- 他人のリポジトリは、`install` だけで設定ファイルやレジストリの指定が効く。認証情報の無い、隔離した環境で開く。pnpm では、環境変数の値が外部に送られる不具合もあった（11 系は 11.28.0、10 系は 10.34.10 で修正）
- 侵害された版を入れてしまったら、削除だけで済ませない。その環境から読めた認証情報をすべて失効させ、環境を作り直す
- lockfile のハッシュが一致しても、分かるのは「記録した版と同じ」ことだけ。記録した時点で悪意のある版だったら、一致し続ける。脆弱性の定期検査（#1）を省かない

**コード例**:
```yaml
# pnpm-workspace.yaml
minimumReleaseAge: 10080 # 7 日
minimumReleaseAgeExclude:
  - example-lib@1.2.4 # Good: 緊急の修正の版だけ。2027-01-10 以降に消す
  # Bad: example-lib（今後のすべての版が対象になる）
allowBuilds:
  esbuild: true
  core-js: false
trustPolicy: no-downgrade # 公開元の証明が前の版より弱くなったら失敗させる
```

```bash
# CI。lockfile と違えば失敗する
pnpm install --frozen-lockfile
```

**出典**:
- [Dependency Resolution Settings](https://pnpm.io/settings/dependency-resolution) (pnpm公式、待機期間の既定と厳密な動作、`trustPolicy`) ※2026-12-29 確認
- [Build Settings](https://pnpm.io/settings/build) (pnpm公式、`allowBuilds` と `strictDepBuilds`) ※2026-12-29 確認
- [npm config](https://docs.npmjs.com/cli/v12/using-npm/config/) (npm公式、`min-release-age`、`strict-allow-scripts`) ※2026-12-29 確認
- [npm approve-scripts](https://docs.npmjs.com/cli/v12/commands/npm-approve-scripts) (npm公式、既定で止まること) ※2026-12-29 確認
- [GHSA-288g-9q44-phgg](https://github.com/pnpm/pnpm/security/advisories/GHSA-288g-9q44-phgg) (pnpm公式の勧告) ※2026-12-29 確認
- [NPM Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/NPM_Security_Cheat_Sheet.html) (OWASP、他人のプロジェクトを調べる手順) ※2026-12-29 確認
- [Software Supply Chain Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html) (OWASP、版の固定とハッシュで分かること) ※2026-12-31 確認

**バージョン**: pnpm 11+、npm 12+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. リリースごとに、配布物と対応する SBOM を残し、脆弱性が出たときに影響するリリースを探せるようにする

SBOM は、使っている部品と版の一覧。CycloneDX か SPDX の形式で作る。ビルドに使った lockfile から作り、リリースの版と結び付けて保存する。

**根拠**:
- 新しい脆弱性が出たとき、過去のどのリリースに含まれるかを、ソースを取り出さずに調べられる
- lockfile から作った SBOM には、コンテナの OS のパッケージは入らない。イメージを配るなら、イメージからも作る
- 依存に含まれるだけでは、脆弱性が影響するとは限らない。見つけた後の判断は #1 に従う
- 配布物と SBOM の組を証明したいときは、`actions/attest` で署名付きの記録を作る。private リポジトリでは GitHub Enterprise Cloud が必要

**コード例**:
```yaml
on:
  release:
    types: [published] # Good: 下書きから公開したときも動く

permissions:
  contents: write

jobs:
  sbom:
    runs-on: ubuntu-26.04
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: pnpm/setup@v3
        with: { install: false }
      - run: pnpm install --frozen-lockfile --ignore-scripts
      - run: pnpm sbom --sbom-format cyclonedx --out sbom.cyclonedx.json
      - run: gh release upload "$TAG" sbom.cyclonedx.json
        env:
          GH_TOKEN: ${{ github.token }}
          TAG: ${{ github.event.release.tag_name }}
          # Bad: run の中に ${{ github.event.release.tag_name }} を直接書く（タグ名がコマンドになる）
```

```bash
# 影響するリリースを探す
grype sbom:./sbom.cyclonedx.json --fail-on high
```

**出典**:
- [pnpm sbom](https://pnpm.io/cli/sbom) (pnpm 公式、v11.0.0 で追加。`--sbom-format cyclonedx|spdx`、`--out` は v11.8.0 で追加) ※2026-10-25 確認
- [CycloneDX Specification](https://cyclonedx.org/specification/overview/) (OWASP)
- [actions/attest](https://github.com/actions/attest) (GitHub 公式、`subject-path` と `sbom-path`、必要な permissions、private リポジトリは GitHub Enterprise Cloud が必要) ※2026-10-25 確認

**バージョン**: pnpm 11.8+、CycloneDX、SPDX
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. エディターの拡張機能は、開発者と同じ権限で動くソフトウェアとして審査し、組織では許可リストで制限する

デスクトップ版の VS Code の拡張機能は、エディターと同じ権限で動く。ファイル、環境変数、CLI の認証情報を読める。

**根拠**:
- Workspace Trust は、信頼していないプロジェクトのコードが動くのを防ぐ仕組み。悪意のある拡張機能は止められない
- 有名な拡張機能でも、公開者のアカウントが乗っ取られると、自動更新で配られる。2026 年に Nx Console の改ざん版が自動更新で入り、GitHub の従業員の認証情報が盗まれた
- 更新を止めたままにすると、修正も届かない。許可した版を、確認してから更新する
- 改ざんされた版が入った端末では、拡張機能を消すだけでなく、その端末で使えた認証情報を失効させる

**コード例**:
```jsonc
// 組織で配る VS Code の設定（ポリシーで固定する）
{
  // Good: 許可した公開者と、版を指定した拡張機能だけを入れられる
  "extensions.allowed": {
    "microsoft": true,
    "dbaeumer.vscode-eslint": ["3.0.10"]
  }
  // Bad: 許可リストを作らず、個人の判断に任せる
}
```

**出典**:
- [Extension runtime security](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security) (VS Code公式、拡張機能の権限) ※2026-12-29 確認
- [Manage extensions in enterprise environments](https://code.visualstudio.com/docs/enterprise/extensions) (VS Code公式、`extensions.allowed`) ※2026-12-29 確認
- [Workspace Trust](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust) (VS Code公式、悪意のある拡張機能は防げない) ※2026-12-29 確認
- [Update on the May 2026 GitHub security incident](https://github.blog/security/update-on-the-may-2026-github-security-incident/) (GitHub公式、改ざんされた拡張機能の自動更新と再発防止策) ※2026-12-11 確認

**バージョン**: VS Code 1.96+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. 外部のスクリプトは、減らす・自分のサイトから配る・SRI で固定する、の順で対策する

`<script src>` で読む外部のファイルは、npm の監査の対象にならない。配信元が乗っ取られると、すぐに全利用者へ届く。

1. 使っていないもの、今のブラウザに不要な polyfill を消す
2. npm から入れるか、確認したファイルを自分のサイトから配る
3. 残すものは、版を固定した URL と `integrity` で内容を固定する
4. 内容が変わり続けるタグは固定できない。決済や認証のページには入れない。別のオリジンの iframe に分けることも考える

**根拠**:
- SRI は、届いた内容のハッシュが違えば実行を止める。別のオリジンから読むときは、`crossorigin` と、配信元の CORS の許可が要る
- CSP は読み込み元を絞るが、許可した配信元の中身が変わることは防げない。両方を使う（`csp.md` #1）
- SRI で確かめるのは、そのファイルだけ。そこから読み込まれるスクリプトには効かない
- 更新でハッシュが合わなくなったら、`integrity` を外さず、内容を確認してから新しいハッシュに変える
- 一覧には、用途、担当者、読み込むページ、消す条件を書き、定期的に見直す

**コード例**:
```html
<!-- Good: 版を固定した URL と、確認した内容のハッシュ -->
<script
  src="https://cdn.example.com/lib/1.4.2/lib.min.js"
  integrity="sha384-{確認したファイルから計算した値}"
  crossorigin="anonymous"
></script>

<!-- Bad: 配信元で中身が変わっても気づけない -->
<script src="https://cdn.example.com/lib/latest/lib.min.js"></script>
```

```bash
openssl dgst -sha384 -binary lib.min.js | openssl base64 -A
```

**出典**:
- [Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity) (MDN) ※2026-12-29 確認
- [Third Party JavaScript Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Javascript_Management_Cheat_Sheet.html) (OWASP) ※2026-12-29 確認
- [信頼したドメインから配られたマルウェア。Optimizely侵害で見直す外部スクリプトの守り方](https://zenn.dev/rudy_candy/articles/optimizely-third-party-js-defense) (Zenn、動的なベンダータグには SRI が使えず、`connect-src` + レポートで検知する使い分け) ※2026-11-18 fetch

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. Next.js のセキュリティ更新は、毎月の事前告知で作業日を確保し、公開当日に影響条件と修正版を確かめて適用する

Next.js は、月に一度のセキュリティリリースを事前に知らせている。緊急のものは、その枠の外でも出る。

1. 公式ブログの告知を見て、公開日に作業できる人と検証環境を用意する
2. 修正が最新のマイナー版にだけ入る場合があるので、マイナー更新を先に済ませる
3. 公開当日に、影響する版・条件・回避策・修正版を読み直す。件数や深刻度は、予告から変わることがある
4. 同じメジャー版の修正版へ上げ、テストして配信する
5. 配信した版を確かめる

**根拠**:
- `npm audit` や、Next.js 16.4 以降の脆弱性の通知は、データベースに載るまで出ない。公開直後の「0 件」は、影響が無いことの根拠にならない
- WAF の規則は、更新の代わりにならない。Vercel も、確実には防げないと説明している
- `next@latest` を指定すると、メジャー版まで上がることがある。修正版の番号を指定する
- 更新で直るのは Next.js の問題だけ。アプリの入力の検証や認可は、別に直す

**コード例**:
```bash
# Good: 公式の発表にある、同じメジャー版の修正版を指定する
pnpm add next@<修正版>
pnpm why next # 古い版が残っていないか

# Bad: 今日の監査が 0 件だから、更新を見送る
```

**出典**:
- [Next.js Security Release and Our Next Patch Release](https://nextjs.org/blog/next-security-release-program) (Next.js 公式ブログ、初回の月次リリースを 7/20 から 7/21 に変更した追記) ※2026-10-25 確認
- [December 2026 Security Release](https://nextjs.org/blog/december-2026-security-release) (Next.js 公式ブログ、v16.5.2 / v15.5.31 で High 5・Medium 3 件を修正。予告に数えた Proxy バイパス 2 件は脆弱性から外した) ※2026-12-16に実際にfetch成功
- [Next.js May 2026 security release](https://vercel.com/changelog/next-js-may-2026-security-release) (Vercel 公式 changelog、13 件のアドバイザリ・修正版 15.5.18 / 16.2.6、パッチ適用だけが完全な緩和策) ※2026-10-25 確認
- [【30分点検】Next.jsの脆弱性8件、自分のアプリは関係ある？ 12月の更新で確かめる5つの手順](https://qiita.com/bpr_prot/items/97c0a893ecdcfce2a88a) (Qiita bpr_prot、12-15 リリースの 3 日後に `npm audit`・16.4 の通知・`next upgrade --agent` が修正版を案内しなかった実測) ※2026-12-19に実際にfetch成功

**バージョン**: Next.js 15、16（サポート中の版）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 8. 外部のエージェントスキルは、置く前に全ファイルを審査し、コミットを固定して取り込む

スキルは、エージェントの権限で手順やスクリプトを動かす。文書ではなく、ソフトウェアとして扱う。MCP サーバーの審査は [`ai-agent/claude-code.md`](../ai-agent/claude-code.md) #16 を参照。

**根拠**:
- `SKILL.md` に `` !`コマンド` `` があると、Claude が内容を読む前にコマンドが動く。`.claude/skills` に置いてから確認するのでは遅い
- `SKILL.md` だけでなく、スクリプト、画像などの資料、同梱された `node_modules`、シンボリックリンクの先も見る。見えない文字や、エンコードされた文字列で指示を隠す手口がある
- `allowed-tools` は、確認なしで使える道具を増やす。目的に合わない広い許可が無いかを見る
- 掲載サイトの順位や監査の表示は、今の中身の安全を保証しない。公開後に悪意のあるコードが足された例がある
- スキルが実行時に取りに行く文書やスクリプトは、スキルを固定しても変わりうる。確認したものを同梱するか、取得先を絞る

**コード例**:
```bash
# Good: 隔離した場所に取り出し、確認したコミットだけを、リポジトリに入れてレビューする
git clone --no-checkout https://github.com/example/skills review
git -C review checkout --detach <確認するコミットの SHA>
git -C review ls-tree -r HEAD -- pdf-report # 120000 はシンボリックリンク
grep -rnE '!`|allowed-tools|curl|base64' review/pdf-report

# Bad: ブランチの最新を、読み込まれる場所に直接置く
# git clone --branch main https://github.com/example/skills .claude/skills
```

読み込み時のコマンドを使わないなら、設定で止める。同梱スクリプトの実行までは止まらない。
```json
{ "disableSkillShellExecution": true }
```

**出典**:
- [AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) (OWASP、外部のスキルの審査と固定) ※2026-12-29 確認
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) (Claude Code公式、読み込み時のコマンドと `allowed-tools`) ※2026-12-29 確認
- [監査を全部通ったスキルがマルウェアだった——skills.sh「SkillRoulette」と、エージェントのサプライチェーン](https://qiita.com/mii2026/items/3e690b2819e9ea280584) (Qiita mii2026、公開後の差し替えと監査表示の限界。AIR・JFrog の開示の紹介で、開示の原文は未取得) ※2026-12-26に実際にfetch成功

**バージョン**: Agent Skills
**確信度**: 高
**最終更新**: 2026-12-29

---

### 9. 開発サーバーは自分の端末だけで待ち受け、実機で確認するときだけ公開する

開発サーバーは、認証なしでソースコードを配る。Vite の既定は `localhost` だが、`next dev` の既定は `0.0.0.0` で、同じネットワークの端末から開ける。

**根拠**:
- 開発サーバーに脆弱性があると、公開しているだけで被害につながる。Vite では、ネットワークに公開した開発サーバーで、外から任意のコードを実行できる問題が修正された（CVE-2026-140097）
- HTTPS にしても、つないでくる相手は制限されない
- Vite の `server.allowedHosts: true` は、悪意のあるサイトから開発サーバーを読まれる攻撃（DNS リバインディング）を許す。必要なホスト名だけを書く
- 待ち受けを絞っても、更新は省かない

**コード例**:
```json
{
  "scripts": {
    "dev": "next dev -H 127.0.0.1",
    "dev:lan": "next dev -H 0.0.0.0"
  }
}
```

```ts
// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    // Good: host は書かず、使うホスト名だけを許可する
    allowedHosts: ['preview.example.com'],
    // Bad: host: true, allowedHosts: true
  },
});
```

**出典**:
- [Next.js CLI](https://nextjs.org/docs/app/api-reference/cli/next) (Next.js公式、`-H` の既定) ※2026-12-29 確認
- [Server Options](https://vite.dev/config/server-options) (Vite公式、`server.host` と `server.allowedHosts`) ※2026-12-29 確認
- [GHSA-p4f5-76q4-ffq7](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7) (Vite公式の勧告) ※2026-12-29 確認

**バージョン**: Next.js、Vite（修正版は 6.4.6 / 7.3.8 / 8.1.7 / 8.2.5 / 8.3.7 以降）
**確信度**: 高
**最終更新**: 2026-12-29

---
