# 画像最適化のベストプラクティス

## ルール

### 1. すべての画像に `next/image` コンポーネントを使う

`<img>` タグの代わりに Next.js の `<Image>` コンポーネントを使う。
自動的なフォーマット変換・リサイズ・遅延読み込みが適用される。

**根拠**:
- WebP への自動変換でファイルサイズを 30〜50% 削減できる（AVIF は `images.formats` で有効化した場合。#5 参照）
- ビューポートに基づいた `srcset` で適切なサイズの画像が配信される
- デフォルトで遅延読み込み（loading="lazy"）が適用される

**コード例**:
```tsx
import Image from 'next/image';

// Bad: 生の img タグ（最適化なし）
<img src="/hero.png" alt="ヒーロー" />

// Good: 固定サイズの画像
<Image
  src="/avatar.jpg"
  alt="ユーザーアバター"
  width={64}
  height={64}
  className="rounded-full"
/>

// Good: レスポンシブ画像（sizes で各ブレークポイントの表示幅を指定）
<Image
  src="/hero.jpg"
  alt="ヒーロー"
  width={1200}
  height={630}
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
  loading="eager"  // ファーストビューの LCP 画像は lazy にしない（v15 以前は priority。core-web-vitals.md #1）
/>

// Good: fill で親要素を埋める（aspect-ratio と組み合わせる）
<div className="relative aspect-video">
  <Image
    src="/thumbnail.jpg"
    alt="サムネイル"
    fill
    sizes="(max-width: 768px) 100vw, 50vw"
    style={{ objectFit: 'cover' }}
  />
</div>

// next.config.ts: 外部画像ドメインを許可
const nextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'images.example.com',
        pathname: '/uploads/**',
      },
    ],
  },
};
```

**出典**:
- [Next.js Docs: Image Optimization](https://nextjs.org/docs/app/building-your-application/optimizing/images) (Next.js公式)
- [Next.js Docs: Image Component API](https://nextjs.org/docs/app/api-reference/components/image) (Next.js公式、v16 で `priority` が非推奨になり `preload` を追加、`formats` の既定は `['image/webp']`) ※2026-10-25 確認

**バージョン**: Next.js 13+（`next.config.ts` は 15+、`priority` は 16 で非推奨）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. `sizes` 属性を正確に指定してレスポンシブ画像を最適化する

`next/image` の `sizes` 属性はブラウザが適切な解像度の画像を選択するために使う。
`sizes` が必要なのは、`fill` を使う画像と、CSS で表示幅が変わる画像。`width` を指定した固定サイズの画像は `sizes` がなくても 1x / 2x の `srcset` が生成されるので不要。
不正確な `sizes` は必要以上に大きな画像をダウンロードさせる。
`display:none` で隠す重複画像（PC 用 / モバイル用の二重配置）は、非表示側に最小の派生を選ばせる `sizes` を渡し、LCP 画像から `loading="lazy"` を外す前に非表示コピーの有無を確認する。

**根拠**:
- `fill` の画像や CSS で幅が変わる画像で `sizes` を省略すると、ブラウザは表示幅を `100vw` とみなし、不必要に大きな画像が配信される（`fill` の場合は `deviceSizes` だけから `srcset` が作られる）
- `loading="lazy"` は `display:none` の画像の読み込みも抑止していた。LCP 画像を eager にすると非表示側の複製も（大きなサイズで）読み込まれるため、非表示側には最小の派生を選ばせる `sizes` を渡す
- 正確な `sizes` によって、モバイルでは小さな画像が配信されデータ転送量が削減される
- レスポンシブレイアウトに合わせた `sizes` の記述が LCP 改善に直結する

**コード例**:
```tsx
// Bad: CSS で幅が変わるのに sizes を省略（width 基準の 1x / 2x の srcset しか作られず、実際の表示幅に合った派生を選べない）
<Image src="/card.jpg" alt="カード" width={600} height={400} className="w-full md:w-1/2" />

// OK: 表示幅が width のまま固定なら sizes は不要（1x / 2x の srcset が生成される）
<Image src="/avatar.jpg" alt="アバター" width={64} height={64} />

// Good: 実際の表示幅に合わせた sizes を指定

// 2カラムグリッド（モバイルは全幅、デスクトップは半幅）
<Image
  src="/card.jpg"
  alt="カード"
  width={600}
  height={400}
  sizes="(max-width: 768px) 100vw, 50vw"
/>

// 3カラムグリッド（モバイルは全幅、タブレットは半幅、デスクトップは1/3幅）
<Image
  src="/product.jpg"
  alt="商品"
  width={400}
  height={400}
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
/>

// サイドバー付きレイアウト（コンテンツエリアは240px固定のサイドバーを除いた幅）
<Image
  src="/article.jpg"
  alt="記事"
  fill
  sizes="(max-width: 768px) 100vw, calc(100vw - 240px)"
/>
```

**出典**:
- [web.dev: Responsive images](https://web.dev/responsive-images/) (web.dev)
- [LCP の画像を eager にしたら、隠れている側の画像も読み込まれた](https://zenn.dev/kodomo_news/articles/243-eager-lcp-image-loads-hidden-twin) (Zenn、非表示複製と lazy の関係) ※2026-10-16 fetch
  > "これは `loading="lazy"` が付いていたから成り立っていたことで、eager にすると `display:none` の側の画像も読み込まれます。" (セクション "外れた前提")
- [Next.js Docs: Image Component - sizes](https://nextjs.org/docs/app/api-reference/components/image#sizes) (Next.js公式、"Without `sizes`, on an image with a `width`: Next.js generates a limited `srcset` (e.g. 1x, 2x), suitable for fixed-size images.") ※2026-10-25 確認

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 3. OGP 画像は `next/og` で動的生成する

Open Graph 画像（OGP）はページごとに動的生成する必要がある場合、
`next/og`（ImageResponse API）を使いエッジで生成する。なお Node.js ランタイムの `ImageResponse` 実装は、Next.js `>=16.2.0 <16.3.6` で Critical の RCE（GHSA-vcvr-r3jv-pc5j）の影響を受けるため、16.x では 16.3.6 以降に上げる（15.x は RCE の対象外で 15.5.26 は hardening のみ。Edge の `ImageResponse` 実装は影響を受けない）。その後 2026-09-30 のセキュリティリリースで 16.3.8 / 15.5.27 が出ているので、実際に上げる先は #7 の版にする。

**根拠**:
- エッジランタイムで実行されるためレイテンシが低い
- React コンポーネントの構文で OGP 画像をデザインできる
- 静的画像をすべてのページ分事前生成する必要がなくなる
- Node.js `ImageResponse` は Satori が生成する SVG のエスケープ不備に起因する RCE の影響を受けた（16.3.6 で上流依存の更新により修正）。16.2.0〜16.3.5 の Node.js ランタイムでこの API を使っている場合は 16.3.6 以降へのアップグレードを優先する
- 種類が少なく利用者ごとに変わらない画像は、リクエストのたびに作らず、ビルド時に作るかファイルとして置く。`opengraph-image.tsx` で作る画像は、リクエスト時の API やキャッシュしないデータを使わなければビルド時に生成されてキャッシュされる（公式）。下の例のように `searchParams` を読む Route Handler はリクエスト時に動く
- 自前の Node.js サーバーで生成する場合はメモリの上限も確かめる。1 記事は、メモリ 512MB の本番サーバーで `ImageResponse` と `sharp` の変換を動かしたところメモリを使い切って落ち、4 枚の画像を開発機で作って配信する形に変えた（どの処理がメモリを使ったかの内訳は特定できていない）

**コード例**:
```tsx
// app/og/route.tsx
import { ImageResponse } from 'next/og';
import { NextRequest } from 'next/server';

export const runtime = 'edge';

export async function GET(req: NextRequest) {
  const { searchParams } = new URL(req.url);
  const title = searchParams.get('title') ?? 'デフォルトタイトル';
  const description = searchParams.get('description') ?? '';

  return new ImageResponse(
    (
      <div
        style={{
          display: 'flex',
          flexDirection: 'column',
          width: '100%',
          height: '100%',
          padding: '60px',
          background: 'linear-gradient(to bottom right, #1a1a2e, #16213e)',
          color: 'white',
        }}
      >
        <h1 style={{ fontSize: 60, margin: 0 }}>{title}</h1>
        <p style={{ fontSize: 30, opacity: 0.8 }}>{description}</p>
      </div>
    ),
    { width: 1200, height: 630 }
  );
}

// app/blog/[slug]/page.tsx で OGP メタデータを設定
// Next.js 15 以降の params は Promise（16 で同期アクセスは廃止）
export async function generateMetadata({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await fetchPost(slug);
  const ogUrl = new URL('/og', process.env.NEXT_PUBLIC_APP_URL);
  ogUrl.searchParams.set('title', post.title);
  ogUrl.searchParams.set('description', post.excerpt);

  return {
    openGraph: {
      images: [{ url: ogUrl.toString(), width: 1200, height: 630 }],
    },
  };
}
```

**出典**:
- [Next.js Docs: OG Image Generation](https://nextjs.org/docs/app/building-your-application/optimizing/metadata#dynamic-image-generation) (Next.js公式)
- [Next.js Security Update for a Critical Upstream Issue](https://nextjs.org/blog/nextjs-security-update-september-22-2026) (Next.js公式ブログ、Node.js `ImageResponse` のRCE脆弱性GHSA-vcvr-r3jv-pc5jと修正版16.3.6/15.5.26) ※2026-09-22に実際にfetch成功
- [September 2026 Security Release](https://nextjs.org/blog/september-2026-security-release) (Next.js公式ブログ、v16.3.8 / v15.5.27) ※2026-10-25 確認
- [Next.js Docs: opengraph-image and twitter-image](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/opengraph-image) (Next.js 公式、生成画像は既定でビルド時に最適化される) ※2026-12-29に実際にfetch成功
  > "By default, generated images are statically optimized (generated at build time and cached) unless they use Request-time APIs or uncached data."
- [OG画像を本番で作ってメモリ512MBを使い切り、事前生成に変えた話](https://qiita.com/atelierflowlab/items/8af53cb56e7d80c0bbe2) (Qiita atelierflowlab、本番での生成をやめた事例と判断の基準) ※2026-12-29に実際にfetch成功
  > "画像の種類は、事前に全部作れる数か" (セクション "引き受けたことと、持ち帰れること")

> "The issue affects the Node.js `ImageResponse` implementation in `next/og`. Under specific conditions, improper escaping in SVG output generated by Satori could lead to remote code execution due to vulnerabilities in other upstream dependencies... Applications using the Edge `ImageResponse` implementation are not affected."
> ([Next.js Security Update for a Critical Upstream Issue](https://nextjs.org/blog/nextjs-security-update-september-22-2026), セクション "Impact") ※2026-09-22に実際にfetch成功

**バージョン**: Next.js 15+（`params` が Promise。`next/og` 自体は 14+）。Node.js ランタイムで `ImageResponse` を使う 16.x は 16.3.6+（最新パッチは #7 の 16.3.8+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. `<picture>` 要素と `srcset` でレスポンシブ画像を最適化する（Next.js 外の場合）

Next.js を使わない環境（静的HTML・その他フレームワーク）では `<picture>` 要素と
`srcset` 属性を使い、デバイスの解像度・ビューポートに最適な画像を配信する。

**根拠**:
- `srcset` によりブラウザが最適な解像度の画像を自動選択できる
- `<picture>` 要素でフォーマット対応状況に応じてAVIF / WebP / JPEG をフォールバックできる
- モバイル端末へのデータ転送量を大幅に削減でき、LCP の改善にも寄与する

**コード例**:
```html
<!-- Bad: 単一解像度の img タグ（すべてのデバイスに同じ画像） -->
<img src="/hero.jpg" alt="ヒーロー" />

<!-- Good: picture + srcset でフォーマットとサイズの両方を最適化 -->
<picture>
  <!-- AVIF: 最小サイズ、モダンブラウザが対応 -->
  <source
    type="image/avif"
    srcset="/hero-400.avif 400w, /hero-800.avif 800w, /hero-1200.avif 1200w"
    sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
  />
  <!-- WebP: AVIF非対応ブラウザ向けフォールバック -->
  <source
    type="image/webp"
    srcset="/hero-400.webp 400w, /hero-800.webp 800w, /hero-1200.webp 1200w"
    sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
  />
  <!-- JPEG: 最終フォールバック -->
  <img
    src="/hero-800.jpg"
    srcset="/hero-400.jpg 400w, /hero-800.jpg 800w, /hero-1200.jpg 1200w"
    sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
    alt="ヒーロー"
    width="1200"
    height="630"
  />
  <!-- ファーストビューのヒーロー画像（LCP 候補）なので loading="lazy" は付けない（web-standards/html.md #12）。
       ファーストビュー外の画像なら loading="lazy" を付ける -->
</picture>

<!-- art direction: モバイルとデスクトップで異なる構図の画像を使い分ける -->
<picture>
  <source
    media="(max-width: 768px)"
    srcset="/hero-mobile.avif"
    type="image/avif"
  />
  <source
    media="(max-width: 768px)"
    srcset="/hero-mobile.webp"
    type="image/webp"
  />
  <img src="/hero-desktop.jpg" alt="ヒーロー" width="1200" height="630" />
</picture>
```

**出典**:
- [MDN: Responsive images](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) (MDN Web Docs)
- [MDN: The picture element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) (MDN Web Docs)

**バージョン**: HTML5（全モダンブラウザ対応）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 5. AVIF フォーマットを優先して使用する

画像フォーマットの選択では AVIF を第一候補とし、非対応ブラウザには WebP でフォールバックする。
JPEG / PNG を新規に使用するのは最終手段とする。

**根拠**:
- AVIF は JPEG 比で平均 50% 以上のファイルサイズ削減が見込める（WebP 比でも 20〜30%）
- Chrome・Firefox・Safari（16.4+）など主要ブラウザで対応済み（2024年時点でカバレッジ 90%+）
- ファイルサイズ削減はLCPの改善、通信コスト削減、Core Web Vitals スコア向上に直結する
- Next.js の `<Image>` は既定では WebP しか生成しない（`images.formats` の既定は `['image/webp']`）。AVIF を配信するには `formats` に `'image/avif'` を明示する

**コード例**:
```tsx
// Next.js: Image コンポーネントは Accept ヘッダーを見て、formats の中から最初に一致した形式で配信する
import Image from 'next/image';

// 下の formats 設定があれば AVIF 対応ブラウザには AVIF、非対応には WebP、どちらも非対応なら元フォーマットを配信
<Image
  src="/product.jpg"  // 元ファイルは JPEG でも Next.js が自動変換
  alt="商品"
  width={800}
  height={600}
/>

// next.config.ts: AVIF を有効にする（既定は ['image/webp'] で AVIF は配信されない）
const nextConfig = {
  images: {
    formats: ['image/avif', 'image/webp'],  // 配列の順で優先（AVIF 優先、WebP にフォールバック）
    // AVIF は WebP より圧縮率が高いが、エンコードに時間がかかり（公式は約 50% 長いとしている）、
    // 形式ごとに別々にキャッシュされるため、トラフィックが多いサイトでは CDN でのキャッシュが重要
  },
};

// 静的サイト / 手動変換: squoosh CLI または sharp で AVIF 生成
// npx @squoosh/cli --avif '{}' --webp '{}' images/
```

```ts
// sharp を使ったビルド時の自動変換スクリプト（カスタムビルド環境向け）
import sharp from 'sharp';
import { glob } from 'glob';

const images = await glob('public/images/**/*.{jpg,jpeg,png}');

for (const imagePath of images) {
  const basePath = imagePath.replace(/\.(jpg|jpeg|png)$/, '');

  // AVIF 生成（品質 80 でも十分な画質）
  await sharp(imagePath).avif({ quality: 80 }).toFile(`${basePath}.avif`);

  // WebP フォールバック生成
  await sharp(imagePath).webp({ quality: 85 }).toFile(`${basePath}.webp`);
}
```

**出典**:
- [web.dev: Use AVIF images](https://web.dev/articles/avif) (web.dev / 2023)
- [MDN: AVIF image format](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#avif_image) (MDN Web Docs)
- [Next.js Docs: Image Component - formats](https://nextjs.org/docs/app/api-reference/components/image#formats) (Next.js公式、既定は `formats: ['image/webp']`、AVIF は明示的に有効化する) ※2026-10-25 確認

**バージョン**: Next.js 13+（AVIF は `images.formats` で有効化）、sharp 0.32+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 6. `images.minimumCacheTTL` のデフォルト変更を把握し、更新頻度の高い画像では明示的に設定する

Next.js 16.0.0 で `next/image`（`/_next/image` 経由で配信される最適化画像）の `minimumCacheTTL` デフォルト値が
60 秒から 14,400 秒（4時間）に変更された。OGP 画像のように差し替え頻度が高い画像は、
オリジンの `Cache-Control: max-age` が短くても `minimumCacheTTL` の値が下限として優先されるため、
アップデート後に反映まで最大 4 時間かかるようになるケースがある。

**根拠**:
- `minimumCacheTTL` は最適化済み画像をサーバー側でキャッシュする**最小秒数**であり、オリジンの `max-age` がこれより長い場合のみオリジン側が優先される（`max-age` が短くても `minimumCacheTTL` を下回ることはない）
- Next.js 16 でのデフォルト変更に気づかずアップグレードすると、SNS 等の OGP 画像プレビューが古いまま長時間残る事故につながる
- 対象画像の更新頻度に応じて `next.config.ts` で明示的に上書きするのが安全
- 典型的な影響ケースは OGP 画像を `/_next/image?url=...` 経由で配信している構成。`og:image` に `next/og` の Route Handler の URL を直接指定すれば `/_next/image` のキャッシュ層を通らず、`minimumCacheTTL` の影響を受けない

**コード例**:
```ts
// next.config.ts
const nextConfig = {
  images: {
    // OGP 画像など頻繁に差し替わる画像がある場合は明示的に短くする
    // （Next.js 16 のデフォルトは 14400 秒 = 4時間）
    minimumCacheTTL: 60,
  },
};
```

```tsx
// Bad: 差し替え頻度の高い OGP 画像を /_next/image 経由で配信する
// → Next.js 16 では minimumCacheTTL（既定 14,400 秒）が下限になり、最大 4 時間古い画像が配信される
export const metadata = {
  openGraph: {
    images: [`/_next/image?url=${encodeURIComponent("/og.png")}&w=1200&q=100`],
  },
};

// Good: next/og の Route Handler を直接指定する（/_next/image のキャッシュ層を通らない）
export const metadata = {
  openGraph: {
    images: ["/api/og"],
  },
};
```

**出典**:
- [Next.js 16 で OGP 画像が 4 時間キャッシュされた話と minimumCacheTTL 移行](https://zenn.dev/cosoado/articles/nextjs16-image-cache-ttl-4h-ogp-stale) (Zenn、`images.minimumCacheTTL` のデフォルト変更実測とOGP画像への影響、対策コード例) ※2026-09-14に実際にfetch成功

> "`minimumCacheTTL` はその変換済み画像をサーバー側でキャッシュする最小秒数。"
> ([Next.js 16 で OGP 画像が 4 時間キャッシュされた話と minimumCacheTTL 移行](https://zenn.dev/cosoado/articles/nextjs16-image-cache-ttl-4h-ogp-stale), セクション "minimumCacheTTL とは") ※2026-09-14に実際にfetch成功

> "`minimumCacheTTL` は「最小値」なのでオリジンが長い `Cache-Control: max-age` を返す場合はそちらが優先される。"
> ([Next.js 16 で OGP 画像が 4 時間キャッシュされた話と minimumCacheTTL 移行](https://zenn.dev/cosoado/articles/nextjs16-image-cache-ttl-4h-ogp-stale), セクション "対策") ※2026-09-14に実際にfetch成功

**バージョン**: Next.js 16+（デフォルト値変更）
**確信度**: 中
**最終更新**: 2026-09-15

---

### 7. `images.remotePatterns` は必要最小限のホスト・パスに絞り、Next.js を最新パッチ（16.3.8 / 15.5.27 以降）に保つ

`next/image` の Image Optimization は `images.remotePatterns` に許可した外部 URL をサーバー側で取得して最適化する。
このため、許可リストに載ったホストが攻撃者に制御され得る場合（ユーザー投稿コンテンツのホスト、ワイルドカード許可など）、プライベート IP 帯へのリクエストを誘発する SSRF の経路になる。
Next.js 2026-09 セキュリティリリース（CVE-2026-94483、High）で修正済みのため、`remotePatterns` を使っているアプリは必ずパッチを適用し、あわせてパターンを最小化する。
旧 `images.domains` は Next.js 14 で非推奨化済みで、プロトコル・ポート・パスを絞れない。Next.js 16 へ上げて警告が出たら `remotePatterns` へ移し、`hostname: '**'` のような全許可で警告だけ消さない。`protocol` / `port` / `pathname` / `search` を省略すると `**` が暗黙に適用される点にも注意する。

**根拠**:
- 公式アドバイザリは「許可リスト済みの攻撃者制御 URL が Image Optimization 中の SSRF（例: プライベート IP 帯）につながる」と説明している
- `images.remotePatterns` を設定していなければ影響を受けないため、許可範囲を狭めること自体が攻撃面の縮小になる
- 修正版は v16.3.8（Active LTS）と v15.5.27（Maintenance LTS）
- 公式 docs は `domains` を「悪意あるユーザーからアプリを守るため、厳格な `remotePatterns` に置き換えて Next.js 14 から非推奨」と説明し、`protocol` などを省略した場合の暗黙の `**` を「意図しない URL を最適化されうるため非推奨」としている
- ローカル画像側は `images.localPatterns` で許可パスを絞れる。公式の例（`search: ''`）では許可パス以外は 400 Bad Request になり、クエリ文字列も許可されない

**コード例**:
```ts
// Good: プロトコル・ホスト名・パスを具体的に指定する
const nextConfig = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'images.example.com', pathname: '/uploads/**' },
    ],
  },
};
```

```ts
// Bad: ワイルドカードで広く許可し、攻撃者が制御できるホストまで含めてしまう
const nextConfig = {
  images: {
    remotePatterns: [{ protocol: 'https', hostname: '**' }],
  },
};
```

```bash
npm install next@16.3.8   # 16.3 系
npm install next@15.5.27  # 15.5 系
```

**アンチパターン**:
- `hostname: '**'` など過度に広い許可で外部画像を配信する
- 月次セキュリティリリースのパッチを適用せず、`remotePatterns` の許可範囲だけに防御を依存する

**出典引用**:
> "An attacker-controlled, allow-listed remote URL can lead to Server-Side Request Forgery (for example to private IP ranges) during Image Optimization. If no `images.remotePatterns` are configured, your application is not affected."
> ([September 2026 Security Release](https://nextjs.org/blog/september-2026-security-release), セクション "Server-Side Request Forgery in Image Optimization (High Severity)") ※2026-09-30に実際にfetch成功

**出典**:
- [September 2026 Security Release](https://nextjs.org/blog/september-2026-security-release) (Next.js 公式ブログ) ※2026-09-30に実際にfetch成功
- [next/image API Reference](https://nextjs.org/docs/app/api-reference/components/image) (Next.js 公式 docs、`domains` の非推奨化・`remotePatterns` 省略時の暗黙の `**`・`localPatterns`) ※2026-10-26に実際にfetch成功
  > "Deprecated since Next.js 14 in favor of strict remotePatterns in order to protect your application from malicious users."
  > (セクション "Deprecated configuration options > domains")
- [Next.js 16 で images.domains 廃止 — 3 アプリを remotePatterns に書き直す](https://zenn.dev/cosoado/articles/nextjs16-images-domains-to-localpatterns) (Zenn、Next.js 16 で警告が出た際に `hostname: '**'` で通してしまう失敗例。公式 docs で裏取りした範囲のみ反映) ※2026-10-26 fetch

**バージョン**: Next.js 16.3.8+ / 15.5.27+
**確信度**: 高（公式ブログ）
**最終更新**: 2026-10-26

---

### 8. `experimental.imgOptSafeMode`（Next.js 16.5+）を有効にするときは、本番と同じインストール条件で `/_next/image` の応答を元画像と比べる — HTTP 200 だけで合格にしない

Next.js 16.5 の画像最適化 safe mode は、メモリ安全なデコーダー・プロセス分離・Linux の seccomp サンドボックスで信頼できない画像の処理リスクを下げる実験機能で、`experimental.imgOptSafeMode: true` で有効になる（公式）。ただし処理を担うネイティブ部品（`@next/safe-image-optimization-<platform>`）が実行環境に入っていないと、`/_next/image` は HTTP 200 のまま元画像をそのまま返すと報告されている。導入・アップグレード時は、本番と同じ `npm ci` の条件でビルドした環境で、最適化経路の応答の `Content-Type` とバイト数を元画像と比べ、同じなら失敗とみなす。

**根拠**:
- 公式ブログは safe mode を「`experimental.imgOptSafeMode` を有効にして試す」実験機能として紹介し、Vercel のように配信基盤が独自の画像最適化を持つ本番環境ではこの設定が無視されうると明記している。自前ホスティング（`next start` / Docker）で効くかどうかは自分の環境で確かめる必要がある
- Next.js 16.4.6 → 16.5.0 の検証記事では、16.5.0 で `@next/safe-image-optimization` が通常の依存に加わり、プラットフォーム別バイナリ（darwin / linux-gnu / linux-musl / win32 など 11 種）は optionalDependencies として入る。macOS で darwin-arm64 のバイナリを外すと初回の `/_next/image` でサーバーに `Failed to initialize "@next/safe-image-optimization"` の警告が出て、応答は 200 のまま元の PNG（101,372 バイト）だったと報告されている
- 同記事では Linux（`node:22-bookworm-slim`）で `npm ci --omit=optional` を使うと、safe mode では警告付きで、既定の設定でも元の PNG が返り、16.5.0 の既定設定では警告も出なかったと報告されている。ステータスコードや「ページに画像が出ている」ことでは未最適化に気づけないため、形式とサイズで判定する

**コード例**:
```ts
// next.config.ts — safe mode を有効にする（Next.js 16.5+、実験機能）
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    imgOptSafeMode: true,
  },
};

export default nextConfig;
```

```bash
#!/bin/bash
# Good: 元画像と /_next/image の応答を形式・バイト数で比べ、同じなら失敗にする（CI のスモークテスト用）
# 使い方: ./check-image-opt.sh http://localhost:3000 /photo.png
BASE="${1:?server URL}"; IMG="${2:?image path in public/}"
ENC=$(node -e 'process.stdout.write(encodeURIComponent(process.argv[1]))' "$IMG")
IFS='|' read -r o_code o_type o_size < <(curl -s -o /dev/null \
  -w '%{http_code}|%{content_type}|%{size_download}\n' "$BASE$IMG")
IFS='|' read -r n_code n_type n_size < <(curl -s -o /dev/null \
  -H 'Accept: image/avif,image/webp,*/*' \
  -w '%{http_code}|%{content_type}|%{size_download}\n' \
  "$BASE/_next/image?url=$ENC&w=640&q=75")
[ "$o_code" = "200" ] && [ "${o_size:-0}" -gt 0 ] || { echo "NG: original not found"; exit 1; }
[ "$n_code" = "200" ] || { echo "NG: /_next/image returned $n_code"; exit 1; }
if [ "$n_type" = "$o_type" ] && [ "$n_size" -eq "$o_size" ]; then
  echo "NG: not optimized (same type and size as original) — check server logs and optional deps"; exit 1
fi
echo "OK: $o_type ${o_size}B -> $n_type ${n_size}B"

# Bad: ステータスコードだけを見る — ネイティブ部品が無く元画像がそのまま返っても 200 で通る
# curl -sf "$BASE/_next/image?url=%2Fphoto.png&w=640&q=75" -o /dev/null && echo OK
```

**アンチパターン**:
- 開発機（macOS）で safe mode の動作を確認しただけで、`npm ci --omit=optional` や別プラットフォーム（linux-musl / arm64）の本番イメージにそのまま出す
- `/_next/image` の監視を HTTP 200 の死活監視だけで済ませ、サーバーログの `Failed to initialize` 警告を拾わない
- Vercel など独自の画像最適化を持つ基盤で、`imgOptSafeMode` を有効にしたことを自前の防御策として数える（公式は無視されうるとしている）

**出典引用**:
> "This option may be ignored in production if your deployment platform provides its own image optimization service, such as on Vercel."
> ([Next.js 16.5](https://nextjs.org/blog/next-16-5), セクション "Safe mode for image optimization") ※2026-12-06に実際にfetch成功

> "結論は、/_next/image（Next.js の画像最適化の経路）の応答を HTTP ステータスだけで合格にせず、元の画像と形式・バイト数を比べることです。"
> ([Next.js 16.5の画像最適化が効いているかをcurlとシェルで確かめる（safe mode・依存の差分つき）](https://qiita.com/masakazuimai/items/e817cd060324baaf7214), 冒頭) ※2026-12-06に実際にfetch成功

**出典**:
- [Next.js 16.5](https://nextjs.org/blog/next-16-5) (Next.js 公式ブログ、safe mode の仕組み・`experimental.imgOptSafeMode`・配信基盤の画像最適化があると無視されうる点) ※2026-12-06 fetch
  > "This new image optimization mode uses a combination of memory-safe image decoders, process isolation, and Linux seccomp sandboxing to reduce the risks associated with processing untrusted images."
- [Next.js 16.5の画像最適化が効いているかをcurlとシェルで確かめる（safe mode・依存の差分つき）](https://qiita.com/masakazuimai/items/e817cd060324baaf7214) (Qiita masakazuimai、16.4.6 / 16.5.0 の依存差分・ネイティブ部品欠落時の応答・比較スクリプト) ※2026-12-06 fetch
  > "safe mode で部品を外すと、両方200でも終了コード1でした。"
  > (セクション "手順3 画像の応答をスクリプトで比較します")
- [Next.js 16.5に上げるかの判断｜公式の4.2倍と手元の約2割、200でも元のままの画像](https://zenn.dev/orectic/articles/nextjs-16-5-upgrade-decision-local-measure) (Zenn、同一著者による同じ検証の判断編。本番と同じインストール条件で比べるチェックリスト) ※2026-12-06 fetch

**バージョン**: Next.js 16.5+（`experimental.imgOptSafeMode` は実験機能）
**確信度**: 中（設定キーは公式で確認。ネイティブ部品欠落時の挙動は 1 著者の検証による報告）
**最終更新**: 2026-12-06

---

### 9. 同じ URL のまま上書きする画像を `Cache-Control` なしで配信しない — URL に更新日時かハッシュを付け、レスポンスにキャッシュ期間を明示する

`Cache-Control` が無いレスポンスも、ブラウザは「最終更新からの経過時間の約 10%」を目安に保存して再利用することがある。古い画像ほど保存期間が長くなるため、「今日上げた画像の差し替えはすぐ反映されるのに、数か月前の画像は反映されない」という分かりにくい症状になる。
差し替えで URL が変わるようにし、キャッシュ期間は推測に任せずヘッダーで決める。

**根拠**:
- MDN: `Cache-Control` が無くても、条件を満たすレスポンスは保存・再利用される（ヒューリスティックキャッシュ）。期間は実装次第だが、仕様は経過時間の約 10% を勧めている。すべてのレスポンスで `Cache-Control` を明示すべきとされる
- MDN: 内容が変わったら URL を変える「キャッシュバスティング」なら長期間キャッシュでき、画像を含むサブリソースに使える
- 管理画面で写真を回転しても公開サイトに反映されない不具合で、当日の写真は反映され、8 か月前の写真だけ反映されなかった事例が報告されている

**コード例**:
```tsx
// Good: 差し替えると updatedAt が変わり、URL も変わる
<img
  src={`/images/${photo.id}.jpg?v=${photo.updatedAt.getTime()}`}
  alt={photo.alt}
  width={800}
  height={600}
/>

// Bad: 同じ URL のまま中身だけを上書きする
<img src={`/images/${photo.id}.jpg`} alt={photo.alt} width={800} height={600} />
```

```text
URL にバージョンが付く画像:   Cache-Control: public, max-age=31536000, immutable
URL を変えられない画像:       Cache-Control: no-cache（+ ETag / Last-Modified で再検証）
```

`next/image` を通す画像には、別に `minimumCacheTTL` の下限もかかる（#6）。

**アンチパターン**:
- 直近にアップロードした画像だけで差し替えを確認する（保存期間が短く、不具合が再現しない）
- バージョンの付かない URL に `immutable` を付ける

**出典引用**:
> "HTTP is designed to cache as much as possible, so even if no Cache-Control is given, responses will get stored and reused if certain conditions are met."
> ([HTTP caching - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching), セクション "Heuristic caching") ※2026-12-24に実際にfetch成功

> "だから、出品直後の写真なら回転がすぐ反映され、古い写真だけが反映されなかったのです。"
> ([画像を上書きしたのに反映されない。新しい写真は直るのに、古い写真だけ直らない理由](https://zenn.dev/mukuil_blog/articles/c27bb962a1b2ae), セクション "原因：Cache-Control がないと、ブラウザが保持期間を推定する") ※2026-12-24に実際にfetch成功

**出典**:
- [HTTP caching - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) (MDN、ヒューリスティックキャッシュとキャッシュバスティング) ※2026-12-24に実際にfetch成功
- [画像を上書きしたのに反映されない。新しい写真は直るのに、古い写真だけ直らない理由](https://zenn.dev/mukuil_blog/articles/c27bb962a1b2ae) (Zenn ムクイル、古い写真だけ反映されない症状の切り分けと `?v=` による対処) ※2026-12-24に実際にfetch成功

**バージョン**: HTTP 全般（フレームワーク非依存）
**確信度**: 高（キャッシュの挙動は MDN。症状は 1 記事の事例）
**最終更新**: 2026-12-24

---
