# リリース戦略のベストプラクティス

バージョンの決定、npm への公開、段階的な配信、元に戻す手順を扱う。

## ルール

### 1. バージョンとリリースノートは道具で決め、npm への公開は OIDC の専用ジョブで行う

複数のパッケージなら Changesets、1 つなら semantic-release を使う。変更の大きさは、PR に付けるファイルか、決めた形式のコミットから決まる。
公開するジョブは、ビルドするジョブと分け、npm の Trusted Publishing で認証する。

| 対象 | 使うもの |
|---|---|
| 複数の npm パッケージ | Changesets |
| 1 つの npm パッケージ | semantic-release。最新の 26 系は、公開するジョブに Node.js 26.13 以上が要る |
| npm に公開しない Web アプリ | release-please、またはタグだけ。Changesets で扱うなら `"private": true` にする |

**根拠**:
- `NPM_TOKEN` を保存せずに済む。公開できるのは、npm 側に登録したワークフローだけになる
- 登録するのは、リポジトリ、ワークフローのファイル名、environment 名。`npm publish` で直接公開するには、その許可も要る。登録してから 2 日以内に公開しないと失効する
- npm に無いパッケージには登録できない。最初の 1 回は別の方法で公開する
- Trusted Publishing で分かるのは、どのワークフローから公開されたかだけ。悪意のあるコードが `main` に入れば、正規の経路で公開される。レビューを必須にし、公開の environment に承認者を付ける（[github-actions.md](./github-actions.md) #9）
- 1 つのジョブにまとめると、ビルドで動く依存のコードにも公開の権限が渡る。Changesets の公式も、ジョブの分割を勧めている
- コミットの形式（Conventional Commits）から版を決めるなら、squash マージのコミットに PR のタイトルを使う設定にし、タイトルの形式を CI で検査する。読まれるのは PR ではなくコミット。Changesets を使うなら不要
- リリースノートは自動で作り、利用者向けには影響のある変更だけを選んで書き直す

**コード例**:
```json
{
  "$schema": "https://unpkg.com/@changesets/config@4.1.0/schema.json",
  "changelog": ["@changesets/changelog-github", { "repo": "my-org/my-repo" }],
  "access": "public",
  "baseBranch": "main"
}
```

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
permissions: {}
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
jobs:
  select-mode:
    runs-on: ubuntu-26.04
    permissions:
      contents: read
    outputs:
      mode: ${{ steps.select.outputs.mode }}
      plan: ${{ steps.select.outputs.publish-plan-artifact-id }}
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: $/.github/actions/setup
        with: { cache: 'false' }   # リリースのジョブではキャッシュを使わない
      - id: select
        uses: changesets/action/select-mode@v2

  version:   # 未公開の変更があれば、バージョンを上げる PR を作る
    needs: select-mode
    if: needs.select-mode.outputs.mode == 'version'
    runs-on: ubuntu-26.04
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: $/.github/actions/setup
        with: { cache: 'false' }
      - uses: changesets/action/version@v2

  pack:   # ビルドには公開の権限を渡さない
    needs: select-mode
    if: needs.select-mode.outputs.mode == 'publish'
    runs-on: ubuntu-26.04
    permissions:
      contents: read
    outputs:
      dir: ${{ steps.pack.outputs.pack-dir-artifact-id }}
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: $/.github/actions/setup
        with: { cache: 'false' }
      - run: pnpm build
      - id: pack
        uses: changesets/action/pack@v2
        with:
          publish-plan-artifact-id: ${{ needs.select-mode.outputs.plan }}

  publish:
    needs: pack
    runs-on: ubuntu-26.04
    environment: npm           # npm 側にも同じ名前を登録し、承認者を付ける
    permissions:
      contents: write          # タグと GitHub Release
      id-token: write          # Trusted Publishing
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }
      - uses: $/.github/actions/setup
        with: { cache: 'false' }
      - uses: changesets/action/publish@v2
        with:
          pack-dir-artifact-id: ${{ needs.pack.outputs.dir }}
```

`version` のジョブには、リポジトリの設定で GitHub Actions による PR の作成を許可しておく。
Bad: `NPM_TOKEN` を渡した 1 つのジョブで、インストール・ビルド・公開をすべて行う。

**出典**:
- [Automating Changesets](https://changesets.dev/guide/automating) (Changesets公式、Trusted Publishing を使う 4 つのジョブの構成) ※2026-12-30 確認
- [Changesets: Configuration File](https://changesets.dev/guide/config) (Changesets公式、設定の項目) ※2026-12-30 確認
- [npm Docs: Trusted publishing](https://docs.npmjs.com/trusted-publishers) (npm公式、必要な版・登録する項目・直接公開の許可・2 日の期限) ※2026-12-30 確認
- [npm Docs: npm trust](https://docs.npmjs.com/cli/v11/commands/npm-trust) (npm 公式、設定対象のパッケージは registry に存在している必要がある。`npm trust` は npm 11.15.0+ とアカウントの 2FA が前提) ※2026-10-25 確認
- [semantic-release: GitHub Actions](https://semantic-release.org/recipes/ci-configurations/github-actions/) (semantic-release公式、検査と公開のジョブの分け方) ※2026-12-30 確認
- [pymilvus 3.0.6: How a Hijacked sre-ci-robot Account Shipped a Credential Stealer Through Trusted Publishing](https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/) (Snyk、正規の公開経路が乗っ取られた経緯と、公開側の対策) ※2026-12-22に実際にfetch成功

**バージョン**: Changesets v3 / changesets/action v2 / npm CLI 11.5.1+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. 大きな変更は一部の利用者から始め、進める条件と戻し先を先に決める

新しい版を 10% ほどの利用者に出し、指標を見てから広げる。Vercel なら Rolling Releases、機能単位なら Feature Flag を使う。
始める前に、広げる条件、中止する条件、戻す先のデプロイを決めておく。

**根拠**:
- テストで見つからない不具合の影響を、一部の利用者に抑えられる
- 新旧の指標を分けて見られないと、判断できない。版をログや計測に付ける
- 同じ利用者が新旧を行き来しないようにする。画面とサーバーの版のずれには Skew Protection を使う
- 新旧が同時に動くので、DB や API は両方の版で動くようにしておく（#3）
- `abort` には、配信中の新しいデプロイではなく、戻す先の以前のデプロイを渡す
- 配信の途中で新しいデプロイを `vercel promote` すると、一気に 100% になる
- サーバーで Feature Flag を使うときは、利用者の属性を共有のインスタンスに保存しない。並行する別の利用者の属性で判定されることがある

指標は [`observability/metrics.md`](../observability/metrics.md) と [`observability/rum.md`](../observability/rum.md) を参照。

**コード例**:
```bash
# 最初に 1 回: 10% → 50% → 100% を手動で進める設定
vercel rolling-release update --enable --advancement-type=manual-approval --stage=10 --stage=50

# 戻す先（今の本番）を、始める前に控える
PREVIOUS="dpl_previous"
CANDIDATE=$(vercel deploy --prod --skip-domain)

vercel rolling-release start --deployment="$CANDIDATE" --yes
vercel rolling-release approve --deployment="$CANDIDATE" --currentStageIndex=0   # 指標を見てから

# Good: 中止するときは、以前の本番デプロイを渡す
vercel rolling-release abort --deployment="$PREVIOUS"
# Bad: 不具合のある新しいデプロイを渡す
# vercel rolling-release abort --deployment="$CANDIDATE"
```

```ts
// Good: 判定のたびに利用者の属性を渡す
import { GrowthBookClient } from '@growthbook/growthbook';

const client = new GrowthBookClient({
  apiHost: 'https://cdn.growthbook.io',
  clientKey: process.env.GROWTHBOOK_CLIENT_KEY,
});
const ready = client.init({ timeout: 3000 });

export async function isEnabled(flag: string, user: { id: string; plan: string }) {
  await ready;
  return client.isOn(flag, { attributes: user });
}
```

この例は、起動時に 1 回だけ設定を取得する。動き続けるサーバーで切り替えをすぐ反映するには、ストリーミングか定期的な取得を有効にする。

**出典**:
- [Vercel Docs: Rolling Releases](https://vercel.com/docs/rolling-releases) (Vercel 公式、対象プラン・promote で開始する挙動・CI では start / complete を使う・中止方法・Skew Protection の推奨) ※2026-10-25 確認
- [Vercel CLI: vercel rolling-release](https://vercel.com/docs/cli/rolling-release) (Vercel公式、`update` / `start` / `approve` / `abort` と、`abort` に渡すデプロイ) ※2026-12-30 確認
- [GrowthBook: Node.js SDK](https://docs.growthbook.io/lib/node) (GrowthBook公式、利用者ごとの判定と設定の更新) ※2026-12-30 確認
- [Google SRE Book: Canarying Releases](https://sre.google/workbook/canarying-releases/) (Google)

**バージョン**: Vercel Rolling Releases（Pro / Enterprise）/ @growthbook/growthbook 2
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. 正常だったデプロイへ戻す手順を用意し、戻った版を確かめてから復旧とする

ビルドし直さず、以前のデプロイへ切り替えられるようにする。手順は普段から試し、戻した後に本番が目的の版になったことを確かめる。

戻す前に、以前の版が今の環境で動くかを見る。

| 変わったもの | 戻したときの動き |
|---|---|
| 環境変数 | 以前の値のまま。入れ替えて無効にした鍵も戻る |
| DB の構造 | 戻らない。以前のコードで読めるかを確かめる |
| 外部の API や CMS | 以前の呼び方がまだ使えるかを確かめる |
| cron ジョブ | 以前の版の定義に戻る |

**根拠**:
- Git の revert はビルドを待つ。以前のデプロイへの切り替えは、作ってある成果物を使う
- コマンドの成功は、切り替えを受け付けたことまで。`--timeout` も待つ時間で、切り替えそのものを止めるものではない
- Vercel で戻した後は、`main` に push しても本番に出ない。直した版を promote すると元に戻る
- DB の列は「足す → コードを切り替える → 消す」の順に、別々のリリースで変える。一度に変えると、コードだけを戻せない
- 鍵が漏れたときは、戻しても直らない。鍵を無効にする

**コード例**:
```ts
// app/api/version/route.ts — 今どのデプロイが動いているかを返す
export const dynamic = 'force-dynamic';

export function GET() {
  return Response.json({ deployment: process.env.VERCEL_DEPLOYMENT_ID ?? null });
}
```

```bash
#!/usr/bin/env bash
# rollback.sh <戻す先のデプロイ ID (dpl_...)>
set -euo pipefail
target="$1"
vercel rollback "$target" --yes --timeout=5m

# Good: 本番の URL で、目的の版が動いていることを確かめる
for _ in {1..12}; do
  current=$(curl -fsS -m 10 "$SITE_URL/api/version" | jq -r .deployment) || current=""
  if [[ "$current" == "$target" ]]; then echo "復旧: $current"; exit 0; fi
  sleep 5
done
echo "切り替わっていません: ${current:-応答なし}" >&2
exit 1

# Bad: vercel rollback が終わっただけで「復旧した」と知らせる
```

GitHub Actions から動かすなら、`workflow_dispatch` にデプロイ ID を渡し、保護した environment で実行する（[github-actions.md](./github-actions.md) #9）。戻す先は、正常だったと確認できているデプロイから選ぶ。同じコミットから複数のデプロイが作られるので、コミットの SHA だけで選ばない。

**出典**:
- [Vercel Docs: Performing an Instant Rollback on a Deployment](https://vercel.com/docs/instant-rollback) (Vercel 公式、対象デプロイ・環境変数が更新されない・cron とカスタムエイリアス・自動割り当ての停止と Undo) ※2026-10-25 確認
- [Vercel CLI: vercel rollback](https://vercel.com/docs/cli/rollback) (Vercel公式、`--yes` と `--timeout` の意味) ※2026-12-30 確認
- [Vercel CLI: vercel rollback](https://vercel.com/docs/cli/rollback) / [vercel promote](https://vercel.com/docs/cli/promote) (Vercel 公式、`--timeout`・`status`・Preview 向けデプロイを promote すると新しい本番デプロイになる) ※2026-10-25 確認
- [Vercel Docs: System environment variables](https://vercel.com/docs/environment-variables/system-environment-variables) (Vercel公式、`VERCEL_DEPLOYMENT_ID`) ※2026-12-30 確認

**バージョン**: Vercel CLI 69
**確信度**: 高
**最終更新**: 2026-12-30

---
