# 画像最適化のベストプラクティス

> LCP 画像の優先度は [`core-web-vitals.md`](./core-web-vitals.md) #1、遅延読み込みは [`web-standards/html.md`](../web-standards/html.md) #12 を参照。

## ルール

### 1. `next/image` の `sizes` を実際の表示幅に合わせる

Next.js では、写真などのラスター画像に `next/image` を使う。`fill` を使う画像と、CSS で表示幅が変わる画像には、必ず `sizes` を書く。`sizes` はブラウザに画像を選ばせるための情報で、表示幅そのものは CSS で決める。

| 画像 | 指定 |
|---|---|
| 固定幅（アバターなど） | `width` / `height` だけでよい。1x / 2x の画像が用意される |
| 幅が変わる画像 | `width` / `height` と `sizes`、表示幅を決める CSS |
| 親要素を埋める画像 | `fill` と `sizes`、親に `position: relative` と縦横比 |
| SVG | 最適化の対象にならないので、そのまま配信する |

**根拠**:
- `fill` で `sizes` を省くと、ブラウザは表示幅を画面全体とみなし、必要以上に大きな画像を選ぶ
- PC 用とモバイル用の画像を両方置いて `display: none` で切り替えると、`loading="eager"` にした時点で隠れた側も読み込まれる。構図を変えたい場合は `<picture>` で 1 つにまとめる（次のルール。`next/image` では `getImageProps()` を使う）

**コード例**:
```tsx
// Good: モバイルは全幅、それ以外は半幅で表示する
<Image
  src="/card.jpg"
  alt="カード"
  width={600}
  height={400}
  className="h-auto w-full md:w-1/2"
  sizes="(max-width: 767px) 100vw, 50vw"
/>

// Bad: 幅が変わるのに sizes がない
<Image src="/card.jpg" alt="カード" width={600} height={400} className="h-auto w-full md:w-1/2" />
```

**出典**:
- [Image Component: sizes](https://nextjs.org/docs/app/api-reference/components/image#sizes) (Next.js公式) ※2026-12-29 確認
- [LCP の画像を eager にしたら、隠れている側の画像も読み込まれた](https://zenn.dev/kodomo_news/articles/243-eager-lcp-image-loads-hidden-twin) (Zenn) ※2026-10-16 fetch

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. `<picture>` 要素と `srcset` でレスポンシブ画像を最適化する（Next.js 外の場合）

Next.js を使わない環境（静的HTML・その他フレームワーク）では `<picture>` 要素と
`srcset` 属性を使い、デバイスの解像度・ビューポートに最適な画像を配信する。
大きさを切り替えるだけなら `<img srcset sizes>` で足りる。`<picture>` は、形式のフォールバックか構図の切り替えが必要なときに使う。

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

<!-- 構図の切り替え: 縦横比が違う source には width / height を書き、レイアウトのずれを防ぐ -->
<picture>
  <source
    media="(max-width: 768px)"
    srcset="/hero-mobile.avif"
    type="image/avif"
    width="750"
    height="1000"
  />
  <source
    media="(max-width: 768px)"
    srcset="/hero-mobile.webp"
    type="image/webp"
    width="750"
    height="1000"
  />
  <img src="/hero-desktop.jpg" alt="ヒーロー" width="1200" height="630" />
</picture>
```

**出典**:
- [MDN: Responsive images](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) (MDN Web Docs)
- [MDN: The picture element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) (MDN Web Docs)

**バージョン**: HTML5（全モダンブラウザ対応）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. `images.remotePatterns` は、必要なホストとパスだけをすべての項目を書いて許可する

`next/image` は、許可した外部 URL をサーバー側で取得する。攻撃者が内容を置けるホストや広いワイルドカードを許可すると、内部ネットワークへのリクエストを誘発される（SSRF）おそれがある。

**根拠**:
- `protocol` / `port` / `pathname` / `search` を省くと `**`（すべて許可）とみなされる。公式は省略を勧めていない
- 許可した URL からのリダイレクト先は、`remotePatterns` で検査されない。不要なら `maximumRedirects: 0` にする
- `images.domains` は非推奨。`remotePatterns` へ移すときに `hostname: '**'` で警告だけを消さない
- 許可範囲を絞っても、Next.js 本体の脆弱性は防げない。パッチの適用は [`security/dependency-security.md`](../security/dependency-security.md) #10 に従う

**コード例**:
```ts
// Good
const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'images.example.com', port: '', pathname: '/uploads/**', search: '' },
    ],
    maximumRedirects: 0,
  },
};

// Bad: どのホストの画像も取得してしまう
const badConfig: NextConfig = {
  images: { remotePatterns: [{ hostname: '**' }] },
};
```

**出典**:
- [Image Component: remotePatterns](https://nextjs.org/docs/app/api-reference/components/image#remotepatterns) (Next.js公式、省略時の扱い、リダイレクト、`maximumRedirects`) ※2026-12-29 確認
- [September 2026 Security Release](https://nextjs.org/blog/september-2026-security-release) (Next.js公式ブログ、許可済み URL を経由する SSRF) ※2026-09-30 fetch

**バージョン**: Next.js 16+（`maximumRedirects`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 自前ホスティングでは、`/_next/image` が本当に変換しているかを本番と同じ条件で確かめる

画像処理のネイティブ部品が入っていないと、`/_next/image` は HTTP 200 のまま元の画像を返すことがある。ステータスコードではなく、形式と寸法で判定する。`experimental.imgOptSafeMode`（Next.js 16.5+）を有効にするときや、Next.js・ベースイメージを変えるときに行う。

**確認手順**:
1. 本番と同じ OS・アーキテクチャ・インストール方法（`npm ci --omit=optional` の有無など）でビルドする
2. 十分に大きい静的な PNG か JPEG を検査用に用意する。SVG とアニメーション画像は、正常でも元のまま返る
3. `/_next/image` の応答が WebP などに変わり、幅が指定した値になっているかを確かめる
4. サーバーログに、画像処理の初期化失敗の警告がないかを見る

**根拠**:
- safe mode の部品は、プラットフォームごとの optional dependency として入る。開発機で動いても、本番のイメージに入っているとは限らない
- Vercel など独自の画像最適化を持つ基盤では、`imgOptSafeMode` は無視されうる

**コード例**:
```bash
# w と q は、プロジェクトの deviceSizes / imageSizes / qualities にある値を使う
curl -sf -H 'Accept: image/webp' -o out.webp \
  "$BASE/_next/image?url=%2Fcheck%2Flarge.png&w=640&q=75"
node -e "
require('sharp')('out.webp').metadata().then(({ format, width }) => {
  console.log(format, width);
  if (format !== 'webp' || width !== 640) process.exit(1);
});"
```

**出典**:
- [Next.js 16.5](https://nextjs.org/blog/next-16-5) (Next.js公式ブログ、safe mode と無視される条件) ※2026-12-06 fetch
- [Next.js 16.5の画像最適化が効いているかをcurlとシェルで確かめる](https://qiita.com/masakazuimai/items/e817cd060324baaf7214) (Qiita、部品がない環境での応答) ※2026-12-06 fetch

**バージョン**: Next.js 16.5+（`imgOptSafeMode` は実験機能）
**確信度**: 中
**最終更新**: 2026-12-29

---

### 5. 内容を差し替える画像は URL も変え、キャッシュ期間を明示する

同じ URL のまま中身だけを上書きすると、ブラウザや画像最適化のキャッシュが残り、古い画像が表示され続ける。URL にハッシュか更新日時を入れる。

| 画像 | `Cache-Control` |
|---|---|
| URL にハッシュや版が入る | `public, max-age=31536000, immutable` |
| URL を変えられない | `no-cache`（ETag / Last-Modified で再検証） |

**根拠**:
- `Cache-Control` がない応答も、ブラウザは最終更新からの経過時間をもとに保存期間を推定する。古い画像ほど長く残るため、「新しい画像の差し替えは反映されるのに、古い画像だけ反映されない」症状になる
- `next/image` で変換した画像の有効期間は、`minimumCacheTTL`（Next.js 16 の既定は 4 時間）と元画像の `Cache-Control` の長い方になる。`minimumCacheTTL` は下限なので、短くしても元画像の期間が長ければ効かない
- 変換済みのキャッシュを外から消す仕組みはない。差し替えには URL の変更が要る
- OGP 画像は `/_next/image` を通さず、画像の URL を直接指定する

**コード例**:
```tsx
// Good: 差し替えると URL も変わる
<img src={`/images/${photo.id}-${photo.contentHash}.jpg`} alt={photo.alt} width={800} height={600} />

// Bad: 同じ URL のまま上書きする
<img src={`/images/${photo.id}.jpg`} alt={photo.alt} width={800} height={600} />
```

**アンチパターン**:
- 直前にアップロードした画像だけで差し替えを確認する（保存期間が短く、不具合が再現しない）
- `?v=` で版を付けたローカル画像を `next/image` に渡し、`images.localPatterns` の `search` を設定しない

**出典**:
- [HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) (MDN、保存期間の推定とキャッシュバスティング) ※2026-12-24 fetch
- [Image Component: minimumCacheTTL](https://nextjs.org/docs/app/api-reference/components/image#minimumcachettl) (Next.js公式、長い方が採用されること、無効化の手段がないこと) ※2026-12-29 確認
- [画像を上書きしたのに反映されない](https://zenn.dev/mukuil_blog/articles/c27bb962a1b2ae) (Zenn、古い画像だけ反映されない症状) ※2026-12-24 fetch

**バージョン**: HTTP 全般。`minimumCacheTTL` の既定値は Next.js 16+
**確信度**: 高
**最終更新**: 2026-12-29

---
