# Next.js App Router での i18n のベストプラクティス

言語ごとの URL、利用者の言語の判定、ライブラリの設定を扱う。

> Proxy の一般的な使い方は [`nextjs/middleware.md`](../nextjs/middleware.md)、`lang` 属性は [`web-standards/html.md`](../web-standards/html.md) #7 を参照。

## ルール

### 1. ロケールは URL のパスに含め、翻訳が実在するページだけを公開する

`/ja/about`・`/en/about` のように、言語ごとに別の URL にする。`canonical`・`hreflang`・サイトマップには、翻訳が実在する URL だけを載せる。

既定の言語にもパスを付けるか（`localePrefix: 'always'`）、付けないか（`'as-needed'`）は、最初に決めてそろえる。新しいサイトは `always`、既存の URL を残したいサイトは `as-needed` が向く。

**根拠**:
- Cookie やブラウザの設定だけで言語を切り替えると、同じ URL の内容が人によって変わる。検索エンジンが各言語のページを見つけられず、共有した相手にも違う言語で表示される
- `canonical` と `hreflang` は、ページごとに作る。layout に固定の URL を書くと、子ページの正規 URL がすべてトップページになる
- 各言語のページは、自分自身と、ほかの言語のページを互いに指す必要がある（Google）。`x-default` は任意で、付けるなら実在する URL を指す
- next-intl は、代替言語の URL を `Link` ヘッダーにも自動で付ける。記事ごとに翻訳の有無が違うなら `alternateLinks: false` にし、下の例のように自分で作る
- 静的生成の対象から外しただけでは、未翻訳のページは 404 にならない。表示するときにも翻訳の有無を確かめ、無ければ `notFound()` を呼ぶ（生成する件数は [`nextjs/caching.md`](../nextjs/caching.md) #7）
- サイトマップは、言語ごとの URL をそれぞれ 1 件として出し、どれにも同じ `alternates.languages` を付ける。記事ごとに 1 件だと、ほかの言語の URL が `<loc>` に載らない

**コード例**:
```ts
// Good: i18n/alternates.ts。実在する翻訳の URL だけを受け取る
import type { Metadata } from 'next';
import type { Locale } from 'next-intl';

export type TranslatedUrls = Partial<Record<Locale, string>>;

export function localeAlternates(current: Locale, urls: TranslatedUrls): Metadata['alternates'] {
  return { canonical: urls[current] ?? null, languages: urls };
}
```

```tsx
// Good: app/[locale]/articles/[id]/page.tsx。翻訳が無い言語は 404 にする
import type { Metadata } from 'next';
import { hasLocale } from 'next-intl';
import { notFound } from 'next/navigation';
import { localeAlternates } from '@/i18n/alternates';
import { routing } from '@/i18n/routing';
import { getArticleUrls } from '@/features/articles/server';

type Props = PageProps<'/[locale]/articles/[id]'>;

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { locale, id } = await params;
  if (!hasLocale(routing.locales, locale)) notFound();
  const urls = await getArticleUrls(id); // 例: { ja: 'https://example.com/ja/articles/1' }
  if (!urls[locale]) notFound();
  return { alternates: localeAlternates(locale, urls) };
}
```

```ts
// Bad: 英語版が無い記事でも、英語の URL を代替として案内する
const languages = Object.fromEntries(
  ['ja', 'en'].map((locale) => [locale, `https://example.com/${locale}${path}`]),
);
```

```ts
// Good: app/sitemap.ts。言語ごとの URL を、それぞれ 1 件にする
import type { MetadataRoute } from 'next';
import { listArticles } from '@/features/articles/server';

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const articles = await listArticles(); // urls は { ja: '…', en: '…' }。実在する翻訳だけ
  return articles.flatMap(({ urls, updatedAt }) =>
    Object.values(urls).map((url) => ({
      url,
      lastModified: updatedAt,
      alternates: { languages: urls },
    })),
  );
}
```

**アンチパターン**:
- 公開済みの URL を変えるときに、転送を用意しない。`next.config.ts` の `redirects()` で `permanent: true`（308）を指定する

**出典**:
- [Localized versions of your pages](https://developers.google.com/search/docs/specialty/international/localized-versions) (Google、相互に指す必要と x-default) ※2026-12-31 確認
- [Managing multi-regional and multilingual sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites) (Google、言語ごとに URL を分ける) ※2026-12-31 確認
- [Routing configuration](https://next-intl.dev/docs/routing/configuration) (next-intl、localePrefix と alternateLinks) ※2026-12-31 確認
- [generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata) (Next.js、alternates) ※2026-12-31 確認
- [Localized versions of your pages](https://developers.google.com/search/docs/specialty/international/localized-versions#sitemap) (Google、サイトマップで言語ごとの URL を示す例) ※2026-12-31 確認

**バージョン**: Next.js 16+ / next-intl 4+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. ロケールの無い URL だけを、利用者の選択とブラウザの設定から転送する

`/` のように言語の分からない URL だけを、「利用者が選んだ言語 → ブラウザの設定 → 既定の言語」の順に判断して転送する。`/en/...` のように言語が明示された URL は、別の言語へ転送しない。

next-intl を使うなら、この処理は `createMiddleware` に任せ、期待する転送先をテストで固定する。

**根拠**:
- 言語を明示した URL まで転送すると、共有したリンクが別の言語で開き、検索エンジンもほかの言語のページを読めない
- `Accept-Language` の解析には例外が多い。`en, *;q=0.5` の `*` は有効な指定だが、next-intl 4.17 では `en` も使われず、既定の言語になる。ブラウザ以外からのアクセスも大事なら、想定する値をテストに足して確かめる
- 中国語は、文字体系の扱いを決めておく。`zh-TW` は繁体字、`zh` は多くの環境で簡体字と解釈される。`zh-Hant` に対応していないときに簡体字と既定の言語のどちらを返すかを、テストに書く
- 自動の判定に基づく転送は、一時的な転送（307）にする。308 にすると、言語を変えた後も古い転送先がブラウザに残る
- 静的エクスポート（`output: 'export'`）では Proxy が動かない。`/` に言語を選ぶページを置き、すべての言語の URL を事前に生成する
- `as-needed` のサイトに一部の言語だけのページを置くと、別の言語の Cookie を持つ人は、存在しない `/ur/...` のような URL へ転送されて 404 になる。そのページは next-intl に渡す前に振り分け、別の言語の Cookie を付けたテストを書く

**コード例**:
```ts
// Good: proxy.ts
import createMiddleware from 'next-intl/middleware';
import { routing } from './i18n/routing';

export default createMiddleware(routing);

export const config = {
  // API と静的ファイルを除く。ドットを含むページがあるなら、そのパスを別に足す
  matcher: '/((?!api|trpc|_next|_vercel|.*\\..*).*)',
};
```

```ts
// Good: proxy.test.ts。対応は ja と en、既定は ja
import { NextRequest } from 'next/server';
import { expect, test } from 'vitest';
import proxy from './proxy';

function redirectPath(path: string, headers: Record<string, string>) {
  const response = proxy(new NextRequest(`https://example.com${path}`, { headers }));
  const location = response.headers.get('location');
  return location && new URL(location).pathname;
}

test.each([
  ['en-US,en;q=0.9', '/en'],
  ['fr', '/ja'],
  ['', '/ja'],
])('Accept-Language が %s なら %s へ転送する', (language, expected) => {
  expect(redirectPath('/', { 'accept-language': language })).toBe(expected);
});

test('利用者が選んだ言語を優先する', () => {
  expect(redirectPath('/', { 'accept-language': 'ja', cookie: 'NEXT_LOCALE=en' })).toBe('/en');
});

test('言語を明示した URL は転送しない', () => {
  expect(redirectPath('/en/about', { 'accept-language': 'ja' })).toBeNull();
});
```

```ts
// Bad: 言語を明示した URL も、ブラウザの設定で上書きする
import { NextRequest, NextResponse } from 'next/server';

export function proxy(request: NextRequest) {
  const isJapanese = request.headers.get('accept-language')?.startsWith('ja');
  if (isJapanese && !request.nextUrl.pathname.startsWith('/ja')) {
    return NextResponse.redirect(new URL('/ja', request.url));
  }
  return NextResponse.next();
}
```

**出典**:
- [Proxy / middleware](https://next-intl.dev/docs/routing/middleware) (next-intl、判定の順序と matcher) ※2026-12-31 確認
- [Managing multi-regional and multilingual sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites) (Google、推測による自動転送を避ける) ※2026-12-31 確認
- [proxy.js](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) (Next.js) ※2026-12-31 確認
- [Static Exports](https://nextjs.org/docs/app/guides/static-exports) (Next.js、対応しない機能) ※2026-12-31 確認
- [Routing configuration](https://next-intl.dev/docs/routing/configuration#locale-prefix-as-needed) (next-intl 公式、Cookie による転送) ※2026-12-31 確認

**バージョン**: Next.js 16+ / next-intl 4+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. App Router の新しいプロジェクトでは `next-intl` を使い、設定を 1 か所に置く

ロケールの一覧を `routing` にまとめ、表示言語の決定・辞書の読み込み・リンクのすべてで使う。`[locale]` の値は `next/root-params` から取得し、`hasLocale()` で検証する。

ほかのライブラリで動いている既存のプロジェクトを、乗り換えるためだけに書き換える必要はない。

**根拠**:
- next-intl は Server Component と Client Component の両方に対応し、ICU MessageFormat と型によるキーの検証を使える
- `setRequestLocale` と `requestLocale` は、`next/root-params` が使えるようになる前の方式で、公式が推奨しなくなった
- URL から来る値は任意の文字列なので、型アサーションで対応言語とみなさない。`hasLocale()` で確かめ、対応していなければ `notFound()` にする
- `createNavigation()` の `Link` は、ロケールを自動で付ける。`usePathname()` はロケールを除いたパスを返し、`redirect()` には `{ href, locale }` を渡す
- Server Component から描画した `NextIntlClientProvider` は、辞書を含む設定を引き継ぐ。辞書が大きいなら `messages={null}` で止め、必要な部分にだけ渡す（[`nextjs/server-components.md`](../nextjs/server-components.md) #2）
- 辞書のキーと引数の型は [`i18n/message-catalog.md`](./message-catalog.md) #3

**コード例**:
```ts
// Good: i18n/routing.ts
import { defineRouting } from 'next-intl/routing';

export const routing = defineRouting({ locales: ['ja', 'en'], defaultLocale: 'ja' });
```

```ts
// Good: i18n/navigation.ts。next/link と next/navigation の代わりに使う
import { createNavigation } from 'next-intl/navigation';
import { routing } from './routing';

export const { Link, redirect, usePathname, useRouter, getPathname } = createNavigation(routing);
```

```ts
// Good: i18n/request.ts。すべてのページが app/[locale]/ の下にある場合
import { hasLocale } from 'next-intl';
import { getRequestConfig } from 'next-intl/server';
import { notFound } from 'next/navigation';
import * as rootParams from 'next/root-params';
import { routing } from './routing';

export default getRequestConfig(async ({ locale }) => {
  // locale は、getTranslations({ locale }) のように明示された場合だけ入る
  const candidate = locale ?? (await rootParams.locale());
  if (!hasLocale(routing.locales, candidate)) notFound();

  return {
    locale: candidate,
    messages: (await import(`./messages/${candidate}.json`)).default,
    timeZone: 'Asia/Tokyo',
  };
});
```

```tsx
// Good: 言語の切り替え。パスを文字列で置き換えない
import { useLocale } from 'next-intl';
import { Link, usePathname } from '@/i18n/navigation';
import { routing } from '@/i18n/routing';

const names = { ja: '日本語', en: 'English' };

export function LanguageSwitcher() {
  const current = useLocale();
  const pathname = usePathname();
  return routing.locales.map((locale) => (
    <Link
      key={locale}
      href={pathname}
      locale={locale}
      lang={locale}
      aria-current={locale === current ? 'true' : undefined}
    >
      {names[locale]}
    </Link>
  ));
}
```

```ts
// Bad: 検証せずに型だけを合わせ、任意の文字列でファイルを読みに行く
const { locale } = (await params) as { locale: 'ja' | 'en' };
const messages = (await import(`./messages/${locale}.json`)).default;
```

**アンチパターン**:
- 上の `LanguageSwitcher` は `?` 以降の検索条件を引き継がない。必要なら `useSearchParams()` の値を `href` に足し、`<Suspense>` で囲む

**出典**:
- [Setup locale-based routing](https://next-intl.dev/docs/routing/setup) (next-intl、root-params を使う構成) ※2026-12-31 確認
- [Request configuration](https://next-intl.dev/docs/usage/configuration) (next-intl、requestLocale の扱いと Provider の引き継ぎ) ※2026-12-31 確認
- [Navigation APIs](https://next-intl.dev/docs/routing/navigation) (next-intl) ※2026-12-31 確認
- [Internationalization](https://nextjs.org/docs/app/guides/internationalization) (Next.js) ※2026-12-31 確認

**バージョン**: Next.js 16.3+（`next/root-params`）/ next-intl 4+
**確信度**: 高
**最終更新**: 2026-12-31

---
