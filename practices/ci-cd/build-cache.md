# ビルドキャッシュのベストプラクティス

依存・ビルド・検査の途中結果を再利用して、CI を速くする。古い結果や別の環境の結果を使わないための条件も扱う。

## ルール

### 1. Turborepo のリモートキャッシュは、結果を変えるものをすべて宣言してから共有する

出力に影響する環境変数・入力・出力を `turbo.json` に書く。書き漏れがあると、別の環境で作った成果物が復元される。
キャッシュに書き込めるのは信頼できるジョブだけにし、PR では読むだけにする。

**根拠**:
- 既定の Strict Mode では、宣言していない環境変数はタスクに渡らない。Loose Mode では渡るが、値が違っても同じキャッシュが使われる
- `NEXT_PUBLIC_*` などフレームワークの変数は、自動で含まれる
- Turborepo は `.env` を読み込まない。ファイルの変更を反映させるには `inputs` に入れる
- 日時や外部 API の結果で変わるタスクは、入力が同じでも出力が変わる。`"cache": false` にする
- 署名を有効にすると、改ざんされた成果物を使わずに済む。`TURBO_REMOTE_CACHE_SIGNATURE_KEY` に 32 バイト以上の鍵が要る
- 採用するかどうかの判断は [`dx/monorepo.md`](../dx/monorepo.md) #1

**コード例**:
```json
{
  "$schema": "https://turborepo.dev/schema.json",
  "remoteCache": { "signature": true },
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"],
      "outputs": [".next/**", "!.next/cache/**", "dist/**"],
      "env": ["API_URL"]
    },
    "test": { "dependsOn": ["^build"], "outputs": ["coverage/**"] },
    "lint": {}
  }
}
```

```yaml
# Good: main だけが書き込み、PR は読むだけにする
- run: pnpm turbo run build test lint --cache="$CACHE_MODE"
  env:
    CACHE_MODE: ${{ github.ref == 'refs/heads/main' && 'local:rw,remote:rw' || 'local:rw,remote:r' }}
    TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}
    TURBO_TEAM: ${{ vars.TURBO_TEAM }}
    TURBO_REMOTE_CACHE_SIGNATURE_KEY: ${{ secrets.TURBO_REMOTE_CACHE_SIGNATURE_KEY }}
# Bad: API_URL を env に書かず、接続先の違う成果物を復元する
```

`--cache` の指定は操作の誤りを防ぐもので、権限は減らさない。PR のコードも動くジョブには、できれば読み取り専用のトークンを渡す。

**出典**:
- [Turborepo: Using environment variables](https://turborepo.dev/docs/crafting-your-repository/using-environment-variables) (Turborepo 公式、`env` / `globalEnv` とハッシュ・Strict / Loose Mode・framework inference・`.env` を読み込まないこと) ※2026-10-25 確認
- [Turborepo: Remote Caching](https://turborepo.dev/docs/core-concepts/remote-caching) (Turborepo公式、成果物の署名) ※2026-12-30 確認
- [Turborepo: Configuring turbo.json](https://turborepo.dev/docs/reference/configuration) (Turborepo公式、`inputs` / `outputs` / `remoteCache`) ※2026-12-30 確認

**バージョン**: Turborepo 2+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 2. Next.js の `.next/cache` を、依存とは別に CI で保存する

依存のキャッシュ（pnpm の store など）は、setup 系の action に任せる。それとは別に、`.next/cache` を `actions/cache` で保存する。

**根拠**:
- 依存のキャッシュに、Next.js のビルドの途中結果は含まれない。Next.js 16.3 以降は、Turbopack の結果が `.next/cache/turbopack` に入る
- 公式の計測では、キャッシュがあるとコンパイルが 1.4〜5.5 倍速くなった。保存と復元にも時間がかかるので、全体の時間で効果を確かめる
- 毎回きれいな環境で動き、`.next/cache` を残さないなら、保存を止めて書き込む時間を省く
- Playwright のブラウザは保存しない。公式は、復元にかかる時間がダウンロードと変わらないとして勧めていない。OS の部品はキャッシュできないので、毎回 `playwright install --with-deps` を動かす
- Vercel でのビルドでは、`.next/cache` は自動で引き継がれる

**コード例**:
```yaml
steps:
  - uses: actions/checkout@v7
    with: { persist-credentials: false }
  - uses: $/.github/actions/setup
  # Good: ソースが変わるたびに新しく保存し、近いものから復元する
  - uses: actions/cache@v6
    with:
      path: .next/cache
      key: ${{ runner.os }}-nextjs-${{ hashFiles('pnpm-lock.yaml') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx', '**/*.css') }}
      restore-keys: |
        ${{ runner.os }}-nextjs-${{ hashFiles('pnpm-lock.yaml') }}-
  - run: pnpm build
```

`.next/cache` を残さない環境だけで止めるには、その環境で変数を渡す。
```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  experimental: {
    // Bad: false と直接書く（手元のビルドでもキャッシュが使えなくなる）
    turbopackFileSystemCacheForBuild: process.env.NO_BUILD_CACHE !== '1',
  },
};

export default nextConfig;
```

**出典**:
- [Next.js Docs: CI Build Caching](https://nextjs.org/docs/app/guides/ci-build-caching) (Next.js 公式、`.next/cache` を CI で保存する設定例) ※2026-10-25 確認
- [Next.js Docs: turbopackFileSystemCache](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache) (Next.js 公式、`turbopackFileSystemCacheForBuild` は v16.3.0 から既定で有効、保存先は `.next/cache/turbopack`、`.next/cache` を保存しない環境では `false`) ※2026-10-25 確認
- [Turbopack: What's New in Next.js 16.3](https://nextjs.org/blog/next-16-3-turbopack) (Next.js 公式ブログ、`next build` のファイルシステムキャッシュを既定で有効化、キャッシュの有無でのコンパイル時間の計測) ※2026-10-25 確認
- [Playwright: Continuous Integration](https://playwright.dev/docs/ci#caching-browsers) (Playwright公式、ブラウザのキャッシュを勧めない理由) ※2026-12-30 確認

**バージョン**: Next.js 13+（Turbopack のビルドのキャッシュは 16.3+ で既定）/ actions/cache v6
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. キャッシュのキーは、何が変わったら作り直すかで決める

同じキーのキャッシュは上書きできない。中身を更新したいなら、キーも変わるようにする。用途ごとにキーを分け、近いものを `restore-keys` で復元する。

| 用途 | `key` に入れるもの | `restore-keys` |
|---|---|---|
| 依存の store | OS、lockfile | OS まで。足りない分だけ取得される |
| `node_modules` | OS、CPU の種類、Node.js の版、lockfile | 使わない |
| ビルドの途中結果 | OS、lockfile、ソース | OS と lockfile まで |
| 検査の途中結果 | OS、lockfile、設定、ソース | OS、lockfile、設定まで |

**根拠**:
- 復元は、`key` の完全一致、`key` の前方一致、`restore-keys` の順に探す。見つからなければ、既定ブランチのキャッシュを同じ順で探す
- 保存されるのは、`key` が完全に一致せず、ジョブが成功したときだけ
- キーが lockfile だけだと、ソースを変えても最初のキャッシュを使い続ける
- 複数のジョブが同じキーを使うと、先に終わったほうだけが保存される
- `hashFiles` では `{ts,tsx}` が使えない。1 件も一致しないと空文字になり、キーが固定される
- ほかの PR のキャッシュは使えない。`main` で保存しておくと、どの PR からも使える
- テストの基準の画像やスナップショットはキャッシュに置かない。レビューできるよう git で管理する

**コード例**:
```yaml
# Good: 拡張子ごとに分けて渡す
- uses: actions/cache@v6
  with:
    path: .next/cache
    key: ${{ runner.os }}-build-${{ hashFiles('pnpm-lock.yaml') }}-${{ hashFiles('src/**/*.ts', 'src/**/*.tsx') }}
    restore-keys: |
      ${{ runner.os }}-build-${{ hashFiles('pnpm-lock.yaml') }}-

# Bad: 1 件も一致せず、キーが変わらない
# key: ${{ runner.os }}-build-${{ hashFiles('src/**/*.{ts,tsx}') }}
```

`path: |` や `restore-keys: |` の中に `#` を書くと、コメントではなく値の一部になる。壊れたキャッシュは `gh cache delete` で消す。

**出典**:
- [Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) (GitHub公式、検索の順番・保存の条件・使えるブランチの範囲) ※2026-12-30 確認
- [GitHub Docs: Evaluate expressions（hashFiles）](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions) / [@actions/glob README](https://github.com/actions/toolkit/blob/main/packages/glob/README.md) (GitHub 公式、対応するパターンは `*` / `?` / `[...]` / `**`、一致なしは空文字) ※2026-10-25 確認

**バージョン**: actions/cache v6
**確信度**: 高
**最終更新**: 2026-12-30

---

### 4. TypeScript と ESLint の途中結果を保存し、ESLint は内容で変更を判定する

`tsc` は `incremental`、ESLint は `--cache --cache-strategy content` を使い、結果のファイルを `actions/cache` で保存する。

**根拠**:
- ESLint は、既定ではファイルの更新時刻で変更を判定する。git は更新時刻を保存しないので、CI では毎回すべてのファイルが変更扱いになる
- プラグインや設定が変われば、以前の結果は使えない。lockfile と設定をキーに入れる
- lockfile や設定が変わった直後は、どの PR も復元できず遅くなる。`main` でも同じ検査を動かし、新しいキャッシュを作っておく
- `composite` は、Project References で参照されるパッケージに付ける設定。モノレポなら必ず要るわけではない

**コード例**:
```json
{
  "scripts": {
    "typecheck": "tsc --noEmit --incremental --tsBuildInfoFile .cache/tsc.tsbuildinfo",
    "lint": "eslint . --cache --cache-strategy content --cache-location .cache/eslint/"
  }
}
```

```yaml
# Good: 道具の版と設定が変わったら、以前の結果を使わない
- uses: actions/cache@v6
  with:
    path: .cache
    key: ${{ runner.os }}-check-${{ hashFiles('pnpm-lock.yaml', 'tsconfig*.json', 'eslint.config.*') }}-${{ hashFiles('**/*.js', '**/*.ts', '**/*.tsx') }}
    restore-keys: |
      ${{ runner.os }}-check-${{ hashFiles('pnpm-lock.yaml', 'tsconfig*.json', 'eslint.config.*') }}-
- run: pnpm typecheck
- run: pnpm lint
# Bad: eslint . --cache だけ（更新時刻で判定するので、CI では効かない）
```

型検査そのものを速くするには、TypeScript 7 への移行を検討する（[`typescript/strict-mode.md`](../typescript/strict-mode.md) #6）。

**出典**:
- [TypeScript: --incremental](https://www.typescriptlang.org/tsconfig#incremental) (TypeScript 公式)
- [ESLint: --cache](https://eslint.org/docs/latest/use/command-line-interface#--cache) (ESLint 公式、`--cache-strategy` の既定は `metadata`。git は更新時刻を保存しないため `content` が有効) ※2026-10-25 確認
- [Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) (GitHub Docs、キャッシュを復元できるブランチの範囲) ※2026-12-22に実際にfetch成功
- [型チェック・Lint・整形をRust製に替えたら、検査時間が6分から1分半になった話（tsrs・Oxlint・Oxfmt）](https://zenn.dev/zozotech/articles/015c191f0ae8b8) (Zenn ZOZO、キーが変わる変更が `main` に入ったときだけ ESLint キャッシュを作り直す workflow) ※2026-12-22に実際にfetch成功

**バージョン**: TypeScript 5+ / ESLint 8+
**確信度**: 高
**最終更新**: 2026-12-30

---
