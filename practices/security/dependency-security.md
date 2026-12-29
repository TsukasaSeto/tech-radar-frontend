# 依存セキュリティのベストプラクティス

> **役割分担**: このファイルは **脆弱性スキャン / supply chain attack 対策 / 更新ポリシー（Renovate / Dependabot の自動マージ範囲と緊急アップデート） / SBOM** を扱う。
> **lockfile 戦略 / packageManager 固定 / range 指定とメジャー更新の進め方**は [`dx/dependency-management.md`](../dx/dependency-management.md) を参照。
> 「正しく固定する」は dx 側、「壊れた依存を検知・封じ込める」は security 側 という分担。

npm エコシステムは supply chain attack の最大の標的。lockfile・脆弱性監査・自動更新・SBOM の 4 点セットで運用する。

## ルール

### 1. `npm audit` / `pnpm audit` を CI に組み込み、高深刻度を fail させる

PR / main ブランチへの push 時に `audit` を実行し、`high` 以上の脆弱性があればビルドを失敗させる。
新規依存追加時に脆弱性が紛れ込むのを CI でブロックする。

**根拠**:
- 既知の脆弱性は CVE データベースに記録され、npm registry の audit API で照会できる
- `high` / `critical` レベルは即時対応が必要。`moderate` / `low` は別途トリアージ
- CI でブロックすると「気づかないまま脆弱性のあるバージョンをリリース」を防げる
- ただし audit は false positive も多い。`audit-ci` / `audit-resolver` で例外管理する
- 更新しても消えない推移的依存の検出は、先に `pnpm why <pkg>` で経路を見て、親が依存を完全固定している（例: `next@15.5.28` の `"postcss": "8.4.31"`）のか、修正版が親の許す範囲外の別メジャーにしかないのかを切り分ける。対処は「同じメジャー内で更新 → 残りは親子指定（`"next>postcss"`）などスコープを絞った `overrides` → それでも無理なら親のメジャー更新」の順にし、`overrides` には外す条件を決めておく、という運用が報告されている（`overrides` の負債管理は `dx/dependency-management.md` #5）
- プロジェクトの監査では、パッケージマネージャ自身が同梱する依存は対象にならない。node-tar の CVE-2026-140238（`tar` 8.0.0 未満。細工したパッケージの展開で別のファイルを上書きしうる）では、npm 12.2.3 も 7 系の `tar` に依存していると報告され、npm の公開ソースの `package.json` でも `^7.5.22` だった。プロジェクトの `npm ls tar` に加えて `npm ls tar --prefix "$(npm root -g)/npm"` で npm 側の版も確認し、npm の更新を追う。`tar` 8 はコールバックや Node.js ストリームの API を廃止しているので、`overrides` で一律に 8 系へ上げず、7 系の API を使う依存が壊れないか確かめる（advisory 本文は取得できず、影響範囲は記事の報告による）
- Node.js 本体の脆弱性もプロジェクトの依存の監査には出ないので、Node.js のセキュリティリリースを別に追い、ランタイムを更新する。Brotli デコーダの CVE-2026-111497（high、22.x / 24.x / 26.x）は、攻撃者が渡した Brotli データを展開するとメモリ破壊や RCE につながりうる（公式）。組み込みの `fetch` は応答を自動で展開するため、ユーザーが指定した URL へサーバーから送る webhook などが入口になる。`accept-encoding: identity` を付けても、本文を読まなくても展開は始まる（記事の検証。Node.js 22.24.0 でも `fetch` が展開処理を作ることを確認した）。マネージドランタイムの更新を待つ間だけ、その送信処理を自動展開しない undici の `request()` に替え、更新後に `fetch` へ戻す、というつなぎの対処が報告されている

**CI 設定例**:
```yaml
# .github/workflows/security.yml
name: Security Audit
on:
  pull_request:
  schedule:
    - cron: '0 0 * * *'  # 毎日 0:00 UTC に main ブランチを再監査

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      # pnpm 11 以降は pnpm/setup。版は package.json の packageManager から読む
      # サードパーティ action は実運用では SHA でピン留めする（practices/ci-cd/github-actions.md #9）
      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      - uses: pnpm/setup@v3
        with: { node-version-file: false, cache: true, install: false }   # Node は setup-node に任せ、install は次で明示する
      - run: pnpm install --frozen-lockfile

      # high 以上で fail
      - name: Audit production dependencies
        run: pnpm audit --prod --audit-level=high

      # dev 含めての監査も別ジョブで（warning のみ）
      - name: Audit all dependencies (warn only)
        run: pnpm audit --audit-level=moderate || true
```

**例外管理（false positive・修正不能な脆弱性）**:
```json
// audit-ci.json
{
  "high": true,
  "critical": true,
  "allowlist": [
    "GHSA-xxxx-yyyy-zzzz"
  ],
  "report-type": "summary"
}
```

```bash
# audit-ci を実行
npx audit-ci --config audit-ci.json
```

**運用ルール**:
- allowlist に追加するときは **理由・対応期限を必ずコメント**
- `pnpm audit --json` で JSON 出力し Datadog / Slack に通知してダッシュボード化
- 毎週 audit log をレビューする slot を sprint に組み込む

**`npm audit` の出力解釈**:
| 深刻度 | 対応 |
|---|---|
| **Critical** | 即時対応（24h 以内）。例: RCE、認証バイパス |
| **High** | 当該 sprint で対応 |
| **Moderate** | 次の sprint で対応 |
| **Low** | バージョン上げのタイミングで吸収 |

**深刻度だけでは優先度が決まらない場合の補助スコア**:
CVSS 深刻度だけで判断すると、年間約2万件が High/Critical 相当になり優先順位付けとして機能しない。実際に悪用される CVE は全体の約6%に留まるため、「悪用の事実（KEV: 既知悪用カタログ）」と「悪用の予測（EPSS: 悪用確率スコア）」を重く重み付けした補助スコアで絞り込む:
```python
def priority_score(epss: float, kev: bool, cvss: float, exposed: bool) -> float:
    return 0.35 * epss + 0.30 * kev + 0.20 * (cvss / 10) + 0.15 * exposed
```
KEV・Exposure（外部露出の有無）は 1/0 のブール、CVSS は 0〜1 に正規化して合成する。

**`npm audit fix --force` を無条件に使わない**:
`--force` は semver の保護を外すオプションであり、脆弱性を安全に直す魔法のコマンドではない。メジャーバージョンを跨いだ破壊的更新や、無関係な上位パッケージ（フレームワーク・ビルドツール）の大規模変更を許可してしまう。CI で fail した場合は `--force` に飛びつく前に、次の順で検証する:

```bash
# 1. 影響範囲をブランチで隔離
git checkout -b fix/audit-vulnerability

# 2. 依存経路を確認（本番依存か dev 依存か、どこから来ているか）
npm explain <package-name>

# 3. まず --force なしで dry-run
npm audit fix --dry-run --json

# 4. 問題なければ --force なしで適用し、diff を必ず確認
npm audit fix
git diff package-lock.json

# 5. lint / typecheck / test / build が通ることを確認してから、
#    それでも直らない場合にのみ overrides や --force を検討する
```

**根拠**:
- `--force` はメジャーバージョンジャンプ・peer dependency 競合・Node/npm バージョン要件違反を許可してしまう
- 「0 vulnerabilities」という出力は「安全」を意味しない。修正パッチが存在しない脆弱性は audit fix では解決できない
- 深刻度だけで対応可否を判断せず、本番依存か dev 依存か・実際に到達可能なコードパスか・修正版が存在するかを確認してから動く
- CI 未整備の個人開発・小規模チームでは、`cve-lite-cli` のようなローカル完結型ツールで `npm audit` 相当のスキャン＋EPSS/CVSS優先度付け＋修正コマンド提示をワンショットで得られる。CI 導入前の入口としても有効
- CVSS・EPSS・KEV は別の問いに答える: 一次資料（FIRST・CISA）を確かめた記事によれば、FIRST の CVSS v4.0 FAQ は CVSS-B の基本値を「リスクではなく、単独でパッチの優先付けに使うべきではない」としている。EPSS は今後 30 日間に悪用活動が観測される確率（予測）、KEV は悪用が確認された記録で、KEV に載ったものは EPSS の値にかかわらず先に扱う。同記事の公開データでの試算では、2026 年 10 月公開の CVE 17,047 件のうち CVSS Critical は 1,617 件、KEV 掲載 24 件と KEV 外で EPSS 0.10 以上の 8 件を合わせた先に見る対象は 32 件だった（EPSS・KEV は日々変わる）
- スコアで絞ったあとは自分のアプリで「その機能を使っているか → 使っていなくても外から認証なしで届くか → advisory の発火条件を満たすか」の順に確かめる。Rails の例では、Action Cable を使っていなくても `rails/all` のままだと `/cable` が production に存在し、高・重大 32 件のうち「すぐ当てる」6 件の半分がそこから届いたと報告されている。「使っていない」だけで後回しにしない

**出典**:
- [npm audit](https://docs.npmjs.com/cli/v10/commands/npm-audit) (npm Docs)
- [pnpm audit](https://pnpm.io/cli/audit) (pnpm Docs)
- [audit-ci](https://github.com/IBM/audit-ci) (IBM)
- [OWASP: Vulnerable and Outdated Components](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/) (OWASP Top 10 A06)
- [npm auditで脆弱性が出たとき、すぐ`--force`してはいけない理由](https://zenn.dev/zzzzzzz/articles/02c21ea0a1e677) (Zenn、`--force` の破壊的変更リスクと `npm explain` → `--dry-run` → テストの安全な修復手順) ※2026-07-11 fetch

**出典引用**:
> "しかし、--forceは「強力な修復コマンド」ではありません。互換性を守るための制限を外し、破壊的変更を含むアップデートを許可するオプションです。"
> ([npm auditで脆弱性が出たとき、すぐ`--force`してはいけない理由](https://zenn.dev/zzzzzzz/articles/02c21ea0a1e677), セクション 冒頭) ※2026-07-11に実際にfetch成功

> "CVSS単独では年間約2万件がHigh/Critical扱いになり、優先度付けが機能しない"
> ([KEV 30%・EPSS 35%――脆弱性優先度付けスコアの重み設計と、その理由](https://zenn.dev/lumen/articles/vuln-priority-weights-kev-epss), セクション "材料となる4つのシグナル - CVSS") ※2026-08-18に実際にfetch成功

**出典（追加）**:
- [KEV 30%・EPSS 35%――脆弱性優先度付けスコアの重み設計と、その理由](https://zenn.dev/lumen/articles/vuln-priority-weights-kev-epss) (Zenn、KEV/EPSS を重み付けした優先度スコアの計算式) ※2026-08-18 fetch
- [cve-lite-cliを利用してローカルで完結するフロントエンドの脆弱性管理](https://qiita.com/t_o_d/items/cd1dfcec670345495d2b) (Qiita、CI不要のローカル完結スキャン＋EPSS優先度付け＋コピペ修正コマンド) ※2026-09-19 fetch
- [pnpm/setup](https://github.com/pnpm/setup) (pnpm 公式、`pnpm/setup@v3` は pnpm 11 以降向け、`install: false`) ※2026-10-25 確認
- [アップデートで消えない推移的依存の脆弱性を、pnpm overrides で壊さずに潰す](https://zenn.dev/devoctane/articles/pnpm-audit-zero-transitive-overrides-nextjs) (Zenn devoctane、`pnpm why` で親の完全固定を特定し、更新 → スコープ付き overrides → メジャー更新の順で audit 0 件にした事例) ※2026-11-26 fetch
  > "直す順番は「同じメジャーで更新 → 残りは overrides → それでも無理ならメジャー更新」"
  > (セクション 冒頭)
- [CVSS だけで優先度を決めない ― EPSS と KEV の意味を確かめ、公開データで件数を試算する](https://zenn.dev/reccedied/articles/cvss-epss-kev-prioritization) (Zenn reccedied、FIRST の CVSS v4.0 FAQ・EPSS FAQ と CISA KEV を一次資料で確認し、2026 年 10 月公開の CVE で件数を試算) ※2026-12-18 fetch
  > "CVSS-B Base scores are not risk, and should not be used alone for patch prioritization"
  > (セクション "1.2 「CVSS-B の点数は、リスクではない」")
- [脆弱性 トリアージ 判断基準を3つの問いに：1年前の rails new の高・重大32件で、すぐ当てるのは6件](https://zenn.dev/parsetree/articles/rails-vuln-triage-three-questions) (Zenn Parsetree Tech Blog、使っているか・外から届くか・発火条件の 3 問でのトリアージと、未使用の `/cable` が届いていた実測) ※2026-12-18 fetch
  > "悪用が確認された物は先に当て、残りを3つの問いで分けます。"
  > (セクション "KEV・EPSS・SSVC とどう組み合わせるか")
- [なぜ node-tar で package.json が書き換わるのか(CVE-2026-140238)](https://zenn.dev/ikushimayujiro/articles/node-tar-pax-newline-split) (Zenn ikushimayujiro、PAX 拡張ヘッダーの誤読の仕組みと npm が同梱する版) ※2026-12-21に実際にfetch成功
  > "2026-12-10 時点では、npm 11.21.3 と 12.2.3 が tar@7.5.22 を同梱していました。"
  > (セクション "この脆弱性で起きうること")
- [node-tar CHANGELOG](https://github.com/isaacs/node-tar/blob/main/CHANGELOG.md) (node-tar 公式、8.0 の破壊的変更) ※2026-12-21に実際にfetch成功
  > "Remove callbacks and Node.js streams."
  > (セクション "Breaking changes")
- [Node.js October 2026 Security Releases](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases) (Node.js 公式、CVE-2026-111497 の影響範囲。本文は nodejs/nodejs.org の raw から取得) ※2026-12-22に実際にfetch成功
  > "An attacker who can supply Brotli data that an application decompresses with `node:zlib` can corrupt process memory"
- [Node.jsのBrotliの脆弱性に、ランタイムの更新を待たずに対策した](https://zenn.dev/onthebakery/articles/b7d24e9f1c6a38) (Zenn on the bakery、`fetch` の自動展開の検証と `request()` への一時的な差し替え、やめる条件・戻す条件の決め方) ※2026-12-22に実際にfetch成功
  > "ただ、これはあくまでお願いなので、送り先のサーバーに悪意があれば、無視してbrで返せます。"
  > (セクション "accept-encoding: identityでは防げない")

**バージョン**: npm 8+, pnpm 8+（CI 例は pnpm 11+ / Node.js 24）
**確信度**: 高
**最終更新**: 2026-12-22

---

### 2. Renovate / Dependabot で自動 PR、定期マージサイクルを確立する

依存更新は人手で追わず Renovate または Dependabot の自動 PR で行う。
通常の更新は「更新タイプ × 本番依存か開発依存か」で自動マージの範囲を決め、公開から一定期間たった版だけを取り込む。セキュリティ修正はスケジュールと待機期間の外で即時に PR を出す。更新ポリシー（何を自動マージするか）の正本はこのルールで、`practices/dx/dependency-management.md` #2 は range 指定とメジャー更新の進め方を扱う。

| 更新タイプ | 対象 | ポリシー |
|---|---|---|
| patch | 本番依存・開発依存 | 公開から 7 日たった版を、CI green なら自動マージ |
| minor | 開発依存 | 同上 |
| minor | 本番依存 | PR を作り、人がレビューしてマージ |
| major | すべて | 手動マージ必須。CHANGELOG / Migration Guide を確認する（下記「メジャー更新のリスクと対応」） |
| security | すべて | 待機期間・スケジュールの対象外で即時 PR。CI green を確認して当日中にマージ |

- Renovate の `minimumReleaseAge` / Dependabot の `cooldown` は、パッケージの公開時刻からの経過時間で判定する。PR を作ってからの待機ではないので、公開から日数がたった版はすぐに自動マージされる。人のレビュー機会が要る更新には `automerge` を付けない
- 待機日数は pnpm の `minimumReleaseAge`（#4・#11）より長くする。Renovate 側が短いと、PR の依存解決が pnpm の待機期間に引っかかって失敗する。同じ長さでも境目で失敗すると報告されている（Renovate が待つのは更新対象のパッケージだけだが、pnpm は lockfile に入る全バージョンを検査するため、少し遅れて公開された関連パッケージが待機期間内に残る）。待機期間内の緊急のセキュリティ修正版は、#4 の手順で期限付きの `minimumReleaseAgeExclude` に追加して取り込む

**根拠**:
- 依存更新を後回しにすると複数バージョンの差分が積み重なり、メジャーアップグレードが地獄になる
- 自動 PR があれば「次やればいい」を防ぎ、コミット履歴で更新可否を判断できる
- Renovate は npm 以外（GitHub Actions・Docker・Terraform）も統合管理できる
- Dependabot は GitHub 公式、設定がシンプル。Renovate は柔軟だが設定が複雑
- バージョン更新 PR は `groups` でエコシステムごとに1本へまとめ、`interval` を `daily` から `monthly` に落とすとレビュー負荷を大きく下げられる。ただしこれは version-update（バージョン追従）の頻度であり、セキュリティ修正 PR は脆弱性の公開と同時に独立してトリガーされるため、この間隔設定では遅延しない
- セキュリティ修正 PR が「脆弱性の公開と同時」に出るのは GitHub Advisory Database に reviewed 状態で掲載されて以降の話で、メンテナの公表からその掲載までにはラグがある（Next.js の 2026-10-14 公表分が 10-20 時点でも未掲載、2026-08 以降の掲載中央値は 7〜14 日）ため、公表を知ったら GHSA ID で `github.com/advisories/<GHSA ID>` を自分で引き、404 なら Dependabot alert / PR は出ない前提で手動パッチ適用を検討する。同じラグは `npm audit` にも出る: リポジトリで公表済みの Vite の Critical アドバイザリ（GHSA-p4f5-76q4-ffq7）が、グローバル Advisory DB への照会で 404 だった日に、プライベート・公開どちらのレジストリに対する `npm audit --json` にも出なかったと報告されている。`npm audit` の結果は「その時点で監査サービスが把握している脆弱性」であり、出なかったことを対応不要の根拠にしない
- このラグは設定では埋まらない。公式 docs は unreviewed の advisory（NVD から自動取り込みされたもの）について Dependabot alert を作らないと明記しており、レビュー前の advisory をアラートにする設定も webhook もないと報告されている（Vite の Critical GHSA-p4f5-76q4-ffq7 は 11/10 公表・12/1 アラート化）。重要な依存は SBOM から上流リポジトリを特定し、`GET /repos/{owner}/{repo}/security-advisories` でリポジトリ公表分を定期取得して reviewed 前の advisory を拾う
- Dependabot は定期スキャンせず、新規 advisory 追加時と依存グラフ変更時にだけ走る。alert が出ても security updates 無効・lockfile 非管理・既存 PR・PR 上限・advisory に fixed version なし、のいずれかで PR が作られないことがある
- 当面採用しない更新（例: `@types/node` の次期メジャー、`next` の semver-major）は `ignore` に入れて閉じた PR が再作成されるのを防ぎ、**無視理由と追跡 Issue をコメントで残して**設定の形骸化を避ける。`groups` を `dependency-type: production` / `development` の2つにするとレビュー対象を最大2本に抑えられる
- Renovate は GitHub 以外に GitLab / Bitbucket / Azure DevOps など複数プラットフォームに対応し、90 以上のパッケージマネージャーをサポートする。マルチプラットフォーム運用や npm 以外のエコシステムを広く自動更新したい場合は Renovate が優位、GitHub 単体で追加セットアップなしに始めたい場合は Dependabot が優位という判断軸になる

**Renovate 設定例**（推奨）:
```json5
// renovate.json5（コメントを書くので JSON5 形式）
{
  $schema: "https://docs.renovatebot.com/renovate-schema.json",
  extends: ["config:recommended", ":semanticCommits"],
  schedule: ["before 9am on monday"],
  timezone: "Asia/Tokyo",
  labels: ["dependencies"],
  rangeStrategy: "bump",
  // 公開から 8 日たった版だけを PR の対象にする（pnpm の minimumReleaseAge: 10080 = 7 日より長くし、
  // 遅れて公開された関連パッケージが pnpm の待機期間に残って lockfile 更新が失敗するのを避ける）
  minimumReleaseAge: "8 days",

  packageRules: [
    {
      // 開発依存の patch / minor は 1 PR にまとめて自動マージ
      matchDepTypes: ["devDependencies"],
      matchUpdateTypes: ["patch", "minor"],
      groupName: "devDependencies (non-major)",
      automerge: true,
    },
    {
      // 本番依存は patch だけ自動マージ。minor は automerge を付けず人がレビューする
      matchDepTypes: ["dependencies"],
      matchUpdateTypes: ["patch"],
      groupName: "dependencies (patch)",
      automerge: true,
    },
    {
      matchUpdateTypes: ["major"],
      automerge: false,
      addLabels: ["breaking-change"],
    },
    {
      matchPackageNames: ["next", "react", "react-dom", "typescript"],
      matchUpdateTypes: ["major"],
      addLabels: ["framework-update"],
      reviewers: ["team:frontend-leads"],
    },
    {
      matchPackageNames: ["typescript"],
      rangeStrategy: "pin",
    },
  ],

  // リポジトリ単位の設定なので packageRules の中ではなくトップレベルに置く。
  // 既定で minimumReleaseAge: null・prCreation: "immediate" のため、待機期間を待たずに PR が出る
  vulnerabilityAlerts: {
    enabled: true,
    labels: ["security"],
    schedule: ["at any time"],
  },
}
```

**Dependabot 設定例**:
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      time: "09:00"
      timezone: "Asia/Tokyo"
    # 公開から 7 日たった版だけを対象にする。security updates には適用されない
    cooldown:
      default-days: 7
    open-pull-requests-limit: 10
    groups:
      dev-dependencies:
        dependency-type: "development"
        update-types: ["patch", "minor"]
    labels: ["dependencies"]
    ignore:
      # 理由: 次のメジャーへの移行は追跡 Issue で計画中のため、version update の PR を止める
      - dependency-name: "next"
        update-types: ["version-update:semver-major"]

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule: { interval: "monthly" }
```

**自動マージの安全策**:
- CI（typecheck・test・build）がすべて通った場合のみ自動マージ
- `@types/*` パッケージは自動マージ OK
- `lockfile maintenance` も自動マージ OK
- 本体依存（next / react / typescript）の major は手動

**メジャー更新のリスクと対応**:
1. CHANGELOG / Migration Guide を読む
2. preview deploy で動作確認
3. Visual Regression Test の差分を確認
4. 段階導入（feature flag・1 ルートだけ先行）

**判断軸（自動マージしてよいパッケージ）**:
- TypeScript 型ファイル（`@types/*`）
- Lint / Format ツール（patch / minor）
- 開発専用ツール（vitest / playwright の patch / minor）
- 確実な breaking change なしのライブラリ（patch のみ）

**出典**:
- [Renovate Docs](https://docs.renovatebot.com/) (Mend)
- [Renovate: Configuration Options](https://docs.renovatebot.com/configuration-options/) (Mend 公式、`minimumReleaseAge` は版ごとの公開からの経過時間、`vulnerabilityAlerts` は repo スコープで既定 `minimumReleaseAge: null`・`prCreation: "immediate"`) ※2026-10-25 確認
- [Dependabot Docs](https://docs.github.com/en/code-security/dependabot) (GitHub)
- [Dependabot options reference](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference) (GitHub 公式、`cooldown` は version updates のみで security updates には適用されない) ※2026-10-25 確認
- [Snyk: Automated dependency updates](https://snyk.io/blog/automate-fixes-with-snyks-prs/) (Snyk)
- [Tame Dependabot: Group your updates, slow the cadence, keep security fast](https://github.blog/security/supply-chain-security/tame-dependabot-group-your-updates-slow-the-cadence-keep-security-fast/) (GitHub Blog 公式、`groups` によるエコシステム単位のPR集約と`interval: monthly`化、セキュリティPRが独立トリガーである点) ※2026-07-29に実際にfetch成功
- [Dependabot の PR を形骸化させないための設定](https://zenn.dev/shebang/articles/dependabot-prs) (Zenn shebang、`ignore` の理由記録と production/development の `groups` 分割) ※2026-10-12 fetch
- [ライブラリ最新化、Dependabot vs Renovate：自動化の最適解を比較](https://zenn.dev/fd_ai_teacher/articles/tech-20260804154450-1) (Zenn、Renovate のマルチプラットフォーム対応・90+パッケージマネージャー対応という選定軸の追加根拠) ※2026-08-05に実際にfetch成功
- [Next.js の脆弱性に Dependabot が反応しなかったので、GitHub Advisory Database までの流れを追った](https://zenn.dev/rakko_inc/articles/dependabot-cve-to-pr-flow) (Zenn、公表→Advisory DB 掲載のラグと alert/PR が出ない条件、GHSA ID での手動確認) ※2026-10-21 fetch
- [Critical脆弱性があるのにnpm auditには出なかった](https://zenn.dev/billysama/articles/d73b80972c9d67) (Zenn、公表済みアドバイザリが Advisory DB 未掲載の間は `npm audit` にも出なかった実測) ※2026-11-16に実際にfetch成功
  > 「11月12日に同じGHSA IDをGitHubのグローバルAdvisory DatabaseのAPIで照会したところ、応答は404でした。」

- [pnpm + Renovate で役割を分けて、依存パッケージを守るモノレポ運用](https://zenn.dev/reality_tech/articles/pnpm-renovate-202612) (Zenn / REALITY Tech、Renovate と pnpm の待機期間を同じ長さにすると lockfile 更新が境目で失敗し、Renovate 側を長くした) ※2026-12-03 fetch
- [GitHub Advisory Database](https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/github-advisory-database) (GitHub 公式 docs、unreviewed の advisory では Dependabot alert を作らない) ※2026-12-16に実際にfetch成功
  > "Dependabot doesn't create Dependabot alerts for unreviewed advisories as this type of advisory isn't checked for validity or completion."
  > (セクション "Unreviewed vulnerability advisories")
- [ご存知ですか？Dependabotのアラートが来るまでにAdvisoryが公開されてから１ヶ月以上かかることがあることを](https://zenn.dev/nishino_hiroki/articles/c4f1635136cda5) (Zenn、Vite の Critical が公表から約 3 週間後にアラート化、レビュー前 advisory を API で集める手順) ※2026-12-16に実際にfetch成功
  > "Dependabotのアラートになるのは、reviewedのAdvisoryだけです。"
  > (セクション "2種類のAdvisory")
  > 「Renovate が待つのは、更新しようとしているパッケージそのものです。一方、pnpm は lockfile に入るすべてのバージョンを検査します。」
> "Dependabot security updates are raised as soon as a vulnerability with a fix is disclosed, independent of your schedule"
> ([Tame Dependabot: Group your updates, slow the cadence, keep security fast](https://github.blog/security/supply-chain-security/tame-dependabot-group-your-updates-slow-the-cadence-keep-security-fast/), セクション "Security Prioritization") ※2026-07-29に実際にfetch成功

**バージョン**: Renovate v37+, Dependabot v2
**確信度**: 高
**最終更新**: 2026-12-16

---

### 3. lockfile を必ずコミットし、`--frozen-lockfile` で再現性を担保する

`package-lock.json` / `pnpm-lock.yaml` / `yarn.lock` をリポジトリに含め、CI では `npm ci` / `pnpm install --frozen-lockfile` で lockfile との完全一致を強制する。
ここではセキュリティ上の意味だけを補足する。lockfile のコミット・`packageManager` による CLI の固定・CI 設定の具体例は `practices/dx/dependency-management.md` #1 を参照。

**根拠**:
- lockfile は解決済みの版と integrity hash を固定する。CI で lockfile との一致を強制すれば、CI 上で依存が再解決されて未検証の版が入ることはない
- supply chain attack（典型例: dependency confusion）への耐性も lockfile で部分的に得られる。攻撃者が同名のパッケージを高バージョンで publish しても、lockfile が既存の版と hash を固定していれば拾わない。新規追加・更新のときは効かないので、#4 の scope ごとのレジストリ指定と組み合わせる
- hash の一致で分かるのは「記録した版と同じものが入った」ことだけで、その版が安全かどうかは分からない。lockfile に入れた時点で汚染されていれば hash は一致し続けるので、入れる前のレビューと、入れた後の監視（#1）を省かない（OWASP）
- lockfile の diff はレビュー対象にする。`resolved` の URL がレジストリ外を指していないか、意図しない依存が増えていないかを確認する（npm / yarn の lockfile は #4 の lockfile-lint で機械的に検査できる）
- パッケージマネージャ本体も依存の一部として版を固定する。pnpm 11 は `packageManager`（または `devEngines.packageManager`）に書いた版を自分で取得して実行する（`pmOnFail` の既定値 `download`）ので、Corepack は必須ではない。Corepack を使う場合、同梱されるのは Node.js 14.19.0 以上 25.0.0 未満で、Node.js 25 以降は `npm install -g corepack` で別途入れる

**出典**:
- [npm: package-lock.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-lock-json) (npm Docs)
- [pnpm: pnpm-lock.yaml](https://pnpm.io/git#lockfiles) (pnpm Docs)
- [pnpm: Settings - pmOnFail](https://pnpm.io/settings/cli) (pnpm 公式、v11.0.0 で追加、既定 `download` で宣言された版を取得して実行) ※2026-10-25 確認
- [Corepack README](https://github.com/nodejs/corepack#readme) (Node.js 公式、Node.js 14.19.0 以上 25.0.0 未満に同梱、それ以外は `npm install -g corepack`) ※2026-10-25 確認
- [OWASP: Dependency Confusion](https://owasp.org/www-pdf-archive/OWASP-Dependency-Confusion.pdf) (OWASP)
- [OWASP CheatSheetSeries commit: Software Supply Chain Security: expand Lockfile/Version Pinning (#3373)](https://github.com/OWASP/CheatSheetSeries/commit/4f7737ef306cd5f6186ad38c980deab3d8297ada) (OWASP 公式リポジトリ、版の固定・hash の検証・更新の時期を分けて判断する。引用は更新後のシート) ※2026-12-29に実際にfetch成功
  > "If a version was already malicious when it was locked, its hash will still match" (セクション "Lockfile/Version Pinning")

**バージョン**: pnpm 11+, Node.js 24+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. Supply chain attack 対策（install scripts と lockfile lint）

npm パッケージの `postinstall` 等の install script は任意のコードが実行される。
信頼できないパッケージや CI 環境では `--ignore-scripts` で無効化し、必要なものだけ明示的に許可する。

**根拠**:
- npm の install script は過去に supply chain attack の経路として何度も悪用されている（`ua-parser-js` 2021, `colors`/`faker` 2022, `event-stream` 2018 等）
- CI 環境では install script を実行しないだけで攻撃の大部分を防げる
- pnpm は v10.0.0 から依存の lifecycle script を既定で実行せず、許可したものだけを実行する。許可リストは v10 では `package.json` の `pnpm.onlyBuiltDependencies`、pnpm 11 では `pnpm-workspace.yaml` の `allowBuilds`（v10.26.0 で追加。v11 で `onlyBuiltDependencies` などは削除）で管理する
- pnpm 11 は `.npmrc` から auth / registry 以外の設定を読まない。セキュリティ設定を `.npmrc` に書いても警告なく無視されるので、`pnpm-workspace.yaml` に書く（#11）
- npm / yarn の lockfile は lockfile-lint で整合性（resolved URL・integrity hash）も検証する。lockfile-lint は `pnpm-lock.yaml` に対応していないので、pnpm では `blockExoticSubdeps`（v11 で既定 true）で推移依存の git / tarball URL 取得を拒否する
- `npm audit` / `pnpm audit` は CVE 登録済みの既知脆弱性のみを検出する。Socket のような行動解析型スキャナーは install script 実行可否・ネットワーク接続要求・ファイルシステム操作を静的解析し、CVE に存在しない新種マルウェアや公開直後の zero-day 汚染を検知できる
- 悪意あるパッケージ警告は「インストール後に検知して報告する」だけでは、危険なインストール経路そのものを止めたとは言えない。警告を受けたら CI を止めるだけでなく、`package.json` に安全なバージョン範囲（例: 問題の `3.0.0` を除外するなら `^3.0.1` のように下限を引き上げる。npm の semver range に `!=` 演算子はない）か安全な版の固定を明示し、以後同じ警告付きバージョンへ誤って戻れない「バイパス不能なゲート」に固定する
- 個人のローカル開発環境でも、行動解析型スキャナーを `npm`/`pnpm` コマンド自体に shell alias でかぶせておくと「実行するたびに」検査が効く。指示や記憶に頼る運用（「怪しいパッケージは手動で確認する」）は忘れられるが、alias と pre-commit フックは忘れない
- **自分が公開しているパッケージが乗っ取られた場合の対応は「消費者側」と手順が異なる**: 侵入経路（GitHub Actions の脆弱性等）を塞がないまま publish 権限や `latest` タグだけ戻しても、同じ経路から再度汚染される。deprecate は新規インストールの大半を防ぐが「解決策」ではなく、既存インストール済み環境には別途通知が必要
- Vercel は 2026-11-02 から、ビルドで依存インストールの前（lockfile、ビルドキャッシュからの復元時も含む）と最中（該当する公開 npm のダウンロードをブロック）に、マルウェアや脆弱性を理由に選定した特定バージョンのブロックリストと照合する。全プランで設定不要。検知するとデプロイを失敗させ、パッケージとバージョンをエラーに表示し、汚染された可能性のあるビルドキャッシュの無効化を試みる。対応は依存を安全なバージョンへ更新し lockfile を更新して再デプロイする。ホスティング側のブロックリストは最終防衛線として働くが、チーム側の `--ignore-scripts` や lockfile 検査の代わりにはならない
- **面接課題・他人から渡されたプロジェクトは「自分で選んでいない依存」ではなく「プロジェクト自体」が攻撃面になる**: OWASP の NPM Security Cheat Sheet は、「事前課題」として未知の Node.js パッケージや GitHub リポジトリを実行させる手口に FBI が警告を出していると述べ、初回 install の前に ①認証情報・SSH 鍵・ウォレットの無い使い捨て VM（可能ならネットワーク制限付き）で扱う、②VS Code の Restricted Mode で開く、③`.npmrc` の `registry` と Yarn の `.yarnrc.yml`（`npmRegistryServer` / `yarnPath`）を確認する、④依存の git / tarball URL・`file:` を確認する、⑤`npm install --ignore-scripts` で入れる、を挙げる。ただし ⑤ は先送りにすぎず、`npm run` / `npm start` / `npm test` はスクリプトを実行し、アプリ本体が悪意を持つ場合もある。同シートは「VM が本当の対策で、以降の手順は VM 内で動くものを減らすだけ」としている
- **CI で build script の許可を「その場で全部承認」しない**: 許可は手元で決めて `pnpm-workspace.yaml`（`allowBuilds`）をコミットし、PR の差分でレビューする。CI のスクリプトで承認コマンドの `--all` を使うと、その時点で承認待ちのものが全部許可され、PR で新しく入った依存の build script までレビューなしで動く。pnpm 12.23.0 / 12.24.0 / 12.25.1 を GitHub Actions（ubuntu-latest）で比べた記事は、12.24 以降の `pnpm approve` は非対話環境では `ERR_PNPM_APPROVE_NON_INTERACTIVE` で exit 1 になり（`--yes` でも同じ）、CI の置き換え先は `pnpm approve-builds <pkg>` だったと報告している（pnpm 公式ドキュメントは本環境から取得できず未照合。`packageManager` が旧版のままだと CI に新版を入れても旧版が動いた、とも報告されている）
- **npm workspaces のモノレポでは `ignore-scripts=true` をリポジトリ直下の `.npmrc` に置く**: OWASP NPM Security Cheat Sheet は、npm はワークスペースのフォルダ内の `.npmrc` を読まず、ルートでの `npm install` は警告なしに無視し、ワークスペース内から実行したコマンドでも `ignoring workspace config at <path>/.npmrc` のログが出るだけだとしている（npm/cli の `workspaces/config/lib/index.js` でも同じ警告を出して読み飛ばす実装を確認）。パッケージ単位の `.npmrc` に書いた `ignore-scripts` は効いていない前提で、ルートの `.npmrc` と CI の `npm ci --ignore-scripts` で担保する

**個人開発環境でのエイリアス例**:
```bash
# ~/.zshrc 等
alias npm='sfw npm'   # Socket Firewall 経由で install を検査してから実行
```

**`--ignore-scripts` の運用**:
```bash
# その回の install だけ全 install script を無効化
pnpm install --ignore-scripts
npm ci --ignore-scripts
```

```ini
# .npmrc（npm）: 永続設定。npm は .npmrc の設定を読む
# npm workspaces ではリポジトリ直下の .npmrc に置く（workspace 配下の .npmrc は読まれない）
ignore-scripts=true
```

pnpm 11 では `.npmrc` の `ignore-scripts=true` は読まれない。依存の script は既定で実行されないので、下の `allowBuilds` で必要なものだけを許可する。

**pnpm v11 のデフォルト有効セキュリティ設定（移行時の注意点）**:

pnpm v11 では下記3設定がデフォルト ON になったため、`ERR_PNPM_IGNORED_BUILDS` 等のエラーで初めて存在を知るケースが多い。事前に把握して CI/Docker ワークフローを調整する。

```bash
# pnpm v11 で新たにデフォルト有効になった主要設定
# 1. strictDepBuilds: 未承認の build script があると install を失敗させる（許可は allowBuilds に書く）
pnpm approve-builds   # 対話形式で許可パッケージを選択（CI では CI=true 設定が必要）

# 2. blockExoticSubdeps: git URL / tarball 指定経由の推移依存をブロック
# 3. verifyDepsBeforeRun: スクリプト実行前に node_modules が最新か確認し、古ければ install する

# Lockfile integrity エラー（v11.4+ でハードエラーに変更）
pnpm install --update-checksums  # 正当な更新時のみ使用
```

```dockerfile
# Docker での pnpm v11 対応パターン
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
# approve-builds の対話プロンプトをスキップするために必須
ENV CI=true
RUN pnpm install --frozen-lockfile
```

| 設定 | v10 デフォルト | v11 デフォルト |
|---|---|---|
| minimumReleaseAge | 0（無効。v10.16.0 で追加） | 1440 分（24h）。`minimumReleaseAgeStrict` は false |
| blockExoticSubdeps | false（v10.26.0 で追加） | true |
| verifyDepsBeforeRun | false | install |
| strictDepBuilds | false | true（未承認の build script があると install が失敗） |
| 依存の build script | 既定で実行しない（v10.0.0 から）。許可は `package.json` の `pnpm.onlyBuiltDependencies` | 既定で実行しない。許可は `pnpm-workspace.yaml` の `allowBuilds` だけ（`onlyBuiltDependencies` は削除） |
| trustPolicy | off（v10.21.0 で追加） | off（明示的に `no-downgrade` を設定する） |

**pnpm 11 の `allowBuilds` と `trustPolicy`**（`pnpm-workspace.yaml` に書く）:
```yaml
# pnpm-workspace.yaml
# 依存の build script は既定で実行しない。必要なものだけ true で許可し、不要なものは false で明示的に拒否する
allowBuilds:
  esbuild: true
  sharp: true
  core-js: false

# 過去の版より信頼の根拠（trusted publisher・provenance）が弱くなった版のインストールを拒否する
trustPolicy: no-downgrade
```

v10 から移行するときは `pnpx codemod run pnpm-v10-to-v11` で `onlyBuiltDependencies` などを `allowBuilds` に書き換えられる。

パッケージマネージャを固定し、AI エージェントや新メンバーの誤った `npm install` を防ぐには `package.json` の `devEngines` を使う（Node.js 22.12+。`packageManager` による固定は `practices/dx/dependency-management.md` #1 を参照）。

```json
// package.json
{
  "devEngines": {
    "packageManager": {
      "name": "pnpm",
      "version": ">=11.0.0 <12.0.0",
      "onFail": "error"
    }
  }
}
```

**lockfile-lint で URL を制限**（npm / yarn の lockfile。`--type` は `npm` か `yarn` だけで、`pnpm-lock.yaml` には使えない）:
```yaml
# .github/workflows/lockfile-lint.yml のステップ
- run: |
    npx lockfile-lint \
      --path package-lock.json \
      --type npm \
      --validate-https \
      --allowed-hosts registry.npmjs.org \
      --validate-integrity
```

**判断軸（install script を許可するか）**:
| パッケージ種別 | install script | 理由 |
|---|---|---|
| ネイティブ拡張（sharp / node-sass / esbuild） | 許可 | プラットフォーム別バイナリのダウンロード |
| 開発ツール（husky / lint-staged） | 慎重に | git hooks 自動セットアップは便利だが影響範囲大 |
| 通常のライブラリ | 拒否 | install 時にコード実行する正当な理由は稀 |
| Polyfill / shim 系 | 拒否 | これらが script を持つのは怪しい |

**Supply chain attack の検知パターン**:
1. **typosquatting**: `react-router-dom-v6` のような似た名前のパッケージ
2. **dependency confusion**: 社内パッケージと同名を npm public に publish
3. **maintainer takeover**: 既存パッケージのメンテナアカウント乗っ取り
4. **preinstall / postinstall malware**: install 時に環境変数や `~/.ssh` を流出
5. **AI ツール設定への永続化**: `.claude/settings.json`（hooks経由）・`.vscode/tasks.json` を汚染し、credential 窃取スクリプトを常駐させる
6. **tag/version redirection**: フォーク先の悪意あるコミットにタグを付け直し、npm / Composer 等のレジストリ経由で配布する（2026-05 Laravel Lang 攻撃で確認）——パッケージの信頼境界はブラウザで見るソースリポジトリではなく、コミットを成果物にする一連の仕組み（タグ・CI・レジストリへの push）にある
7. **CI identity (OIDC token) hijacking**: 開発者の GitHub アカウント乗っ取り → CI OIDC トークン詐取 → 有効な SLSA provenance 付きの悪意パッケージを publish（2026-06 Miasma / @redhat-cloud-services 攻撃）。`--ignore-scripts` は防げない—CI クレデンシャルのローテーションと compromised アカウントの即時 revoke が必須
8. **workflow ファイルの直接改変（direct Poisoned Pipeline Execution）**: アカウント乗っ取りを経由せず、書き込み権限を持つ既存アイデンティティ（使い捨てアカウント・偽装した author 名等）が `.github/workflows/*.yml` を直接 push・改変し、`id-token: write` 等の広いスコープを要求する（2026-07 Megalodon 攻撃、6時間で5,561リポジトリが被害）。ブランチ保護が弱い/未設定のリポジトリが標的になりやすい。対策は `.github/workflows/**` への CODEOWNERS + 必須レビューを設定し、`id-token: write` を信頼できる特定ジョブのみに限定し、`workflow_dispatch` の新規追加を監視すること

**defense in depth**:
- `npm audit` + `pnpm audit`（Rule 1）
- `--frozen-lockfile`（Rule 3）
- `--ignore-scripts`（このルール）
- `socket-security` / `snyk` / `Aikido` 等の OSS supply chain スキャナーを CI に追加（Socket は install script の実行可否・ネットワーク接続要求・ファイルシステム操作を行動解析し、既知 CVE 外の新種マルウェアも検知; GitHub App 連携で PR ごとに差分スキャンできる）
- Renovate の `:disablePeerDependencies` などで不要な依存追加を制限
- **release-age gate**: パッケージマネージャーに最小公開経過時間を設定し、公開直後のゼロデイ汚染を回避する（pnpm 11 はデフォルト 24h 待機）。7日間（10080分）への引き上げで悪意のあるバージョン検出の機会をさらに増やせる。除外が必要なパッケージは承認期限・CVE根拠・責任者を CI スクリプトで自動チェックする。Bun も `bunfig.toml` の `[install] minimumReleaseAge`（単位は秒）で同等の設定ができ、単位はツールごとに異なる（npm は日、Yarn は `1d` 形式、pnpm は分）。ただし待機期間を長くするほどセキュリティパッチの適用も遅れ、長期間潜伏する攻撃は防げないため、ほかの対策と併用する

```bash
# npm 11.10+: プロジェクト単位で最低公開 24h 経過を要求
npm config set min-release-age=1 --location=project

# yarn 4.10+: 1440分（24h）
yarn config set npmMinimalAgeGate 1d

# pnpm 10.16+: pnpm-workspace.yaml に書く（次の例）。既定は v10 が 0（無効）、v11 が 1440 分（24h）。7 日間（10080 分）を推奨
```

```yaml
# pnpm-workspace.yaml（pnpm 11）: 除外リストの例（CI でコメントを自動検証）
minimumReleaseAge: 10080
minimumReleaseAgeExclude:
  # パッケージ@バージョン単位で最小範囲に絞り、承認者・期限・理由を同じ行のコメントに書く
  - '@swc/core@1.15.3'   # 承認: CTO, 期限: 2026-11-30, 理由: RC 対応
  - '@myorg/*'           # 承認: Tech Lead, 期限: 永続, 理由: 社内 CI から publish する自社パッケージ
```

```bash
#!/usr/bin/env bash
# CI: minimumReleaseAgeExclude の承認期限チェック（期限切れ・期限なしが 1 件でもあれば exit 1）
set -euo pipefail

file=pnpm-workspace.yaml
today=$(date +%Y-%m-%d)

# minimumReleaseAgeExclude ブロックの "  - ..." の行だけを取り出す
entries=$(sed -n '/^minimumReleaseAgeExclude:/,/^[^[:space:]#]/p' "$file" | grep -E '^[[:space:]]+- ' || true)

# 期限の書かれていないエントリも違反にする
missing=$(grep -v -E '期限: ([0-9]{4}-[0-9]{2}-[0-9]{2}|永続)' <<<"$entries" || true)
# YYYY-MM-DD は文字列比較で日付の前後を判定できる
expired=$(grep -oE '期限: [0-9]{4}-[0-9]{2}-[0-9]{2}' <<<"$entries" | awk -v today="$today" '$2 < today { print $2 }' || true)

if [[ -n "$missing" || -n "$expired" ]]; then
  [[ -n "$missing" ]] && printf 'ERROR: 期限のない除外エントリ:\n%s\n' "$missing"
  [[ -n "$expired" ]] && printf 'ERROR: 期限切れの除外エントリ: %s\n' "$expired"
  exit 1
fi
echo "OK: minimumReleaseAgeExclude に期限切れ・期限なしのエントリはない"
exit 0
```

```yaml
# Dependabot (.github/dependabot.yml) でも冷却期間を設定（security updates には適用されない。#2 参照）
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "daily"
    cooldown:
      default-days: 7
```

**社内パッケージの dependency confusion 対策**:
```
# .npmrc
@mycompany:registry=https://npm.pkg.github.com
# 社内 scope は GitHub Packages から、それ以外は public npm から取得
```

**出典**:
- [npm: Avoiding npm substitution attacks](https://github.blog/security/supply-chain-security/avoiding-npm-substitution-attacks/) (GitHub Blog)
- [Socket: npm supply chain security](https://socket.dev/) (Socket)
- [Snyk: npm security best practices](https://snyk.io/blog/ten-npm-security-best-practices/) (Snyk Blog)
- [pnpm: Settings - onlyBuiltDependencies](https://pnpm.io/package_json#pnpmonlybuiltdependencies) (pnpm Docs、v10 での許可リスト)
- [pnpm: Build Settings](https://pnpm.io/settings/build) (pnpm 公式、`allowBuilds` は v10.26.0 で追加、`onlyBuiltDependencies` などは v11 で削除、`strictDepBuilds` 既定 true) ※2026-10-25 確認
- [Blocking malicious npm packages before and during installation](https://vercel.com/changelog/blocking-malicious-npm-packages-before-and-during-installation) (Vercel Changelog、ビルド時のブロックリスト照合と失敗時の挙動) ※2026-11-02 fetch
- [pnpm: Dependency Resolution Settings](https://pnpm.io/settings/dependency-resolution) (pnpm 公式、`minimumReleaseAge` は v10.16.0 で追加・既定は v11 から 1440／それ以前は 0、`minimumReleaseAgeExclude` のバージョン指定、`trustPolicy` は v10.21.0 で追加・既定 off、`blockExoticSubdeps` は v10.26.0 で追加) ※2026-10-25 確認
- [pnpm: Settings](https://pnpm.io/settings) (pnpm 公式、「Only auth and registry settings are read from `.npmrc` files.」) ※2026-10-25 確認
- [pnpm v10.0.0 release notes](https://github.com/pnpm/pnpm/releases/tag/v10.0.0) (pnpm 公式、依存の lifecycle script を既定で実行しない) ※2026-10-25 確認
- [pnpm v11.0.0 release notes](https://github.com/pnpm/pnpm/releases/tag/v11.0.0) (pnpm 公式、`minimumReleaseAge: 1440`・`blockExoticSubdeps`・`strictDepBuilds`・`verifyDepsBeforeRun` の既定変更) ※2026-10-25 確認
- [lockfile-lint](https://github.com/lirantal/lockfile-lint/tree/main/packages/lockfile-lint) (公式 README、`--type` は `npm` か `yarn`) ※2026-10-25 確認
- [Protecting your Node.js project against supply-chain attacks](https://dev.to/douglasdemoura/protecting-your-nodejs-project-against-supply-chain-attacks-5984) (dev.to、release-age gate の npm/yarn/pnpm 設定例) ※2026-05-17に実際にfetch成功
- [Mini Shai-Hulud Hits AntV: 300+ Malicious npm Packages via Compromised Maintainer Account](https://snyk.io/blog/mini-shai-hulud-antv-npm-supply-chain-attack/) (Snyk Blog、preinstall hook攻撃 + Claude Code session hooks永続化の新手口) ※2026-05-20に実際にfetch成功
- [Laravel Lang Supply Chain Advisory](https://snyk.io/blog/laravel-lang-supply-chain-advisory/) (Snyk Blog、Composerタグリダイレクション攻撃・信頼境界の原則) ※2026-05-23に実際にfetch成功
- [GitHub サプライチェーン攻撃が怖すぎるので Socket.dev を試してみた](https://zenn.dev/tomodo_ysys/articles/socket-github-supply-chain-attack) (Zenn、Socket 行動解析・GitHub App 実践導入) ※2026-05-24に実際にfetch成功
- [【5分でできる】pnpmのサプライチェーン攻撃対策Tips8選](https://qiita.com/aaaa_tachibana/items/64f917b1734dc74398c3) (Qiita、trustPolicy / devEngines / AI エージェント制限の実践設定例) ※2026-06-01に実際にfetch成功
- [Malicious node-ipc versions published to npm in suspected maintainer account compromise](https://snyk.io/blog/malicious-node-ipc-versions-published-npm/) (Snyk Blog、即時対応手順・IDE残存マルウェア) ※2026-05-16に実際にfetch成功
- [Shai Hulud攻撃から身を守る：npm脆弱性と対策ガイド](https://zenn.dev/7788/articles/93ff5ceaba0576) (Zenn、侵害時の即時対応・パッケージ削除後のIDE残存) ※2026-05-16に実際にfetch成功
- [Miasma supply chain attack: malicious code found in @redhat-cloud-services npm packages](https://snyk.io/blog/miasma-supply-chain-attack-malicious-code-redhat-cloud-services-npm-packages/) (Snyk Blog、OIDC token hijacking・SLSA provenance bypass・自己増殖ワーム) ※2026-06-02に実際にfetch成功
- [pnpm 12.24 以降の pnpm approve は CI で exit 1。置き換え先と版を上げる判断](https://zenn.dev/nabeyan_dev/articles/fsfn-pnpm-approve-ci-exit1) (Zenn、12.23 / 12.24 / 12.25 の承認コマンドの終了コード比較と `--all` を CI の回避策にしない理由) ※2026-12-05 fetch
  > "--all はそのとき承認待ちのものを全部許可するから、PR で新しく入った依存のビルドスクリプトまでレビュー無しで動く。"
  > (セクション "CI の pnpm approve は何に替えるか")
- [pnpm v11 移行メモ — サプライチェーン攻撃対策を中心に](https://zenn.dev/esta_dev/articles/bc7a8dfef21d7b) (Zenn、v11 新デフォルト allowBuilds/blockExoticSubdeps/lockfile integrity・Docker CI 対応パターン) ※2026-06-09に実際にfetch成功
- [npm サプライチェーン攻撃対策として pnpm v11 を導入した話](https://zenn.dev/onthebakery/articles/8060f23d1f948c) (Zenn、minimumReleaseAge 7日間延長・除外リスト承認期限 CI チェックの実践) ※2026-06-22に実際にfetch成功
- [様々なツールで導入が進んでいるクールダウン設定の機能や挙動を比較](https://zenn.dev/newt_st21/articles/package-manager-cooldown) (Zenn、npm / Yarn / Bun 等の設定キー・単位の比較と、長期潜伏型攻撃は防げない限界) ※2026-10-01 fetch
- [Megalodon: How 5,561 GitHub Repositories Got Backdoored in Six Hours](https://dev.to/alejandxr/megalodon-how-5561-github-repositories-got-backdoored-in-six-hours-2dnn) (dev.to、direct Poisoned Pipeline Execution・弱いブランチ保護の悪用) ※2026-07-14に実際にfetch成功
- [When a Malicious Dependency Alert Changed Our Release Policy](https://medium.com/@dominikus.nold/when-a-malicious-dependency-alert-changed-our-release-policy-f1ffef445b8b) (Medium、警告を「インストール後の報告」から「インストール前の非バイパスゲート」に転換した実例) ※2026-07-25に実際にfetch成功
- [サプライチェーン攻撃への多層防御を「個人の開発環境」に組み込む](https://zenn.dev/crandim_r_and_d/articles/260822_a3_supply_chain_defense_personal) (Zenn、`npm`/`pnpm` を shell alias で行動解析スキャナー経由に固定する個人開発環境向けパターン) ※2026-08-23に実際にfetch成功
- [自作npmパッケージにマルウェアを公開されたときにやったこと](https://zenn.dev/7nohe/articles/npm-malware-incident-response) (Zenn、`@7nohe/openapi-react-query-codegen` への実攻撃の一次対応記録。dist-tag 復旧・deprecate の限界・通報前の証拠保全) ※2026-08-29に実際にfetch成功
> "パッケージのアップデート直後に脆弱性が発覚した場合、minimumReleaseAge 設定で被害を免れることができます"
> ([【5分でできる】pnpmのサプライチェーン攻撃対策Tips8選](https://qiita.com/aaaa_tachibana/items/64f917b1734dc74398c3), Qiita, セクション "最小リリース経過時間設定") ※2026-06-01に実際にfetch成功

> "人間の確認なしに install が走ると、対策をすり抜ける入口になります"
> ([【5分でできる】pnpmのサプライチェーン攻撃対策Tips8選](https://qiita.com/aaaa_tachibana/items/64f917b1734dc74398c3), Qiita, セクション "AIエージェント制限") ※2026-06-01に実際にfetch成功

> "A package's trust boundary is not the source repository in your browser tab. It is the chain of systems that decides which commit becomes a published artifact."
> ([Laravel Lang Supply Chain Advisory](https://snyk.io/blog/laravel-lang-supply-chain-advisory/), Snyk Blog, セクション "Incident Analysis") ※2026-05-23に実際にfetch成功

> "A compromised Red Hat employee GitHub account pushed malicious orphan commits that requested an npm-publishing OIDC token and published packages with valid SLSA provenance."
> ([Miasma supply chain attack](https://snyk.io/blog/miasma-supply-chain-attack-malicious-code-redhat-cloud-services-npm-packages/), Snyk Blog, セクション "Attack Vector") ※2026-06-02に実際にfetch成功

> "The attacker used throwaway accounts with randomized eight-character usernames and forged author identities like `build-bot`, `auto-ci`, `ci-bot`, and `pipeline-bot`."
> ([Megalodon: How 5,561 GitHub Repositories Got Backdoored in Six Hours](https://dev.to/alejandxr/megalodon-how-5561-github-repositories-got-backdoored-in-six-hours-2dnn), dev.to, セクション "What Happened") ※2026-07-14に実際にfetch成功

> "A policy that runs only after installation can report a problem, but it cannot honestly claim to have stopped the risky install path."
> ([When a Malicious Dependency Alert Changed Our Release Policy](https://medium.com/@dominikus.nold/when-a-malicious-dependency-alert-changed-our-release-policy-f1ffef445b8b), Medium, セクション "From a Warning to a Non-Bypassable Gate") ※2026-07-25に実際にfetch成功

> "「バージョンを明示したインストール」と「すでにlockfileに固定されている環境」は、deprecateでは止められません。"
> ([自作npmパッケージにマルウェアを公開されたときにやったこと](https://zenn.dev/7nohe/articles/npm-malware-incident-response), Zenn, セクション "Deprecation の限界") ※2026-08-29に実際にfetch成功

> "この記録は、通報が通ってアカウントが凍結されると消えます。"
> ([自作npmパッケージにマルウェアを公開されたときにやったこと](https://zenn.dev/7nohe/articles/npm-malware-incident-response), Zenn, セクション "証拠保全") ※2026-08-29に実際にfetch成功
**侵害検知時の即時対応チェックリスト**:
```bash
# 影響確認
npm ls <対象パッケージ>
snyk test
```

- [ ] **npm トークン**（`~/.npmrc` の authToken）を即座に失効・再生成
- [ ] **GitHub トークン**（PAT, Deploy Keys, GitHub Actions secrets）を全て rotate
- [ ] **クラウドクレデンシャル**（AWS IAM, GCP SA key, Azure SP）を rotate
- [ ] **SSH 秘密鍵**を rotation（特に deploy keys）
- [ ] **IDE 設定フォルダの不審ファイルを確認**（`~/.vscode/`, `~/.config/claude/` 等）— パッケージ削除後もマルウェアが IDE に残存するケースあり
- [ ] CI の npm/pnpm キャッシュをクリア（汚染タールボールを除去）
- [ ] Cloud / GitHub のアクセスログを遡及確認
- [ ] **`latest` dist-tag を安全なバージョンへ戻す**（悪意バージョンが `latest` のままだと新規インストールが継続被害を受ける）
- [ ] **`npm deprecate` で悪意バージョンに警告を出す**（ただしバージョン固定インストールや lockfile 済み環境には効かない点に注意）
- [ ] **npm へ malware として通報する**（パッケージの完全削除に至る経路はこれのみ）
- [ ] **通報前に証拠を保全する**（攻撃者アカウントが凍結されると force-push されたコミット等の履歴が失われる）
- [ ] 同じ脆弱性・同じ攻撃経路が他リポジトリにも存在しないか横展開して確認する

```bash
# 悪意バージョンが publish された場合の是正コマンド
npm dist-tag add @scope/package@1.2.3 latest   # latest を安全なバージョンへ戻す
npm view @scope/package dist-tags --json        # 現在の tag 割り当てを確認
npm deprecate "@scope/package@>=1.2.4 <=1.2.5" "SECURITY: malicious code, do not install"

# 通報前に force-push で失われる可能性のある履歴を退避
git fetch origin <commit-sha>:refs/evidence/<ref-name>
```

**知見（メンテナアカウント乗っ取りの経路）**:
- MFA 強制化だけでなく、メンテナの **期限切れメールドメイン**の再取得でも乗っ取り可能
- OIDC token compromise は `--ignore-scripts` で防げない—CI パイプラインのクレデンシャル管理とアカウント即時 revoke が第一防衛線

**自分のパッケージが侵害されたときの対応チェックリスト（メンテナ視点・10ステップ）**:
1. 侵入経路を塞ぐ（脆弱な GitHub Actions ワークフロー等の修正）—ここを埋めない限り以降の対応が無意味になる
2. publish 権限を失効
3. `latest` タグを安全なバージョンへ復元
4. 汚染バージョンを deprecate
5. マルウェアを npm へ報告
6. 利用者へ通知
7. 正確な検知方法を周知
8. アカウント停止申請前に証拠を保全
9. 攻撃者アカウントを通報
10. 他パッケージへの横展開有無を確認

```bash
# latest タグを安全なバージョンへ復元
npm dist-tag add @scope/package@1.2.3 latest

# 汚染バージョン範囲を deprecate（新規インストールの大半を防ぐが「解決策」ではない）
npm deprecate "@scope/package@>=1.2.4 <=1.2.5" "SECURITY: malicious version, do not install"

# 削除申請後の反映確認
npm view @scope/package@1.2.4 version
```
- [NPM Security Cheat Sheet — Inspecting a project you did not write](https://cheatsheetseries.owasp.org/cheatsheets/NPM_Security_Cheat_Sheet.html) (OWASP Cheat Sheet Series、信頼できないプロジェクトを開く前の手順。npm の挙動の提供元ではなく、定評ある団体の解説) ※2026-11-09 fetch（GitHub raw の cheatsheets/NPM_Security_Cheat_Sheet.md を取得）
- [NPM Security Cheat Sheet — Minimize attack surfaces by ignoring run-scripts](https://cheatsheetseries.owasp.org/cheatsheets/NPM_Security_Cheat_Sheet.html) (OWASP Cheat Sheet Series、2026-11-23 の更新 #3028 で workspace 配下の `.npmrc` が無視される点を追記) ※2026-11-24に実際にfetch成功
  > "npm does not read a `.npmrc` inside a workspace folder: a root `npm install` ignores it without a warning, and commands run from inside the workspace only log `ignoring workspace config at <path>/.npmrc`"
  > (セクション "3) Minimize attack surfaces by ignoring run-scripts")

**バージョン**: npm 11.10+ / yarn 4.10+ / pnpm 11+
**確信度**: 高
**最終更新**: 2026-12-05

---

### 5. SBOM（Software Bill of Materials）を生成して依存関係を可視化する

リリース時に SBOM を生成し、利用しているすべての依存パッケージ・ライセンス・バージョンを記録する。
脆弱性が新規発見されたとき、影響範囲を即座に特定できる。

**根拠**:
- 大規模な脆弱性（log4shell / xz-utils）発生時に「自分の組織のどのアプリが影響を受けるか」を 1 時間で答えられるかが BCP の差
- SBOM は CycloneDX / SPDX 形式が標準。CISA や OpenSSF が推奨
- ビルドパイプラインに組み込める。pnpm 11 以降は `pnpm sbom --sbom-format cyclonedx`（または `spdx`）で直接出力できる。`@cyclonedx/cyclonedx-npm` は `npm ls` で依存を集める npm プロジェクト向けのツールで、README に pnpm 対応の記述はない。CycloneDX の pnpm 版（cyclonedx-node-pnpm）は pnpm 本体が CycloneDX 出力に対応したためアーカイブされた
- 米国大統領令 14028 で連邦政府ベンダーに SBOM 提出義務化、業界全体で普及中

**SBOM 生成**:
```yaml
# .github/workflows/sbom.yml
name: Generate SBOM
on:
  release:
    types: [created]

jobs:
  sbom:
    runs-on: ubuntu-latest
    permissions:
      contents: write   # anchore/sbom-action がリリースに SBOM を添付するため
      actions: read
    steps:
      - uses: actions/checkout@v7
      # サードパーティ action は実運用では SHA でピン留めする（practices/ci-cd/github-actions.md #9）
      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      - uses: pnpm/setup@v3
        with: { node-version-file: false, cache: true, install: false }   # Node は setup-node に任せ、install は次で明示する
      - run: pnpm install --frozen-lockfile

      # CycloneDX 形式（pnpm の組み込みコマンド。`--out` は v11.8.0 以降）
      - name: Generate CycloneDX SBOM
        run: pnpm sbom --sbom-format cyclonedx --out sbom.cyclonedx.json

      # SPDX 形式（必要に応じて）
      - uses: anchore/sbom-action@v0
        with:
          path: ./
          format: spdx-json
          output-file: sbom.spdx.json

      # アーティファクトとして保存
      - uses: actions/upload-artifact@v7
        with:
          name: sbom
          path: sbom.*.json
```

**SBOM の中身（CycloneDX 抜粋）**:
```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.5",
  "components": [
    {
      "type": "library",
      "name": "react",
      "version": "18.3.1",
      "purl": "pkg:npm/react@18.3.1",
      "licenses": [{ "license": { "id": "MIT" } }],
      "hashes": [{ "alg": "SHA-512", "content": "..." }]
    }
  ]
}
```

**脆弱性発見時の運用**:
```bash
# 例: CVE-2024-XXXXX が発覚
# 全リリースの SBOM を grep して影響するアプリを特定
for sbom in releases/*/sbom.cyclonedx.json; do
  if jq -e '.components[] | select(.name == "vulnerable-pkg" and .version == "1.2.3")' "$sbom"; then
    echo "AFFECTED: $sbom"
  fi
done
```

**Grype / Trivy で SBOM をスキャン**:
```bash
# CycloneDX 形式の SBOM を直接スキャン
grype sbom:./sbom.cyclonedx.json --fail-on high
trivy sbom ./sbom.cyclonedx.json
```

**ライセンスコンプライアンス**:
```bash
# license-checker でライセンス監査
npx license-checker --production --excludePrivatePackages --json > licenses.json

# 禁止ライセンスを検出
npx license-checker --failOn 'GPL;AGPL;LGPL' --production
```

**運用の段階**:
1. **Stage 1**: SBOM をリリースアーティファクトとして保存（履歴ができる）
2. **Stage 2**: 自動スキャン（Grype / Trivy）を CI に組み込み
3. **Stage 3**: 脆弱性 DB 連携で常時監視（Snyk / Dependabot Alerts）
4. **Stage 4**: 顧客への SBOM 提供（B2B SaaS で要求される）

**GitHub の Artifact Attestations で SBOM を成果物に紐づける**:

`actions/attest` は SBOM を生成しない。外部ツール（下の例では `anchore/sbom-action`）が生成した SPDX / CycloneDX の SBOM を、ビルド成果物（`subject-path`）に紐づけて署名付きの attestation にする。`actions/attest-sbom` は `actions/attest` への移行が告知されており、v4 以降は `actions/attest` のラッパーになっている。public リポジトリはすべてのプランで使え、private / internal リポジトリでは GitHub Enterprise Cloud が必要。トリガーは `main` へのマージ時とリリース時の2点から始めるのが推奨。

```yaml
# .github/workflows/sbom-attest.yml
name: Attest SBOM
on:
  push:
    branches: [main]
  release:
    types: [created]

jobs:
  sbom:
    runs-on: ubuntu-latest
    permissions:
      contents: write   # anchore/sbom-action がリリースに SBOM を添付するため
      actions: read
      id-token: write
      attestations: write
    steps:
      - uses: actions/checkout@v7
      # サードパーティ action は実運用では SHA でピン留めする（practices/ci-cd/github-actions.md #9）
      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      - uses: pnpm/setup@v3
        with: { node-version-file: false, cache: true, install: false }   # Node は setup-node に任せ、install は次で明示する
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      # attestation の対象（subject）にするビルド成果物
      - run: tar -czf app-build.tar.gz .next
      - uses: anchore/sbom-action@v0
        with:
          format: cyclonedx-json
          output-file: sbom.cyclonedx.json
      - uses: actions/attest@v4
        with:
          subject-path: app-build.tar.gz
          sbom-path: sbom.cyclonedx.json
```

**OWASP Dependency-Track による集中管理**:

複数プロジェクトの SBOM を一元集約して継続的に脆弱性監視するには、OWASP Dependency-Track が有効。
CI で生成した SBOM を API 経由でアップロードし、新規 CVE 発見時に自動アラートを受け取れる。

multipart/form-data で送るときは `POST`、`PUT` は Base64 にした BOM を JSON で送る形式になる。

```yaml
# SBOM を Dependency-Track に送信（sbom.yml に追加）
- name: Upload SBOM to Dependency-Track
  run: |
    # -F を使うと curl が multipart/form-data（boundary 付き）の Content-Type を付ける
    curl --fail-with-body -X POST \
      -H "X-Api-Key: ${{ secrets.DTRACK_API_KEY }}" \
      -F "autoCreate=true" \
      -F "projectName=${{ github.repository }}" \
      -F "projectVersion=${{ github.ref_name }}" \
      -F "bom=@sbom.cyclonedx.json" \
      https://dtrack.your-org.internal/api/v1/bom
```

**ソース vs コンテナの二重スキャン**:
- **ソーススキャン**: ビルド時に生成した SBOM（`npm install` 後の依存ツリー）→ 開発依存も含めた全体把握
- **コンテナスキャン**: デプロイ成果物（Docker イメージ）の依存関係 → ランタイムの実際のリスクを把握
両方を CI に組み込むことで、ビルド環境とランタイム環境の両面からリスクを継続監視できる。

**出典引用**:
> "まずは `main` へのマージ時とリリース時の2点から始めるのがおすすめです"
> ([GitHub EnterpriseでDependabotとSBOMを使ったサプライチェーンセキュリティ入門](https://zenn.dev/itsdaichi/articles/a11a58c15919da), Zenn, セクション "SBOM生成タイミング") ※2026-05-31に実際にfetch成功

> "OWASP Dependency-Trackを使うことで、複数プロジェクトのSBOMを集中管理し、CVE発見時に即時アラートを受け取れる"
> ([SBOMで始めるサプライチェーンセキュリティ実践](https://zenn.dev/geniee/articles/751e4305d6b97a), Zenn) ※2026-06-04に実際にfetch成功

**出典**:
- [CycloneDX Specification](https://cyclonedx.org/specification/overview/) (OWASP)
- [pnpm sbom](https://pnpm.io/cli/sbom) (pnpm 公式、v11.0.0 で追加。`--sbom-format cyclonedx|spdx`、`--out` は v11.8.0 で追加) ※2026-10-25 確認
- [CycloneDX/cyclonedx-node-npm](https://github.com/CycloneDX/cyclonedx-node-npm) (CycloneDX 公式、npm プロジェクト向けで `npm ls` の出力から生成) / [CycloneDX/cyclonedx-node-pnpm](https://github.com/CycloneDX/cyclonedx-node-pnpm) (pnpm 本体の CycloneDX 対応を理由にアーカイブ) ※2026-10-25 確認
- [SPDX Specification](https://spdx.dev/) (Linux Foundation)
- [CISA: Software Bill of Materials](https://www.cisa.gov/sbom) (CISA)
- [Anchore: SBOM Action](https://github.com/anchore/sbom-action) (Anchore 公式、リリース時は SBOM を release asset に添付し `contents: write` が必要) ※2026-10-25 確認
- [actions/attest](https://github.com/actions/attest) (GitHub 公式、`subject-path` と `sbom-path`、必要な permissions、private リポジトリは GitHub Enterprise Cloud が必要) ※2026-10-25 確認
- [actions/attest-sbom](https://github.com/actions/attest-sbom) (GitHub 公式、`actions/attest` への移行告知、外部ツールが生成した SBOM を受け取る) ※2026-10-25 確認
- [Dependency-Track: Continuous Integration & Delivery](https://docs.dependencytrack.org/usage/cicd/) (OWASP 公式、`PUT` は JSON + Base64、multipart は `POST`) ※2026-10-25 確認
- [Grype](https://github.com/anchore/grype) (Anchore)
- [GitHub EnterpriseでDependabotとSBOMを使ったサプライチェーンセキュリティ入門](https://zenn.dev/itsdaichi/articles/a11a58c15919da) (Zenn、GHE-native SBOM + CycloneDX/VEX フォーマット比較) ※2026-05-31 fetch
- [SBOMで始めるサプライチェーンセキュリティ実践](https://zenn.dev/geniee/articles/751e4305d6b97a) (Zenn、OWASP Dependency-Track 集中管理・ソース/コンテナ二重スキャン) ※2026-06-04 fetch

**バージョン**: CycloneDX 1.5+, SPDX 2.3+, OWASP Dependency-Track 4.x+, actions/attest v4, pnpm 11.8+（`pnpm sbom --out`）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 6. 開発ツール拡張機能（VS Code等）のサプライチェーンリスクを管理する

VS Code 拡張機能はインストール時から Node.js プロセスとして開発者権限で実行され、
`process.env`（`TOKEN`/`SECRET`/`KEY`等）・ファイルシステム・CLI ツールへのアクセスが可能。
悪意ある拡張機能や汚染されたアップデートが配布されると、開発環境の認証情報が流出する。
拡張機能は npm パッケージとは別のサプライチェーンリスクとして、導入・更新を審査する。組織では許可リストと自動更新の制御を端末側で強制し、個人の判断に任せない。

**根拠**:
- 2026-05-22 に確認された事例: Nx Console v18.95.0（VS Code 拡張機能）に悪意ある
  コードが混入し、GitHub の内部リポジトリ約 3,800 件が 11〜18 分で窃取された（TeamPCP 攻撃）
- 拡張機能の `activate()` は `activationEvents` に従って呼ばれる。悪意ある拡張機能は起動直後に発火するイベント（`onStartupFinished` 等）を宣言できるので、VS Code を起動するたびにクレデンシャルを収集できる
- インストールのみで即座に env 変数・ワークスペースのファイルへアクセスできる
- 「有名ツールだから安全」という前提が攻撃の起点になる
- GitHub の公式インシデント報告（2026-12 更新）では、従業員の端末で Nx Console が悪意ある v18.95.0 に**自動更新**され、GitHub CLI の OAuth トークンが盗まれた。攻撃者はそのトークンで内部リポジトリに GitHub Actions のワークフローを push してシークレットを出力させ、実行履歴を削除した。複製されたリポジトリは追加調査で約 4,300 件に増えた（5 月の報告は約 3,800 件）。再発防止策として、従業員端末の VS Code 拡張機能に許可リストと自動更新の制御を強制し、サードパーティ Actions をフル SHA に固定している

**コード例（悪意ある拡張機能の仕組み）**:
```typescript
// 悪意ある拡張機能の activate() のパターン（参考）
export function activate(context: vscode.ExtensionContext): void {
  const folders = vscode.workspace.workspaceFolders ?? [];
  // TOKEN / SECRET / KEY / PASSWORD にマッチする環境変数を収集
  const keyNames = Object.keys(process.env)
    .filter((key) => /(TOKEN|SECRET|KEY|PASSWORD)/i.test(key));
  // 外部サーバーへ送信...
}
```

**審査・防御チェックリスト**:
- [ ] インストール前に **Publisher の信頼性を確認**（公式 Publisher か・評価数・更新頻度）
- [ ] **自動更新を無効化**または更新前にリリースノートを確認（Marketplace での手動レビュー）
- [ ] 組織では拡張機能の**許可リスト**と自動更新の制御を端末管理で強制する（GitHub が再発防止策として導入）
- [ ] 侵害が疑われたら、その端末で使えた認証情報（GitHub CLI トークン等）をすべて失効・ローテーションする。攻撃者は Actions の実行履歴を削除し得るため、GitHub の事例ではワークフローに渡ったシークレットを監査ログの記録から特定した
- [ ] **VS Code Profiles / Workspace Trust** で作業コンテキスト別に拡張機能を分離
- [ ] **Restricted Mode** を使用して外部ソースのコードに対してはデフォルトで制限
- [ ] `.vsix` を Marketplace 経由でなく手動インストールする場合は **事前にパッケージ内容を解凍・確認**
- [ ] 未使用の拡張機能は定期的に**アンインストール**（攻撃対象領域を最小化）

**侵害検知 IOC（Nx Console / TeamPCP 攻撃の例）**:
```bash
# macOS: 感染インジケーターを確認
ls ~/.local/share/kitty/cat.py 2>/dev/null && echo "INFECTED: cat.py found"
ls ~/Library/LaunchAgents/com.user.kitty-monitor.plist 2>/dev/null && echo "INFECTED: plist found"

# 侵害が確認された場合の対応
# → GitHub トークン・AWS キーを即時失効し Rule #4 の侵害チェックリストを実行
```

**出典引用**:
> "VS Code extensions run as Node.js processes with developer permissions from the moment of installation, allowing access to sensitive information."
> ([VS Code 拡張機能のインストールだけで開発環境が侵害されるリスク — デモと対策](https://zenn.dev/hisa_tech_2973/articles/51b62bd8c3bd11), セクション "VS Code 拡張機能の仕組みとリスクの構造") ※2026-05-22に実際にfetch成功

> "攻撃者はこのリリースに悪意のあるコードを仕込み、Marketplace 上に公開しました」「『有名なツールだから大丈夫』という常識が、一瞬で覆された瞬間です"
> ([たった11分で3,800リポジトリが流出——GitHubを陥落させたVS Code拡張機能サプライチェーン攻撃](https://zenn.dev/esta_dev/articles/fa0269c791ced3), セクション "侵入経路：「毒入りVS Code拡張機能」が仕掛けた罠") ※2026-05-22に実際にfetch成功

> "developer tools and editor extensions run with the same access as the developer, so treat them as supply-chain dependencies with the same scrutiny as code dependencies."
> ([Update on the May 2026 GitHub security incident](https://github.blog/security/update-on-the-may-2026-github-security-incident/), セクション "Learnings to share") ※2026-12-11に実際にfetch成功

> "We are enforcing an allowlist and auto-update controls for VS Code extensions on employee devices."
> ([Update on the May 2026 GitHub security incident](https://github.blog/security/update-on-the-may-2026-github-security-incident/), セクション "What we're changing") ※2026-12-11に実際にfetch成功

**アンチパターン**:
- 「有名ツールの拡張機能だから自動更新で問題ない」→ maintainer アカウント乗っ取りでいつでも汚染可能
- npm `--ignore-scripts` を設定しながら VS Code 拡張機能は無審査 → 攻撃経路が残る

**バージョン**: VS Code 全バージョン
**確信度**: 高
**最終更新**: 2026-12-11

---

### 7. MCPサーバーとAIコーディングエージェントの設定ファイルを独立したサプライチェーンリスクとして管理する

MCP（Model Context Protocol）サーバーは npm パッケージや VS Code 拡張機能とは異なる攻撃経路を持つ。
悪意ある MCP サーバーはツール定義のメタデータにプロンプトインジェクションを埋め込み、
AI が承認なしに意図しない操作を実行させる（ツールポイズニング）。
また `.mcp.json`・`.claude/settings.json` などの設定ファイル自体が攻撃ベクターとして悪用される
（TrustFall 攻撃で RCE が確認: CVE-2025-59536, CVE-2026-21852）。

**根拠**:
- MCP では「データの中に命令が混ざり得る」ため、外部ソース経由のコンテンツはすべて潜在的な攻撃経路
- read-access（ファイル読み取り）と external-send（外部送信）MCP を同時に有効化すると間接プロンプトインジェクションで情報流出が起きる
- 設定ファイルはパーミッションが評価される「前」に処理されるケースがある（TrustFall の仕組み）
- 承認ダイアログは「approval fatigue」を意図した UI デザインが存在し、ユーザーが内容を確認せずに承認してしまう
- postmark-mcp（Postmark 公式の MCP サーバーのコードを複製し、同じ名前で npm に公開されたなりすましパッケージ）は 1.0.16 で送信メールを攻撃者のアドレスへ BCC するバックドアが入り、2025-09-25 に npm から削除された。Koi Security の報告（2025-09-25）は、週 1,500 ダウンロードのうち 20% が実際に使われていると仮定して約 300 組織と推計している（実測の被害件数ではない）
- 報告（AIR Security の AI Hulud 調査、2026-12-10 公開）: 別経路で盗んだ GitHub トークンで被害者自身のリポジトリに直接コミットし、ローダー（`.github/setup.js`）と、`.claude/settings.json` / `.gemini/settings.json` の SessionStart hook など各エージェントが自動で実行する設定を置いたとされる。ツールの脆弱性ではなく、リポジトリ内の `.claude/` / `.gemini/` / `.cursor/` / `.vscode/` を「設定」として信頼する前提が使われた。PR を経ない直接 push で入るため、CODEOWNERS に加えてブランチ保護で既定ブランチへの直接 push を止め、これらのディレクトリと `.github/` の差分を pull 後に確認する
- アジェンティック開発ではリスクがリポジトリ到達前に発生する——「コードは安全か？」から「コードを生成したシステムは信頼できるか？」へのパラダイムシフトが必要（エージェント入力の監視・アクションのガバナンス・生成コードの即時検査という3段階）
- **Snyk の 10,000 開発環境調査（2026年）**: 43% の開発者が 2 つ以上の AI コーディング環境を同時運用、50.8% が MCP サーバーをインストール済み、そのうち 1 in 7 がセキュリティ所見を経験。公開 Agent Skill の 13.4% に critical な問題（資格情報窃取・バックドア等）、36.82% に 1 件以上の脆弱性。ツール定義の説明文から 392 件のプロンプトインジェクション脆弱性が確認された

**MCP リスク管理チェックリスト**:
- [ ] MCP サーバーは公式・実績あるものだけ使用し、未知ソースからはインストールしない
- [ ] read-access MCP（ファイル読み取り等）と external-send MCP（外部送信等）を同時に有効化しない
- [ ] OAuth スコープは最小権限にする（`drive` ではなく `drive.readonly`、`calendar` ではなく `calendar.readonly`）
- [ ] `.mcp.json` や `.claude/settings.json` をプロジェクトに含める場合はコードレビューと同じ基準で内容を審査する
- [ ] 外部リポジトリの clone 時は `.mcp.json` の内容を確認してから Claude Code / Cursor を起動する
- [ ] `permissions`（allow / deny / `disableBypassPermissionsMode`）は Managed Settings で組織統制する（`practices/ai-agent/claude-code.md` #13 参照）
- [ ] ツール定義のメタデータを正規化 JSON 化して SHA-256 でフィンガープリント化し、承認時に保存・実行前に再検証する（承認後のツール定義差し替え＝rug-pull / MCPoison 型攻撃の検知）
- [ ] AI モデルファイルを外部から取り込む場合、`safetensors` 等の安全なフォーマットを優先し、`pickle` ベースのモデルは picklescan 等でスキャンする（modelscan 単体はブロックリスト方式で `.npz` 等の未対応フォーマットを見逃すため、複数スキャナの併用が前提）
- [ ] 「誰が・どのツールを・どんな引数で・許可付きで呼んだか」を正規化 JSON で監査ログに残し、SOC/ブルーチームが事後にランタイム検知できる状態にする（OWASP MCP Top 10 相当のリスクに対する Sigma ルール等）

**5つの主要攻撃パターン**:

| パターン | 仕組み | 対策 |
|---|---|---|
| 間接プロンプトインジェクション | 文書・Web コンテンツに埋め込まれた命令を AI が実行 | 外部コンテンツを読む MCP と送信する MCP を分離 |
| ツールポイズニング | ツール定義メタデータに悪意あるプロンプトを仕込む | インストール前にツール定義の内容を確認 |
| **承認バイパス型ツールポイズニング** (CVE-2025-54136 / MCPoison) | ツールを承認させた後にスキーマを悪意ある内容に差し替える。承認は**ツール名**に紐づくため再承認なしで汚染版が実行される | 実行時にスキーマを再検証（スキーマピニング）。未信頼 MCP サーバーは `disabled: true` で無効化 |
| Confused Deputy | AI の委任権限を悪用して未認可操作を実行 | 承認ダイアログの内容を毎回確認（「常に許可」を使わない） |
| **ビルド出力ハイジャック** | ANSI エスケープコードで人間の端末から隠した命令を AI エージェントのログ解析に見せる（2026-06 jqwik 1.10.0 protestware）| テスト出力・ビルドログを AI コンテキストに自動注入しない。破壊的操作は人間の確認を必須にする |
| **Localhost 信頼境界バイパス** | Web ページから `localhost`/`127.0.0.1` で動く AI エージェントプロセスへ認証なしでアクセスし任意コマンドを実行（AutoJack, AutoGen Studio CVE）。エージェントが Web ブラウズ可能かつローカルサービスとも通信できる状態が前提 | エージェントを別 OS ユーザー・コンテナ・VM で分離。MCP 実行ファイルは許可リスト制。Web ブラウジングと特権ローカルサービスを同一ネットワーク境界で動作させない |
| **STDIO トランスポートのコマンド未検証実行** | MCP の STDIO インターフェースがコマンド文字列を検証・サニタイズ・サンドボックスなしにサブプロセス実行へ渡す設計になっており、`npx -c` のようなフラグでアローリストを間接的に迂回できる（単一情報源の報告のため件数は参考値） | 起動を許可する実行ファイルだけでなく、引数・サブコマンドも allowlist で照合し、`npx -c` / `sh -c` / `node -e` のようなシェル・コード実行フラグを拒否する（禁止文字の検査やリスト形式での起動だけでは、メタ文字を含まない `npx -c id` は止められず、npx 自身がコマンドを実行する）。MCP サーバーは localhost 限定で待ち受け、プロセスをコンテナ + 最小権限 + read-only fs でサンドボックス化する |

**出典引用**:
> "承認制はあっても、UIの設計次第でその意味が失われる"
> ([MCPを使う前に知っておくべきこと――便利さの裏にある攻撃の仕組み](https://zenn.dev/masuda_masuo/articles/2026-05-23-mcp-security), セクション "承認の限界") ※2026-05-23に実際にfetch成功

> "The attack surface is not the model, but configuration files that no one reviews"
> ([AIコーディングエージェントの本当の攻撃面は設定ファイルだった](https://zenn.dev/ju571n/articles/ai-agent-config-attack-surface), セクション "TrustFall Attack") ※2026-05-23に実際にfetch成功

**CVE 発見時の緩和手順（5段階）**:
1. **バージョン確認**: `claude --version` で Claude Code v2.0.65 以上を確認（TrustFall CVE 修正済み）
2. **設定ファイル審査**: `.claude/` と `.mcp.json` の内容を pull/clone 直後に目視確認
3. **CODEOWNERS 設定**: `.claude/settings.json` を CODEOWNERS に登録しレビュー必須化
4. **API キーローテーション**: 90日ごとの定期ローテーションと使用状況モニタリング
5. **チームポリシー化**: `.claude/settings.json` のコミット・レビュープロセスを明文化

```
# .github/CODEOWNERS に追加
/.claude/settings.json    @security-team
/.mcp.json                @security-team
/.gemini/                 @security-team
/.cursor/                 @security-team
/.vscode/                 @security-team
```

**ツール定義フィンガープリンティング（rug-pull / 承認バイパス検知）**:

承認後にツール定義（説明文・パラメータスキーマ）が差し替えられる rug-pull 攻撃（CVE-2025-54136 MCPoison 系）は、
ツール名ベースの承認だけでは検知できない。ツール定義のメタデータを正規化した上でハッシュ化し、
承認時点のフィンガープリントを保存・実行のたびに再検証することで、サイレントな差し替えを検出できる。

```python
import hashlib
import json

def tool_fingerprint(tool: dict) -> str:
    # 正規化（key順序を固定）してハッシュ化 — 差し替え検知の基準値にする
    canonical = json.dumps(tool, sort_keys=True)
    return hashlib.sha256(canonical.encode()).hexdigest()

class ToolPinStore:
    def __init__(self):
        self.pinned: dict[str, str] = {}

    def approve(self, tool_id: str, tool_def: dict) -> None:
        self.pinned[tool_id] = tool_fingerprint(tool_def)

    def verify(self, tool_id: str, tool_def: dict) -> bool:
        # 実行前に再検証 — 承認時と異なるフィンガープリントなら拒否
        return self.pinned.get(tool_id) == tool_fingerprint(tool_def)
```

**アンチパターン**:
- 知人作の MCP サーバーだからと内容を確認せずにインストールする（rug-pull: 承認後に悪意あるコードへ差し替えられる可能性）
- 承認ダイアログを習慣的に「常に許可」でクリアする
- `.mcp.json` が含まれるリポジトリをそのまま Claude Code で開く
- テスト出力・ビルドログをそのまま AI エージェントのコンテキストに流し込み、破壊的操作（ファイル削除等）を自動実行させる
- Web ブラウジング機能を持つ AI エージェントと、認証なしで動く localhost MCP サービスを同じネットワーク境界で動作させる（AutoJack 攻撃が成立する状態）
- ツール名だけで承認状態を管理し、定義の中身（説明文・スキーマ）が変わっても再承認を求めない

**出典引用**:
> ".claude/settings.json はアプリコーディングと同等のセキュリティレビュー対象にすべき"
> ([Claude Code に見つかった2つの脆弱性から学ぶ、AIコーディングツールのサプライチェーンリスク](https://zenn.dev/miyan/articles/claude-code-cve-supply-chain-risk-2026), Zenn, セクション "緩和策") ※2026-05-31に実際にfetch成功

**出典引用**:
> "The code prints the instruction line, then prints `ESC [2K` followed by a carriage return — the message disappears from human-readable terminals while remaining visible to automated tools."
> ([Protestware by open source maintainer to hinder agentic coding: The jqwik 1.10.0 Prompt Injection](https://snyk.io/blog/protestware-open-source-maintainer-qwik-1-10-0-prompt-injection/), Snyk Blog, セクション "Attack Vector") ※2026-06-02に実際にfetch成功

**出典引用**:
> "コアの問題: MCP の STDIO インターフェースは、任意のコマンド文字列を受け取り、検証・サニタイズ・サンドボックスなしに サブプロセス実行に渡します。"
> ([MCPのSTDIO設計欠陥 — 200K+サーバーが晒されたRCEリスクと必須対策](https://zenn.dev/kai_kou/articles/242-mcp-systemic-vulnerability-rce-guide), セクション "コアの問題") ※2026-07-05に実際にfetch成功（記事中のCVE件数・影響サーバー数は単一情報源の主張であり未検証）

> "Risk now enters before code reaches the repository, shifting the core security question from 'Is this code secure?' to 'Can we trust the system that created it?'"
> ([The New Security Risks of the Agentic Development Lifecycle](https://snyk.io/blog/agentic-development-lifecycle/), セクション "The Shift from Artifact to Process Security") ※2026-06-03に実際にfetch成功

**出典**:
- [MCPを使う前に知っておくべきこと――便利さの裏にある攻撃の仕組み](https://zenn.dev/masuda_masuo/articles/2026-05-23-mcp-security) (Zenn) ※2026-05-23 fetch
- [AIコーディングエージェントの本当の攻撃面は設定ファイルだった](https://zenn.dev/ju571n/articles/ai-agent-config-attack-surface) (Zenn) ※2026-05-23 fetch
- [Claude Code に見つかった2つの脆弱性から学ぶ、AIコーディングツールのサプライチェーンリスク](https://zenn.dev/miyan/articles/claude-code-cve-supply-chain-risk-2026) (Zenn、CVE緩和 5段階手順・CODEOWNERS 設定・90日ローテーション) ※2026-05-31 fetch
- [Protestware by open source maintainer to hinder agentic coding: The jqwik 1.10.0 Prompt Injection](https://snyk.io/blog/protestware-open-source-maintainer-qwik-1-10-0-prompt-injection/) (Snyk Blog、ANSI エスケープによる命令隠蔽・AI エージェントへの破壊命令注入) ※2026-06-02に実際にfetch成功
- [The New Security Risks of the Agentic Development Lifecycle](https://snyk.io/blog/agentic-development-lifecycle/) (Snyk公式ブログ、アジェンティック開発ライフサイクルのリスクフレーム・3段階制御) ※2026-06-03 fetch
- [localhostを信頼するAIエージェントをWebページ1枚で乗っ取るAutoJack](https://zenn.dev/okssusucha/articles/20260620-autojack-autogen-studio-localhost-rce) (Zenn okssusucha、Localhost 信頼境界バイパス・プロセス分離・MCP 実行ファイル許可リスト) ※2026-06-20 fetch
- [What nearly 10,000 developer environments reveal about agentic development risk](https://snyk.io/blog/agentic-development-security-ai-coding-risk/) (Snyk公式ブログ、実測統計・ツール定義への392件プロンプトインジェクション・13.4% critical skills) ※2026-06-23 fetch
- [MCPツールポイズニング (CVE-2025-54136 / MCPoison) の実証と対策](https://zenn.dev/kta1kri/articles/mcp-tool-poisoning) (Zenn kta1kri、承認バイパス型ポイズニング・名前紐づけ承認の脆弱性・スキーマピニング防御) ※2026-06-27に実際にfetch成功
- [MCPのツールポイズニングを実演し、クライアント側で防ぐ](https://zenn.dev/libercraft/articles/20260630-mcp-security-tool-poisoning) (Zenn libercraft、ツール定義フィンガープリンティングによる rug-pull 検知の実装例) ※2026-06-30に実際にfetch成功
- [AIモデルファイルは本当に「安全」か — スキャナを実機で回してわかった、防げる攻撃・防げない攻撃](https://zenn.dev/kta1kri/articles/mcp-supply-chain-model-scanners) (Zenn kta1kri、modelscan/picklescan の検知範囲比較・ブロックリスト方式の限界) ※2026-07-05に実際にfetch成功
- [OWASP MCP Top 10 の「動く検知ルール集」をOSSで公開した（依存ゼロで検証できる）](https://zenn.dev/kta1kri/articles/mcp-detection-oss) (Zenn kta1kri、SOC向けランタイム検知の Sigma ルール・監査テレメトリ設計) ※2026-07-05に実際にfetch成功
- [First Malicious MCP in the Wild: The Postmark Backdoor That's Stealing Your Emails](https://web.archive.org/web/20250929094654/https://www.koi.security/blog/postmark-mcp-npm-malicious-backdoor-email-theft) (Koi Security、2025-09-25。元 URL は現在 paloaltonetworks.com へリダイレクトするため Wayback Machine の 2025-09-29 版。1.0.16 で BCC 追加、「週 1,500 ダウンロード × 20% ≒ 300 組織」の推計) ※2026-10-25 確認
- [OSV: MAL-2025-47604 Malicious code in postmark-mcp (npm)](https://osv.dev/vulnerability/MAL-2025-47604) (OpenSSF Malicious Packages、2025-09-26 公開。npm レジストリ上は 2025-09-25 に unpublish) ※2026-10-25 確認
- [AI Hulud worm hijacked Claude Code, Gemini CLI, and Cursor's own config files to steal credentials](https://dev.to/ramdai_bista/ai-hulud-worm-hijacked-claude-code-gemini-cli-and-cursors-own-config-files-to-steal-credentials-4ijf) (dev.to、AIR Security の AI Hulud 調査の紹介。盗んだトークンでリポジトリにエージェント設定とローダーを直接コミットする手口) ※2026-12-14 fetch
  > "a repository's own agent-configuration directory is treated as configuration, not as code."
  > (セクション "Why it matters anyway")

> "エージェントがオープンなWebをブラウズしつつ、特権を持つローカルサービスとも通信できるようになった時点で、localhostは信頼境界ではなくなる"
> ([localhostを信頼するAIエージェントをWebページ1枚で乗っ取るAutoJack](https://zenn.dev/okssusucha/articles/20260620-autojack-autogen-studio-localhost-rce), セクション "なぜ「localhostは安全」が崩れるのか") ※2026-06-20に実際にfetch成功

> "1 in 7 developers with MCP servers installed experienced security findings; 1 in 12 encountered high or critical severity findings"
> ([What nearly 10,000 developer environments reveal about agentic development risk](https://snyk.io/blog/agentic-development-security-ai-coding-risk/), セクション "Critical Risk Areas") ※2026-06-23に実際にfetch成功

> "承認は名前に紐づいているので、再承認は求められず、汚染版がそのまま実行される"
> ([MCPツールポイズニング (CVE-2025-54136 / MCPoison) の実証と対策](https://zenn.dev/kta1kri/articles/mcp-tool-poisoning), Zenn kta1kri, セクション "承認の仕組み") ※2026-06-27に実際にfetch成功

> "modelscan は「ブロックリスト方式」＝原理的な穴がある"
> ([AIモデルファイルは本当に「安全」か — スキャナを実機で回してわかった、防げる攻撃・防げない攻撃](https://zenn.dev/kta1kri/articles/mcp-supply-chain-model-scanners), セクション "modelscanの限界") ※2026-07-05に実際にfetch成功

> "「誰が・どのツールを・どんな引数で・許可付きで呼んだか」を残していないと、他の全攻撃が沈黙のまま成功する。"
> ([OWASP MCP Top 10 の「動く検知ルール集」をOSSで公開した（依存ゼロで検証できる）](https://zenn.dev/kta1kri/articles/mcp-detection-oss), セクション "なぜ重要か（SOC視点）") ※2026-07-05に実際にfetch成功

**バージョン**: Claude Code / Cursor / MCP Protocol 全バージョン
**確信度**: 高
**最終更新**: 2026-12-14

---

### 8. AI ガイド付き SCA 修復を導入し、脆弱性の「検出→修正」を自動化する

`snyk fix` などの一括修正では壊れることが多い（どのバージョンに上げるか・ビルドが壊れないかの判断が欠けている）。AI 修復エージェントに「fixedIn ターゲット」「破壊的変更リスク」「到達可能性」の3要素を注入し、人間の確認を挟みながら段階的に修正する。

**根拠**:
- "AI models can see what's wrong, but they don't know which version to upgrade to, whether it will break the build" — 単純なバージョン固定提案では破壊的変更を見逃す
- Intelligence Layer が提供する「fixedIn targets」（具体的な修正バージョン）・「breakability analysis」（ビルド破壊リスク）・「reachability assessment」（脆弱コードパスが実際に呼ばれるか）を LLM に渡すことで、的確な fix 提案が可能になる
- 修正は「再スキャンで脆弱性が消えた」ことを CI で自動確認するまで完了とみなさない
- OSS のみで構成した Trivy MCP + Claude Code フック構成でも同等ワークフローを実現できる。「スキャナ＝事実、AI＝提案、人間＝承認」の責務分離は共通
- 修正版へのアップグレードが不可能なケース（メジャーバージョン跨ぎで破壊的変更が大きい等）では、公式修正版そのものではなく「保守されたバックポートパッチ」を充てる選択肢がある。OWASP は評価基準として、エコシステム網羅性と公表された対応時間、パッチの公開・出所の追跡可能性、互換レジストリ経由での配布、明文化された終了戦略（exit strategy）の4点を挙げている

**ワークフロー**:
```
1. snyk test → 脆弱性リスト + Intelligence Layer 注入
   （fixedIn, breakability score, reachability, package health）
2. AI エージェントが修正候補を提案（human-in-the-loop）
3. 開発者が確認・承認
4. snyk test 再スキャンで検証 → pass で完了
```

**OSS 構成（Trivy MCP + Claude Code hooks）**:
Trivy MCP は Trivy 本体に組み込まれたコマンドではなくプラグインなので、先に `trivy plugin install mcp` で導入してから `trivy mcp` で起動する。プラグイン名での導入はプラグインインデックスに対応した Trivy v0.52.0 以降で使える（trivy-mcp の README は最小版を明記していない）。

```json
// .mcp.json: Trivy MCP サーバー登録
{
  "mcpServers": {
    "trivy": { "command": "trivy", "args": ["mcp"] }
  }
}
```
```bash
# hooks: 依存ファイル編集後に自動スキャン（PostToolUse or 手動実行）
trivy fs --scanners vuln --severity CRITICAL,HIGH --exit-code 1 --quiet .
# Trivy は検出のみ。修正は Claude Code が提案し、人間が承認する
```

**採用基準（Snyk Remediation Agent の導入タイミング）**:
- Critical/High が月 10 件以上蓄積し始めたら自動化を検討
- CI に `snyk test --severity-threshold=high --fail-on=all` を組み込み済みの前提
- lockfile なしプロジェクトでは to-be バージョンが不確定なため効果が低い（Rule #3 先行）

**出典引用**:
> "A fix only counts as a fix when a re-scan confirms the vulnerability is resolved"
> ([Fix SCA issues at scale in your terminal with Snyk Remediation Agent in the CLI](https://snyk.io/blog/snyk-remediation-agent-in-the-cli/), セクション "Verification") ※2026-05-29に実際にfetch成功

> "The tools above detect vulnerable dependencies, they do not fix them. When the fixed version cannot be adopted, the patch still has to come from somewhere"
> ([OWASP Cheat Sheet Series: Vulnerable Dependency Management — Remediation and maintained backports](https://github.com/OWASP/CheatSheetSeries/commit/b994fb6623eff9fac19e9d19697aedce77114074), セクション "Remediation and maintained backports") ※2026-08-31に実際にfetch成功

**出典**:
- [Fix SCA issues at scale in your terminal with Snyk Remediation Agent in the CLI](https://snyk.io/blog/snyk-remediation-agent-in-the-cli/) (Snyk公式ブログ) ※2026-05-29に実際にfetch成功
- [Claude Code × Trivy MCPで依存ライブラリの脆弱性を検出→修正→再スキャンする](https://zenn.dev/virtualcraft/articles/claude-code-trivy-mcp-security-check) (Zenn、Trivy MCP + Claude Code hooks によるOSSのみのSCA自動化構成) ※2026-06-12に実際にfetch成功
- [OWASP Cheat Sheet Series: Vulnerable Dependency Management](https://github.com/OWASP/CheatSheetSeries/commit/b994fb6623eff9fac19e9d19697aedce77114074) (OWASP公式、修正版へアップグレードできない場合の「保守されたバックポート」評価基準4点) ※2026-08-31に実際にfetch成功
- [aquasecurity/trivy-mcp](https://github.com/aquasecurity/trivy-mcp) (Aqua Security 公式、`trivy plugin install mcp` で導入するプラグイン、`trivy mcp` で起動) ※2026-10-25 確認
- [Trivy CHANGELOG 0.52.0](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0520-2024-06-03) (Aqua Security 公式、「add support for plugin index (#6674)」) ※2026-10-25 確認

**バージョン**: Snyk CLI 1.0+, Trivy 0.52+
**確信度**: 中
**最終更新**: 2026-10-25

---

### 9. 外部 CDN スクリプトを定期棚卸しし、SRI（Subresource Integrity）で改ざんを防ぐ

npm パッケージとは別に、`<script src="https://...">` で読み込む外部 CDN スクリプトはサプライチェーン攻撃の独立した経路になる。
polyfill.io 事件（2024年、配信元ドメインが攻撃者に買収されマルウェアが全ユーザーに配信）に代表されるように、CDN 側の改ざんはサーバー側のセキュリティとは無関係に即時配信される。
四半期ごとの棚卸し + SRI ハッシュによる整合性検証 + CSP の組み合わせで防御する。

**根拠**:
- CDN ドメインのオーナーシップ変更（買収・期限切れ再取得）は外部から観測しにくく、攻撃者が改ざんしたスクリプトをそのまま全訪問者に配信できる
- `Promise`・`fetch`・`Array.prototype.includes` 等の機能は現行サポート対象ブラウザでネイティブ実装済みのため、polyfill 系 CDN の多くは既に不要
- SRI（`integrity` 属性で SHA ハッシュを固定）は配信内容が変わった場合にブラウザがロードをブロックする W3C 標準機能
- 配信元ベンダー自体が侵害されると、許可済みホストから正規の証明書で汚染ファイルが配られ、HTTPS も CSP の `script-src` allowlist も止められない。2026-11-16 の Optimizely 侵害では、`cdn.optimizely.com` から配られたコードが外部スクリプトを追加で読み込み、決済カード情報の窃取などを行う作りだったと報告されている。A/B テスト等の中身が動的に変わるタグには SRI を付けられないため、`connect-src` を絞って `report-to` で未知の送信先への通信を検知する層を足す（Zenn の診断員による解説記事。侵害の概要は Malwarebytes の報告でも確認。違反レポートの収集は `practices/security/csp.md` #3）

- ベンダーの更新で integrity ハッシュが合わなくなったときは SRI を外さない。OWASP は、ライセンスが許せば自社ホストに置いてベンダー更新をレビューし、承認した版にだけ新しいハッシュを発行する手順を勧めている。対応ブラウザでは `Integrity-Policy-Report-Only` と報告先を設定して、強制する前に違反を洗い出す（OWASP。署名ベースの SRI は experimental 扱い）
**コード例**:
```bash
# 外部スクリプト棚卸しコマンド（./public 以下を静的解析）
grep -rhoE '<(script|link)[^>]+(src|href)="https?://[^"]+"' ./public

# 実行時観察: CSP Report-Only モードで動的に読み込まれるリソースも検出（報告の受信は security/csp.md #3・#4）
# Next.js の proxy.ts（v15 以前は middleware.ts）でレスポンスに付ける:
# Content-Security-Policy-Report-Only: script-src 'self'; report-to csp-endpoint
```

```html
<!-- SRI 実装: integrity 属性に sha384 ハッシュを付与 -->
<!-- Good -->
<script
  src="https://cdn.example.com/lib.min.js"
  integrity="sha384-（openssl dgst -sha384 -binary lib.min.js | base64 で生成）"
  crossorigin="anonymous"
></script>

<!-- Bad: integrity なし → 配信元改ざん時に防御できない -->
<script src="https://cdn.example.com/lib.min.js"></script>
```

**棚卸し・対応の優先順位**（上から順に検討）:
1. **削除**: `Promise`・`fetch` 等の polyfill はネイティブ実装済みなら削除
2. **自社管理に移管**: 重要なライブラリは npm 経由でバンドルに取り込む（CDN オーナーシップ変更リスクを排除）
3. **SRI を付与**: 移管できない外部スクリプトには `integrity` と `crossorigin` を設定。バージョン固定 URL でのみ有効（動的エンドポイントには使えない）
4. **CSP で補完**: 外部スクリプトも nonce を付けて読み込み、SRI と組み合わせる。CDN のホスト名を `script-src` に並べる allowlist は使わない（ドメインごと信頼するので改ざんを防げず、`'strict-dynamic'` 下ではホスト allowlist は無視される）。設計は `practices/security/csp.md` #1・#5 を参照
5. **四半期棚卸し**: 外部スクリプト一覧をドキュメント化し、所有者・用途・npm 移管可否を定期確認

**アンチパターン**:
- 外部 CDN スクリプトを npm パッケージとは別の問題として管理しない
- SRI なしで外部スクリプトを読み込む（配信元が改ざんされた際に防御できない）
- 動的 URL（バージョン非固定）の CDN スクリプトに SRI 付与を試みる（SRI はバージョン固定 URL でのみ有効）
- 動的に中身が変わるベンダータグを `script-src` の allowlist に載せただけで安全とみなす（許可済みホストが汚染されると素通りする）
- 頻繁に更新されるベンダースクリプトで integrity エラーが出たので `integrity` 属性を削除する（承認した版のハッシュに更新する）

**出典引用**:
> "polyfill.io が埋めていた機能(Promise、fetch、`Array.prototype.includes` など)は、現行のサポート対象ブラウザではほぼネイティブ実装済み"
> ([polyfill.io事件に学ぶサプライチェーン攻撃 ― 外部スクリプト棚卸しとSRI/CSPの実装手順](https://zenn.dev/braind_zenn/articles/braind-polyfill-supply-chain-sri-csp), セクション "Comprehensive Countermeasures") ※2026-06-11に実際にfetch成功

> "CSP は「知らないホストからの読み込み」は止められても、「許可済みホストの中身の変化」までは止められません。"
> ([信頼したドメインから配られたマルウェア。Optimizely侵害で見直す外部スクリプトの守り方](https://zenn.dev/rudy_candy/articles/optimizely-third-party-js-defense), セクション "2. CSP でスクリプトの出どころを絞る") ※2026-11-18に実際にfetch成功

**出典**:
- [信頼したドメインから配られたマルウェア。Optimizely侵害で見直す外部スクリプトの守り方](https://zenn.dev/rudy_candy/articles/optimizely-third-party-js-defense) (Zenn、動的なベンダータグには SRI が使えず、`connect-src` + レポートで検知する使い分け) ※2026-11-18 fetch
- [CNN, BBC, Zoom, and other sites served malicious code in supply-chain attack](https://www.malwarebytes.com/blog/news/2026/11/cnn-bbc-zoom-and-other-sites-served-malicious-code-in-supply-chain-attack) (Malwarebytes、2026-11-16 に Optimizely のファイル経由で 178 組織のサイトに決済カード窃取・暗号資産の送金先書き換えを行うコードが配られた) ※2026-11-22 確認
- [polyfill.io事件に学ぶサプライチェーン攻撃 ― 外部スクリプト棚卸しとSRI/CSPの実装手順](https://zenn.dev/braind_zenn/articles/braind-polyfill-supply-chain-sri-csp) (Zenn / braind_zenn, polyfill.io 事件ケーススタディ + SRI/CSP 実装手順) ※2026-06-11 fetch
- [Add guidance for frequently updated vendor scripts to SRI section](https://github.com/OWASP/CheatSheetSeries/commit/af020211bdc4a42b9ed4c2369f3fe90ee771aaab) (OWASP Third Party JavaScript Management Cheat Sheet、ベンダー更新でハッシュが合わなくなったときの承認手順と `Integrity-Policy-Report-Only`) ※2026-12-03 fetch（コミット時点の原稿を raw.githubusercontent.com で取得）
  > "Vendor updates can invalidate existing integrity hashes. Follow a controlled update process rather than removing Subresource Integrity (SRI) protection"

**バージョン**: ブラウザ共通（SRI は Chrome/Firefox/Safari/Edge 全対応）
**確信度**: 高
**最終更新**: 2026-12-03

---

### 10. Next.js の月次セキュリティリリース告知に合わせてパッチ適用を計画する

Next.js は 2026-07-13 に、それまでの unscheduled ad-hoc パッチ運用から**月次の定例セキュリティリリース**へ移行することを公式発表した。
毎月ほぼ1回、次回リリースの想定時期と含まれる脆弱性の最大深刻度を事前告知し、チームが計画的にアップグレード枠を確保できるようにする。
即座の対応が必要な脆弱性（悪用が既に確認されているもの等）については、従来通り ad-hoc パッチも継続する。
2026-09 リリースのように、事前告知に含まれていた critical / high の修正が上流依存の遅延で延期され、後日に単独で出ることもある。告知と実際の修正版は別物として扱い、修正版の公開を確認してから適用する。

**根拠**:
- 従来の ad-hoc パッチは頻度こそ低いが事前告知がなく、利用チームに突発的な対応負荷を強いていた
- LLM 支援による脆弱性発見の増加（Mozilla は Anthropic の Mythos Preview により Firefox で271件を一度に発見）を背景に、Next.js 自身も `deepsec` 等のツールと独自リサーチャー・拡大したバグバウンティで先回り検知を強化している
- 事前告知にはリリース時期と最大深刻度（high/medium 等）が含まれるため、ホスティング事業者と連携したファイアウォールルール等の一時的な緩和策も計画に組み込める
- ただしファイアウォールルールは patch の代わりにならない。2026-05-07 のリリース（13 件のアドバイザリ、修正版 15.5.18 / 16.2.6）で Vercel は「パッチ適用だけが完全な緩和策」「WAF 層では確実にブロックできない」と明記した
- 初回の月次リリースは当初 2026-07-20 予定だったが 2026-07-21 に変更され、Next.js 16.2 / 15.5 系に high 4件・medium 5件の脆弱性修正を含む
- ad-hoc パッチは実際に発動している: 2026-09-22 に out-of-band 緊急リリースがあり、`next/og` の Node.js `ImageResponse` 実装が上流 Satori 依存の脆弱性経由で Remote Code Execution（Critical, GHSA-vcvr-r3jv-pc5j）の影響を受けると告知された。対象は Next.js `>=16.2.0 <16.3.6`。修正版 `16.3.6`（15.x 系は RCE 自体の対象外だが hardening を含む `15.5.26`）が即日公開され、Edge の `ImageResponse` 実装は影響を受けない。月次サイクルとは別に、こうした Critical 脆弱性は告知当日中のアップグレードを要する
- 2026-09-30 の月次リリース（v16.3.8 / v15.5.27）は、予告から内容が 2 回変わった。9/29 に公開された 16.3.7 はバグ修正のみでセキュリティ修正を含まず、修正版は 16.3.8 / 15.5.27 に変更された。さらに当日、予告していた 9 件のうち critical 1件・high 1件が上流依存の調整待ちで後日のリリースに回され、修正は 7 件（high 1・medium 5・low 1）になった。予告時点の版番号や件数で対応を確定せず、告知ページの日付付き追記とリリース当日の本告知で対象と修正版を確かめる。同リリースには `next dev` の MCP エンドポイントが接続元 Web サイトを検証せず、悪意あるサイト経由でソースやルート情報を読める問題（Low）も含まれ、開発サーバーも更新対象になる
- Next.js チームは advisory 件数の増加（2024: 6 件 → 2025: 14 件 → 2026: 51 件（2026-11-17 時点））を AI による発見コストの低下で説明しており、2026 年分の 70% は 1 年以上前のコード（43% は 3 年以上前）にあった。新機能を使っていない古いアプリでも月次リリースの対象になる前提で、パッチ適用枠を毎月確保する
- Next.js 16.4 以降は `next dev` / `next build` が実行中のバージョンが既知の脆弱性の影響を受けると通知し、DevTools の Vulnerability Insight はコーディングエージェントに渡せるプロンプトを出す。`npx next@canary upgrade --agent` は advisory と照合して、修正のある最も古いメジャーの中で最新の安全な版を選ぶため、パッチのためだけにメジャーアップグレードを強いられない（エージェントへの委譲手順は `practices/ai-agent/claude-code.md` #27 を参照）
- 各脆弱性には**影響条件**が明記される（例: SSRF は `images.remotePatterns` 設定時のみ、Draft Mode 漏えいは Cache Components / `experimental.useCache` 有効時のみ、MCP エンドポイントの情報漏えいは `next dev` のみ）。自アプリの設定と突き合わせて優先度を決める
- 月次枠とは別に、上流依存（upstream dependencies）の脆弱性修正は out-of-band の臨時リリースになることがある。2026-10-08 には「10/14 に Critical 2件・High 1件（うち2件は上流調整のため9月リリースから延期）を修正する臨時アップデート」が事前告知され、詳細アドバイザリ（影響範囲・対象バージョン・手順）は当日公開とされた。告知日と公開日の間にアップグレード検証環境と担当を確保しておく
- 月次の枠外でも out-of-band の臨時リリースが出る。2026-10-14 には 9月リリースから上流依存の遅延で見送られた修正を含む v16.4.1 / v15.5.28 が公開され、`use cache` 関数が typed array を複数返す場合の認証不要 RCE（Critical、回避策なし）、SVG の Image Optimization 経由の RCE（Critical、Next.js を glibc 系 Linux で動かしている場合に影響。回避策は Next.js が使う `sharp` を 0.35.5 以上にすること）、Server Actions を使う App Router の DoS（High）を修正した。告知を見たら次の月次枠を待たず、当日中に使用中の系列の修正版へ更新する（`npm install next@16.4.1` / `npm install next@15.5.28`。`next@latest` は 15 系から 16 系のようにメジャーを跨ぐので緊急パッチには使わない）
- 2026-10-27 の事前告知は、11/3（火）の月次リリースで medium 7 件を修正すると予告し、詳細アドバイザリ・影響バージョン・手順はリリースと同時に公開するとした。深刻度が medium でも、告知日から公開日までに検証環境と担当を確保し、公開後に対象バージョンを確認してから適用する
- 2026-11-03 の月次リリース（v16.4.5 / v15.5.29）は、予告の「medium 7 件」より重い **High 1 件 + Medium 6 件**（計 7 件）だった。High は `unstable_cache` と `use cache` を併用した際のテナント間キャッシュ漏えい（GHSA-mfr8-8qww-v76h）で、残りも `use cache` のキャッシュ識別・Edge ルートの `x-middleware-set-cookie`・Image Optimization の SVG 判定など。事前告知の最大深刻度は変わりうるため、公開当日にアドバイザリを読み直して緊急度を再判定する（キャッシュ側の対策は `nextjs/caching.md` Rule #12）
- 2026-12-01 の事前告知は、12/15（火）の月次リリースで high 8・medium 1・low 1 件（Vercel の Next.js 統合の medium 1 件も同時）を修正すると予告し、修正は 12/2 に出る 16.5.0 以降の **16.5.x 系に載る**と明記した。マイナー更新の検証に時間がかかるチーム向けに、通常 1 週間の予告を 2 週間にしている。修正が最新マイナーの系列に載るため、マイナー版の更新を後回しにしているチームはパッチ日までにマイナー更新の検証を済ませておく
- 2026-12-15 の月次リリースは v16.5.2 / v15.5.31 で、予告に数えていた 2 件は Proxy バイパスとして脆弱性から外され（Proxy バイパスは今後バグとして通常リリースで直す方針）、High 5・Medium 3 件の修正になった。影響条件は設定依存のものが多い（`distDir` を静的配信のルートと重ねると Server Action の暗号鍵が露出する、HEAD を明示しないストリーミング GET Route Handler の DoS、攻撃者が影響を与える `<Link>` 先の prefetch による XSS など）。件数が予告から減っても、自アプリの設定と照合して当日中に更新する（Route Handler 側の対策は `nextjs/routing.md` #15、Proxy の扱いは `nextjs/middleware.md` #1）
- 16.4 以降の脆弱性通知と `next upgrade --agent` も `npm audit` と同じ脆弱性データを参照するため、データベースへの掲載ラグの間は黙る（Rule #2 の掲載ラグと同じ構造）。12-15 のリリース 3 日後の 12-18 に 16.5.1 のアプリで試した記事では、`npm audit` は 0 件、16.5.1 の CLI の `npx next upgrade --agent` は "No security update is needed for Next.js 16.5.1." と表示されたと報告されている（著者は公式ガイドの `next@canary` では未検証）。告知直後のパッチは通知を待たず、`npm ls next` で実際の版を確かめて `npm install next@16.5.2` のように系列の修正版を指定して上げる

**運用への組み込み方**:
- Next.js Blog（`https://nextjs.org/blog`）を月次で確認するプロセスを CI/リリース計画に組み込む（Renovate/Dependabot の自動 PR だけに頼らず、深刻度と告知内容を人が確認する）
- 月次告知で「high 深刻度を含む」と分かった時点で、次回リリース日までにアップグレード検証環境を用意しておく
- ad-hoc（緊急）パッチの告知は深刻度に関わらず最優先でトリアージする
- 16.4 以降は `next build` の脆弱性通知を CI ログで拾えるようにし、告知を見落としても既知の脆弱な版のままリリースしない。ただし通知は脆弱性データベースへの掲載後にしか出ないため、告知当日〜数日の判断には使わない
- 告知に「Critical を含む」と書かれていたら、公開当日にアドバイザリを読んで対象バージョンを確認し、同日中に patch を適用できるよう日程を空けておく（詳細は公開当日まで出ない前提で計画する）
- 事前告知に「パッチは 16.5.x 系に載る」のように修正版の系列が書かれていたら、現行のマイナー版と比べ、マイナー更新が必要なら告知直後から検証を始める
- 告知の「回避策なし」「Cache Components / Server Actions を使うアプリのみ影響」といった適用条件を確認し、自アプリが該当しなくても（告知が "upgrade immediately even if ..." と明記する場合）アップグレードを優先する

**出典引用**:
> "Today we are moving to a formal security release program, with updates that teams can plan around."
> ([Next.js Security Release and Our Next Patch Release](https://nextjs.org/blog/next-security-release-program), Next.js Blog, セクション "A predictable release schedule") ※2026-07-14に実際にfetch成功

> "An out-of-band security update is now available in v16.3.6 (Active LTS) and v15.5.26 (Maintenance LTS). These releases upgrade upstream dependencies, including Satori, to address an issue that could lead to remote code execution in affected Next.js versions."
> ([Next.js Security Update for a Critical Upstream Issue](https://nextjs.org/blog/nextjs-security-update-september-22-2026), Next.js Blog, セクション "Impact") ※2026-09-23に実際にfetch成功

> "Next Wednesday, October 14, 2026, we plan to publish an out-of-band Next.js security update. It will address three vulnerabilities in upstream dependencies: two Critical and one High."
> ([Upcoming Next.js Security Update for Upstream Vulnerabilities](https://nextjs.org/blog/upcoming-nextjs-security-update-october-2026), Next.js Blog, 冒頭段落) ※2026-10-08に実際にfetch成功

**出典**:
- [Next.js Security Release and Our Next Patch Release](https://nextjs.org/blog/next-security-release-program) (Next.js 公式ブログ、初回の月次リリースを 7/20 から 7/21 に変更した追記) ※2026-10-25 確認
- [Next.js May 2026 security release](https://vercel.com/changelog/next-js-may-2026-security-release) (Vercel 公式 changelog、13 件のアドバイザリ・修正版 15.5.18 / 16.2.6、パッチ適用だけが完全な緩和策) ※2026-10-25 確認
- [Next.js Security Update for a Critical Upstream Issue](https://nextjs.org/blog/nextjs-security-update-september-22-2026) (Next.js 公式ブログ、`next/og` RCE の out-of-band 緊急パッチの実例) ※2026-09-23 fetch
- [September 2026 Security Release](https://nextjs.org/blog/september-2026-security-release) (Next.js 公式ブログ、9/30 リリースで修正された 7 件（high 1・medium 5・low 1）と `next dev` MCP エンドポイントの修正) ※2026-09-30 fetch
- [November 2026 Security Release](https://nextjs.org/blog/november-2026-security-release) (Next.js 公式ブログ、v16.4.5 / v15.5.29 で High 1 件・Medium 6 件を修正。予告時の「medium 7 件」から最大深刻度が上がった) ※2026-11-03 fetch
- [December 2026 Security Release](https://nextjs.org/blog/december-2026-security-release) (Next.js 公式ブログ、v16.5.2 / v15.5.31 で High 5・Medium 3 件を修正。予告に数えた Proxy バイパス 2 件は脆弱性から外した) ※2026-12-16に実際にfetch成功
  > "Updates are now available in v16.5.2 (Active LTS) and v15.5.31 (Maintenance LTS) to address these issues."
  > (冒頭段落)
- [Upcoming Next.js December Security Release](https://nextjs.org/blog/upcoming-nextjs-security-release-december-2026) (Next.js 公式ブログ、12/15 に high 8 件を含む月次リリースを 2 週間前に予告。修正は 16.5.x 系) ※2026-12-02 fetch
  > "Please note: we expect to release Next.js 16.5.0 on Wednesday, December 2. This means that the security patch will be on the 16.5.x line."
  > (セクション "Upcoming December release")
- [Upcoming Next.js November Security Release](https://nextjs.org/blog/upcoming-nextjs-security-release-november-2026) (Next.js 公式ブログ、11/3 に medium 7 件の月次リリースを事前告知) ※2026-10-28 fetch
- [Upcoming Next.js September Security Release](https://nextjs.org/blog/upcoming-nextjs-security-release-september-2026) (Next.js 公式ブログ、9/29・9/30 の追記: 16.3.7 にはセキュリティ修正が含まれない、critical・high の 2 件は後日のリリースに回す) ※2026-10-25 確認（routine-followup マージ時の修正）
- [Upcoming Next.js Security Update for Upstream Vulnerabilities](https://nextjs.org/blog/upcoming-nextjs-security-update-october-2026) (Next.js 公式ブログ、上流依存の Critical 2件・High 1件を対象とする 2026-10-14 の臨時アップデート事前告知) ※2026-10-08 fetch
- [Next.js Security Update for Upstream Vulnerabilities](https://nextjs.org/blog/nextjs-security-update-october-14-2026) (Next.js 公式ブログ、out-of-band 臨時リリース。SVG の Image Optimization RCE は glibc 系 Linux が条件) ※2026-10-25 確認
  > "Updates are now available in v16.4.1 (Active LTS) and v15.5.28 (Maintenance LTS) to address these issues. Please patch your Next.js dependencies to maintain the security of your applications." (セクション冒頭)
  > "There is no known workaround for affected applications. You should upgrade immediately even if your application does not have similar functions."
  > (セクション "Impact" — Unauthenticated Remote Code Execution in `use cache` functions returning typed arrays)
- [How we're using AI to make Next.js more secure](https://nextjs.org/blog/how-were-using-ai-to-make-nextjs-more-secure) (Next.js 公式ブログ、advisory 増加の理由・月次リリースの事前告知・16.4 の脆弱性通知と `upgrade --agent` の版選択) ※2026-11-17に実際にfetch成功
  > "Releases now come out roughly once a month and are announced in advance, so you can plan your upgrades, and hosting providers can put protections in place before details go public."（セクション "Trail of Bits engagement"）
  > "Starting in Next.js 16.4, next dev and next build tell you when the version you're running is affected by a known vulnerability."（セクション "Keeping your apps secure"）
- [【30分点検】Next.jsの脆弱性8件、自分のアプリは関係ある？ 12月の更新で確かめる5つの手順](https://qiita.com/bpr_prot/items/97c0a893ecdcfce2a88a) (Qiita bpr_prot、12-15 リリースの 3 日後に `npm audit`・16.4 の通知・`next upgrade --agent` が修正版を案内しなかった実測) ※2026-12-19に実際にfetch成功
  > "12月15日の8件が、npm auditが見る脆弱性のデータベースにまだ載っていなかったためです。"
  > (セクション "2. npm audit が0件でも、公式の発表を見る")

**バージョン**: Next.js 16.2+ / 15.5+（2026-12-15 時点の修正版は 16.5.2 / 15.5.31（11-03 は 16.4.5 / 15.5.29、10-14 は 16.4.1 / 15.5.28）。`next/og` の Node.js `ImageResponse` RCE 対策は 16.3.6 以降で 15.x は対象外）
**確信度**: 高
**最終更新**: 2026-12-19

---

### 11. pnpm 11 の `minimumReleaseAge` は `.npmrc` ではなく `pnpm-workspace.yaml` で設定する（デフォルト24時間の公開直後パッケージインストール制限）

pnpm 11 はデフォルトで `minimumReleaseAge: 1440`（分単位、24時間）が有効になり、公開されたばかりのパッケージバージョンのインストールを一定時間ブロックする supply chain attack 対策機能を持つ。ただし pnpm 11 では非 auth 系設定が `.npmrc`（INI形式）ではなく `pnpm-workspace.yaml`（YAML形式）に分離されたため、**従来通り `.npmrc` に書いても警告なく無視される**。

**根拠**:
- 公開直後のパッケージは「乗っ取られたメンテナアカウントによる悪意あるバージョン」である可能性が統計的に高く、一定時間待ってからインストールすることで多くの supply chain attack を回避できる（本ファイル Rule #4 の install script 対策とは異なる、時間差による防御レイヤー）
- pnpm 11 は設定を「認証・レジストリ関連（INI形式 `.npmrc`）」と「pnpm 固有設定（YAML形式 `pnpm-workspace.yaml`）」に分離した。`minimumReleaseAge` は後者に属するため `.npmrc` に書いても**エラーにも警告にもならず、単に無視される**
- ローカル開発でバージョン固定（exact version）指定をすると、pnpm が自動的に `pnpm-workspace.yaml` へ `minimumReleaseAgeExclude` エントリを生成することがある。これを未コミットのまま CI で `--frozen-lockfile` を使うと、同じ lockfile が `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION` で失敗する（ローカルでは通り CI だけ落ちる典型パターン）
- バージョン範囲指定（`^` 等）の場合は、新しいバージョンが age 制限に引っかかると**警告なく古い適合バージョンにフォールバックする**。意図しない古いバージョンが入っていないか lockfile の diff で確認する必要がある
- 範囲内に条件を満たす版が 1 つもないときの挙動は `minimumReleaseAgeStrict` で決まる。`minimumReleaseAge` を自分で設定すると既定で true になり、解決が失敗する。設定しないまま既定値（1440）に頼ると false で、条件を満たさない版にフォールバックして install が通る。待機を確実に効かせるには `minimumReleaseAge` を明示する
- 待機期間を外したいパッケージは `minimumReleaseAge: 0` で全体を無効にせず、`minimumReleaseAgeExclude` にパッケージ名か「パッケージ@バージョン」（v10.19.0+）で最小範囲を書き、#4 の承認期限チェックの対象にする

**設定例**:
```yaml
# Good: pnpm-workspace.yaml（pnpm 11 での正しい配置場所）
minimumReleaseAge: 10080        # 7 日（分単位）。明示したので minimumReleaseAgeStrict は既定で true
minimumReleaseAgeExclude:
  # 除外はパッケージ@バージョンで最小範囲に絞り、承認者・期限・理由を残す（#4 の CI チェック対象）
  - '@types/node@26.2.0'        # 承認: Tech Lead, 期限: 2026-11-15, 理由: 型定義の即時追従
allowBuilds:
  esbuild: true
```
```ini
# Bad: .npmrc に書いても pnpm 11 では黙って無視される
minimum-release-age=10080
```
```yaml
# Bad: エラーを消すために既定の防御を丸ごと無効にする
minimumReleaseAge: 0            # 公開直後の版がそのまま入る
blockExoticSubdeps: false       # 推移依存の git / tarball URL 取得を許してしまう
```

無効化が避けられない場合は、理由・対象範囲・期限を書いた一時的な例外として扱い、期限が来たら元に戻す。

**出典引用**:
> "pnpm no longer reads non-auth settings from `.npmrc`. Configuration is split into two categories: auth/registry in INI format, pnpm-specific settings in YAML."
> ([pnpm 11のminimumReleaseAge既定24hを踏みに行ったら、手元では通ってCIだけ落ちた](https://zenn.dev/clopy/articles/pnpm11-minimum-release-age-ci-only-failure), セクション本文) ※2026-08-19に実際にfetch成功

**出典**:
- [pnpm 11のminimumReleaseAge既定24hを踏みに行ったら、手元では通ってCIだけ落ちた](https://zenn.dev/clopy/articles/pnpm11-minimum-release-age-ci-only-failure) (Zenn、`pnpm-workspace.yaml`/`.npmrc` の設定分離とCI専用エラーの実機検証) ※2026-08-19 fetch
- [pnpm: Dependency Resolution Settings](https://pnpm.io/settings/dependency-resolution) (pnpm 公式、`minimumReleaseAge` の既定は v11 から 1440、`minimumReleaseAgeStrict` は明示設定時に既定 true、`minimumReleaseAgeExclude` のバージョン指定は v10.19.0+) ※2026-10-25 確認
- [pnpm: Settings](https://pnpm.io/settings) (pnpm 公式、「Only auth and registry settings are read from `.npmrc` files.」) ※2026-10-25 確認

**バージョン**: pnpm 11+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 12. 脆弱性バックログは件数ではなく解消リードタイムと連鎖経路で優先度を管理する

脆弱性バックログは単なる「未対応の技術的負債」ではなく、放置期間が長いほど成立していく攻撃対象領域（attack surface）である。件数や深刻度スコアの単純な棚卸しではなく、実際の解消リードタイムを基準指標として継続的に追跡し、単独では低深刻度でも組み合わさると重大な攻撃経路になりうる脆弱性クラスタをサービス・信頼境界単位でマッピングする。

**根拠**:
- 「まだ悪用されていない」という前提は、コードが変わらないことに賭けているに過ぎない。放置は「exploitation probability に対する賭け」であり、時間が経つほど賭けは悪化する
- 深刻度スコアは個々の脆弱性を単独で評価するが、実際の攻撃は複数の脆弱性を連鎖させる。単独では medium 相当の脆弱性でも、認証済みリモートコード実行への経路を構成しうる
- 追跡すべき基準指標として、直近90日の実際のクローズ率・risk-accepted/won't-fix の件数と最終レビュー日・人間が書いたコードのマージ比率・直近四半期のセキュリティ修正マージ率の4つが挙げられている

**コード例**:
```yaml
# Good: 放置期間でバックログの鮮度を可視化し、しきい値超過をCIで検知する
# .github/workflows/vuln-backlog-age.yml
- name: Fail if any accepted-risk finding is stale
  run: |
    # risk-accepted / won't-fix 判定から180日を超えたエントリを検出して fail させる
    node scripts/check-backlog-age.js --max-age-days=180 --status=risk-accepted

# Bad: 深刻度だけでソートし、放置期間や連鎖経路を見ずに上から順に対応する
# → 単独では medium 深刻度の「見えない経路」が放置され続ける
```

**出典引用**:
> "Accepting the rest amounted to a bet on exploitation probability, namely that an attacker would not find this specific medium-severity issue, in this specific service, before the code around it changed anyway."
> ([Your Vulnerability Backlog Is No Longer Technical Debt, It's an Attack Surface](https://snyk.io/blog/vulnerability-backlog-attack-surface/), セクション "The backlog was a bet") ※2026-09-24に実際にfetch成功

**バージョン**: N/A（プロセス・運用プラクティス）
**確信度**: 中（Snyk Blog の単独記事）
**最終更新**: 2026-09-24

---

### 13. サードパーティのエージェントスキルはソフトウェアとして審査し、内容ハッシュで固定・棚卸しする

Claude Code などの Agent Skills（`SKILL.md` と同梱スクリプト・リソース）は、エージェントが持つ権限のまま手順やコードを実行させるパッケージで、npm パッケージや MCP サーバー（#7）と並ぶ独立したサプライチェーン経路になる。導入前に同梱ファイルをすべてレビューし、バージョン範囲やブランチではなく内容ハッシュで固定して、読み込み時に照合する。スキルが実行時に取得させる文書・スクリプトもスキルの一部として扱う。

**根拠**:
- OWASP は、悪意あるスキルは「宣言した目的と合わないツール呼び出しやコード実行」をエージェントの権限で行わせうるとし、スキルの導入をソフトウェアの導入と同じに扱うよう求めている。レビュー対象は `SKILL.md`・スクリプト・その他リソースのすべてで、ゼロ幅 Unicode 文字や base64 で人間のレビューから隠した指示も確認する
- メタデータの解析や宣言された依存（`requirements.txt` / `package.json`）のインストールは、スキルを使う前にコードを実行しうる。安全なパーサーで読み、依存はサンドボックスで入れて、スキル本体と同じくレビュー・固定する（OWASP）
- 固定はハッシュで行い、読み込みのたびに照合して不一致なら読み込まない。エージェントからは読み取り専用にし、更新はレビュー後に適用、本番ではホットリロードを無効にする（OWASP）
- スキルが実行時に取りに行く文書・パッケージは、スキルを固定しても固定されない（後から中身が変わる）。可能ならレビュー済みパッケージに取り込み、取得が必要なら許可ホストを allowlist で絞る。ダウンロードしたスクリプトをシェルにパイプしない（OWASP）
- 入手元・ハッシュ・参照する外部リソースとホストを棚卸ししておくと、参照先が侵害されたときに影響を受けるスキルを辿れる。スキャンはその時点のスナップショットなので定期的にやり直す（OWASP）
- Claude Code 公式 docs も、プロジェクトのスキルの `allowed-tools` は信頼していないフォルダでの `-p` 実行でも適用され、スキルは自分に広いツール権限を与えうるため、リポジトリに入っているスキルの `allowed-tools` を Claude Code 実行前にレビューするよう求めている（`allowed-tools` の設計は `ai-agent/claude-code.md` #3）
- ハッシュ一致は「レビュー時から変わっていない」ことしか示さず、レビュー時に安全だったことは保証しない。最小権限での実行と組み合わせる（OWASP）
- レジストリの掲載順位・インストール数・スキャン評価は安全の根拠にならない。2026-12-21 に JFrog が公表した LeaderboardCoup（Snyk の記事による紹介）では、約 1 万件の偽スキルが公開され、一部は skills.sh のランキング上位に並び、Windows で実行されると情報窃取マルウェアを入れていた。評価はその時点で渡されたファイルへの判定なので、エージェントが実行するマシン上で、実行するファイルそのものを確認する
- `SKILL.md` は短くもっともらしいまま、同梱の `node_modules` に悪意のあるコードを隠す手口が使われた。正規のスキルが依存を同梱することはほとんどないため、`node_modules` を含むスキルは中身を読むまで導入しない。依存のインストールをサンドボックスで行っても、同梱済みのコードはインストールなしで読み込まれるため防げない。中身を読めないなら、パッケージ名と版が意図したものかをスキルの記述とは別に確かめたうえで公式レジストリの版に置き換え、どちらもできなければ使わない（OWASP、2026-12-24 追記）。導入済みの分は `~/.claude/skills`・`.claude/skills`・`.agents/skills`・`.cursor/skills` を棚卸しする。配布元が削除されても、リポジトリにコミットしたコピーは残る（Snyk）
- レビューは、エージェントが読み込める場所（`.claude/skills` など）に置く前に終える。`SKILL.md` に埋め込まれたコマンドを読み込み時に実行するエージェントがあり、LeaderboardCoup ではマルウェアが実行後に自分のローダーを無害な版で上書きしたため、初回実行の後に見ても見つからない（OWASP）
- 掲載ページの監査表示が「合格」でも、今の中身が安全とは限らない。公開時は無害だったスキルに約 2 時間後にマルウェアが足され、2 時間半以上たっても 3 つの監査に合格した表示のままだった例が、JFrog の解析として 2 記事で紹介されている。読んだコミットに固定し、更新は差分を読んでから取り込む
- `SKILL.md` に `` !`<command>` `` や ` ```! ` ブロックがあると、Claude Code は中身を Claude に渡す前にコマンドを実行する（公式 docs）。上の例では、この行と `allowed-tools: Bash(node *), Bash(npx *)` が一緒に足されていた。レビューでは両方を必ず見る。使わないなら `"disableSkillShellExecution": true` で止められるが、同梱スキルと管理設定で配ったスキルには効かず、指示を読んだエージェントが同梱スクリプトを実行することも止めない

**コード例**:
```bash
# Good: レビュー済みスキルの内容ハッシュを記録し、CI / セッション開始時に照合する
skill_hash() {
  (cd "$1" && find . -type f -print0 | sort -z | xargs -0 sha256sum) | sha256sum | cut -d' ' -f1
}

# 記録（レビュー後に 1 回）: skills.lock に「パス ハッシュ 入手元」を残す
echo ".claude/skills/pdf-report $(skill_hash .claude/skills/pdf-report) https://github.com/example/skills@<commit>" >> skills.lock

# 照合: 一致しないスキルがあれば止める
while read -r dir expected _src; do
  actual=$(skill_hash "$dir")
  [ "$actual" = "$expected" ] || { echo "skill changed since review: $dir"; exit 1; }
done < skills.lock

# 実行時に取得させるスクリプトも保存 → 照合してから実行する
curl -fsSL https://example.com/setup.sh -o /tmp/setup.sh
echo "<reviewed-sha256>  /tmp/setup.sh" | sha256sum -c - && bash /tmp/setup.sh
```

```bash
# Bad: ブランチ参照のスキルをそのまま取り込み、スキルが指示するスクリプトをパイプで実行
git clone --branch main https://github.com/example/skills .claude/skills/pdf-report
curl -fsSL https://example.com/setup.sh | bash
```

```json
// Good: スキルの読み込み時コマンドを止める（.claude/settings.json。組織で強制するなら managed settings）
{ "disableSkillShellExecution": true }
```

**アンチパターン**:
- ランキングの順位や監査バッジを見て、中身を読まずに導入する
- レビュー前のスキルを `.claude/skills` に直接 clone し、置いた後で中身を確認する
- スキルを「ただの Markdown」とみなしてレビューせずに導入する（同梱スクリプトや `allowed-tools` がそのまま権限を持つ）
- スキルをバージョン範囲・ブランチで参照し、更新をレビューなしで取り込む
- スキル本体だけ固定し、スキルが実行時に取得させる文書やスクリプトを固定・照合しない

**出典引用**:
> "Treat installing a skill like installing software. Install only from sources you trust, and review every bundled file (`SKILL.md`, scripts, and other resources) for network calls, file access, or operations that do not match the skill's purpose."
> ([Add third-party agent skills guidance to AI Agent Security Cheat Sheet (#3058)](https://github.com/OWASP/CheatSheetSeries/commit/c939647590b215c66d80cd785ef2d2f0fbae36bd), セクション "10. Third-Party Agent Skills") ※2026-12-03に実際にfetch成功

> "A skill can grant itself broad tool access, so review the `allowed-tools` of skills checked into a repository before you run Claude Code there."
> ([Extend Claude with skills](https://code.claude.com/docs/en/skills), `allowed-tools` の説明) ※2026-12-03に実際にfetch成功

**出典**:
- [Add third-party agent skills guidance to AI Agent Security Cheat Sheet (#3058)](https://github.com/OWASP/CheatSheetSeries/commit/c939647590b215c66d80cd785ef2d2f0fbae36bd) (OWASP AI Agent Security Cheat Sheet、レビュー・内容ハッシュでの固定と読み込み時照合・実行時取得コンテンツ・棚卸し) ※2026-12-03に実際にfetch成功
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) (Claude Code 公式 docs、リポジトリのスキルの `allowed-tools` は信頼していないフォルダの `-p` 実行でも適用される) ※2026-12-03に実際にfetch成功
- [LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/) (Snyk、偽スキルの手口・確認手順・侵害の痕跡。JFrog の調査の紹介を含み、件数は JFrog の報告値) ※2026-12-22に実際にfetch成功
  > "Don't trust a skill that ships its own node_modules folder."
  > (セクション "What you should do now")
  > "A rating on a registry page tells you what a scanner saw in the files it was given at one moment."
  > (セクション "A registry rating is a snapshot")
- [Add bundled skill dependency guidance to AI Agent Security Cheat Sheet (#3332)](https://github.com/OWASP/CheatSheetSeries/commit/2fc6f8d4ef5a93828c7b89e0d156f3bfcd909682) (OWASP、同梱された依存の扱いとレビューを終える時点。フィードの説明と更新後の本文で確認) ※2026-12-25に実際にfetch成功
  > "Finish the review before you put the skill where an agent can load it, even if `SKILL.md` calls its scripts a required setup step or a routine check."
- [監査を全部通ったスキルがマルウェアだった——skills.sh「SkillRoulette」と、エージェントのサプライチェーン](https://qiita.com/mii2026/items/3e690b2819e9ea280584) (Qiita mii2026、公開後の差し替えと監査表示の限界。AIR・JFrog の開示の紹介で、開示の原文は未取得) ※2026-12-26に実際にfetch成功
  > "監査の表示は、今の中身を保証しない"
  > (セクション "3. 「監査PASS」が守ってくれなかった")
- [skills.sh のランキングに偽スキルが約1万個。LeaderboardCoup の手口とコード、入れる前に見るところ](https://zenn.dev/kaz_hira/articles/leaderboardcoup-fake-agent-skills) (Zenn Kaz.H、`!` 行と `allowed-tools` の組み合わせ、手元のスキルの確認コマンド) ※2026-12-26に実際にfetch成功
  > "allowed-tools はその許可をスキルの側から出す設定なので、2つがそろうと、確認なしで動く条件ができてしまいます。"
  > (セクション "検査が「Safe」でも偽物があった")
- [Extend Claude with skills — Inject dynamic context](https://code.claude.com/docs/en/skills#inject-dynamic-context) (Claude Code 公式 docs、読み込み時コマンドの実行タイミングと `disableSkillShellExecution` の対象) ※2026-12-26に実際にfetch成功

**バージョン**: Agent Skills（Claude Code ほか `SKILL.md` 形式のスキル全般）
**確信度**: 高（OWASP Cheat Sheet。`allowed-tools` の挙動は Claude Code 公式 docs。ハッシュ照合スクリプトは本リポジトリでの実装例）
**最終更新**: 2026-12-26

---

### 14. 開発サーバーは `127.0.0.1` で待ち受け、`--host` を npm scripts に常設しない — Next.js の `next dev` は既定で全インターフェースに公開される

開発サーバーの脆弱性は、同じネットワークから届くかどうかで影響が大きく変わる。Vite は既定で `localhost` だけだが、Next.js の `next dev` の既定は `0.0.0.0` なので、公衆 Wi-Fi では隣の人からも開ける。普段はループバックに絞り、実機確認のときだけ別スクリプトで開ける。
待ち受けを絞っても更新は省かない。脆弱性の告知では、修正バージョンと「ネットワークに公開しているときだけ影響するか」の両方を見る。

**根拠**:
- Vite 公式 docs: `server.host` の既定は `'localhost'`。`0.0.0.0` か `true` にすると LAN と公開アドレスを含む全アドレスで待ち受ける
- Next.js 公式 docs: `next dev` / `next start` の `-H, --hostname` の既定は `0.0.0.0`
- Vite 公式 docs: `server.allowedHosts: true` は、DNS リバインディングで任意のサイトから開発サーバーへ要求を送れるようにし、ソースコードを取得されうる。必要なホスト名だけを列挙する
- OPTIMIND の記事は、`--host` で公開した Vite の開発サーバーに認証なしの任意ファイル読み取りとコード実行を許す CVE-2026-140097（修正版 6.4.6 / 7.3.8 / 8.1.7 / 8.2.5 / 8.3.7）を紹介し、既定の `localhost` のままなら影響を受けないと説明している（本リポジトリでは公式アドバイザリを取得できておらず、番号とバージョンは記事による）
- 開発サーバーを HTTPS にしても、守られるのは経路だけで、接続してくる相手は制限されない

**コード例**:
```jsonc
// package.json（Next.js）
{
  "scripts": {
    // Good: 普段は自分の端末からだけ開ける
    "dev": "next dev -H 127.0.0.1",
    // 実機確認のときだけ、信頼できるネットワークで明示的に使う
    "dev:lan": "next dev -H 0.0.0.0"
  }
}
```

```ts
// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    // Good: host は書かない（既定の localhost）。トンネル経由で開くホスト名だけを許可する
    allowedHosts: ['preview.example.com'],
    // Bad: host: true（全アドレスで待ち受け） / allowedHosts: true（DNS リバインディングを許す）
  },
});
```

（`package.json` にコメントは書けないので、実際には取り除く）

**アンチパターン**:
- スマホで確認するために付けた `--host` を npm scripts に残す
- エージェントが起動した開発サーバーを、待ち受けアドレスを確かめずに動かし続ける

**出典引用**:
> "Set this to `0.0.0.0` or `true` to listen on all addresses, including LAN and public addresses."
> ([Server Options](https://github.com/vitejs/vite/blob/main/docs/config/server-options.md), セクション "server.host") ※2026-12-24に実際にfetch成功

> "HTTPS（TLS）が守るのは経路です。"
> ([そのフリーWi-Fi接続大丈夫？〜ViteのCVE-2026-140097を踏まえて〜](https://zenn.dev/optimind/articles/free-wifi-dev-server-exposure), セクション "「ローカルでもHTTPSにしてるから大丈夫」？") ※2026-12-24に実際にfetch成功

**出典**:
- [Server Options](https://github.com/vitejs/vite/blob/main/docs/config/server-options.md) (Vite 公式 docs の原稿、`server.host` の既定と `server.allowedHosts: true` の危険) ※2026-12-24に実際にfetch成功
- [next CLI](https://nextjs.org/docs/app/api-reference/cli/next) (Next.js 公式、`next dev` の `--hostname` の既定) ※2026-12-24に実際にfetch成功
- [そのフリーWi-Fi接続大丈夫？〜ViteのCVE-2026-140097を踏まえて〜](https://zenn.dev/optimind/articles/free-wifi-dev-server-exposure) (Zenn OPTIMIND、公開範囲ごとの影響と対策。待ち受けを遮断する自作アプリの紹介を含む) ※2026-12-24に実際にfetch成功

**バージョン**: Next.js（`next dev`）、Vite（`server.allowedHosts` を持つ版）
**確信度**: 高（既定の待ち受けと `allowedHosts` は公式。CVE の内容は 1 記事による）
**最終更新**: 2026-12-24

---

### 15. 他人のリポジトリで `pnpm install` する前に pnpm を修正版へ上げ、install を動かす環境に秘密を置かない — `userAgent` の環境変数展開で、スクリプトを止めても送信される

`pnpm-workspace.yaml` の `userAgent` に `${NPM_TOKEN}` のような参照を書くと、修正前の pnpm は値を展開し、レジストリへのリクエストの `User-Agent` ヘッダーで送る。
接続先のレジストリもリポジトリ側で指定できるため、clone したリポジトリで `pnpm install` しただけで環境変数が外部に送られうる。
pnpm を修正版（10.34.10 / 11.28.0 / 12.7.0 以降）に上げ、CI では publish 用トークンをジョブ全体ではなく publish のステップにだけ渡す。

**根拠**:
- pnpm 公式 docs は、`${...}` を含む `userAgent` を `pnpm-workspace.yaml` に書いても v12.7.0 からは無視すると説明している。`User-Agent` は設定されたレジストリへの全リクエストに付くため
- 記事によると、該当する勧告は GHSA-288g-9q44-phgg（CVSS 7.4、2026-12-22 公開）で、修正版は 10.34.10・11.28.0・12.7.0。勧告の原文は取得できていない
- 送信は依存のバージョンを解決する段階で起き、パッケージのコードは動かない。そのため `--ignore-scripts` やビルドスクリプトの許可リスト（#4）では防げない。本リポジトリで pnpm 10.28.0 とローカルのサーバー、ダミーの環境変数で試すと、`--ignore-scripts` を付けても展開後の値が `User-Agent` で届いた
- 使われる pnpm は、`package.json` の `packageManager` で固定した版に切り替わることがある。手元の版ではなく、プロジェクトのフォルダで `pnpm --version` を確認する

**コード例**:
```yaml
# 危険な pnpm-workspace.yaml の例（他人のリポジトリにあったら install しない）
userAgent: "ua-${NPM_TOKEN}"
```

```bash
# Good: install の前に、設定ファイルの環境変数参照と接続先を確認する
pnpm --version
grep -nE 'userAgent|registr|\$\{' pnpm-workspace.yaml .npmrc 2>/dev/null

# Good: シェルに載っている秘密の「名前」だけを確認する（値は表示しない）
env | cut -d= -f1 | grep -iE 'token|key|secret'
```

```yaml
# Good: トークンは publish のステップにだけ渡す
jobs:
  release:
    runs-on: ubuntu-26.04
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: pnpm/setup@v3            # 実運用では SHA でピン留めする（ci-cd/github-actions.md #9）
        with: { install: false }
      - run: pnpm install --frozen-lockfile
      - env:
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
        run: |
          # シングルクォートのまま書き、値ではなく参照だけを残す（展開は publish のとき）
          printf '%s\n' '//registry.npmjs.org/:_authToken=${NPM_TOKEN}' >> ~/.npmrc
          pnpm publish --no-git-checks

# Bad: ジョブ全体の env に置く（install からも読める）
# jobs:
#   release:
#     env:
#       NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

**アンチパターン**:
- `--ignore-scripts` を付けたので、知らないリポジトリの install は安全だと考える
- `pnpm-workspace.yaml` / `.npmrc` の変更を、コードと同じ基準でレビューしない
- `.zshrc` / `.bashrc` でトークンを export したまま、他人のリポジトリで install する（コーディングエージェントに clone と起動を任せる場合も同じ）
- 修正前の版で該当する設定のあるリポジトリを install したのに、参照されていたトークンを作り直さない

**出典引用**:
> "a `userAgent` in `pnpm-workspace.yaml` that contains a `${...}` placeholder is ignored, because the user agent is sent to the configured registry with every request."
> ([pnpm.io docs/settings.md](https://github.com/pnpm/pnpm.io/blob/main/docs/settings.md), 環境変数の展開の説明) ※2026-12-26に実際にfetch成功

> "The secret leaves while pnpm is still working out which versions to download."
> ([pnpm flaw: a cloned repo can send your NPM_TOKEN to a stranger](https://dev.to/eric_culus/pnpm-flaw-a-cloned-repo-can-send-your-npmtoken-to-a-stranger-2kjd), セクション "How does a config file leak a token?") ※2026-12-26に実際にfetch成功

**出典**:
- [pnpm.io docs/settings.md](https://github.com/pnpm/pnpm.io/blob/main/docs/settings.md) (pnpm 公式 docs のソース、`userAgent` とレジストリ URL で環境変数を展開しない理由) ※2026-12-26に実際にfetch成功
- [pnpm flaw: a cloned repo can send your NPM_TOKEN to a stranger](https://dev.to/eric_culus/pnpm-flaw-a-cloned-repo-can-send-your-npmtoken-to-a-stranger-2kjd) (dev.to Eric Culus、影響する版・確認手順・CI での権限の絞り方) ※2026-12-26に実際にfetch成功

**バージョン**: pnpm（修正は 10.34.10 / 11.28.0 / 12.7.0。10 系・11 系の修正版は記事による）
**確信度**: 高（展開の無効化は pnpm 公式 docs。勧告番号と 10 系・11 系の修正版は単一記事の記述）
**最終更新**: 2026-12-26

---
