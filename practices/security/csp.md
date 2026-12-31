# Content Security Policy のベストプラクティス

> CSP は XSS の追加の守り。出力の仕方での対策は [`xss.md`](./xss.md) を参照。

## ルール

### 1. CSP は nonce か hash に `'strict-dynamic'` を組み合わせ、ホスト名の一覧や `'unsafe-inline'` に頼らない

許可したスクリプトだけを動かし、そのスクリプトが読み込むものにも許可を引き継ぐ。タグマネージャーなどが読み込む先を、1 つずつ登録しなくて済む。

| ページ | 方式 |
|---|---|
| リクエストごとに HTML を作る | nonce（毎回変わる値） |
| ビルド時に作る、CDN で配る | hash（スクリプトの内容から計算する値） |

**根拠**:
- `'unsafe-inline'` を許すと、注入されたインラインスクリプトも動く。CDN のホスト名を並べても、そこに置かれた別のファイルを経由して回避される
- `'strict-dynamic'` があると、`'self'`、`https:`、ホスト名は無視される。HTML に直接書いた自サイトの `<script src>` にも nonce が要る
- `onclick="..."` などの属性は、nonce では許可できない。`addEventListener` に置き換える
- 許可したスクリプトが、URL パラメーターなど信頼できない値から次の読み込み先を決めていると、その先も許可される
- `object-src 'none'` と `base-uri` の制限も要る。`<base>` を注入されると、相対パスのスクリプトの読み込み先が変わる

**コード例**:
```
# Good: https: と 'unsafe-inline' は、古いブラウザのための指定。今のブラウザは無視する
Content-Security-Policy:
  script-src 'nonce-{毎回変わる値}' 'strict-dynamic' https: 'unsafe-inline';
  object-src 'none';
  base-uri 'none';

# Bad: ホスト名の一覧と 'unsafe-inline' に頼る
Content-Security-Policy: script-src 'self' 'unsafe-inline' https://cdn.example.com;
```

**出典**:
- [Google Web Fundamentals: Strict CSP](https://web.dev/articles/strict-csp) (web.dev)
- [script-src - HTTP | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src) (MDN、`'strict-dynamic'` 指定時は `'self'` を含む allowlist と `'unsafe-inline'` が無視される) ※2026-12-20に実際にfetch成功
- [script-src-attr - HTTP | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src-attr) (MDN、インラインイベントハンドラは `script-src-attr` の対象で `addEventListener` へ置き換える) ※2026-12-20に実際にfetch成功

**バージョン**: CSP Level 3
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. CSP は Report-Only で違反を集めてから強制に切り替え、切り替えた後も監視する

いきなり強制すると、決済や分析などの正規の機能が止まる。`Content-Security-Policy-Report-Only` で配り、違反を直しながら、主要な機能を動かして確かめる。

**根拠**:
- 切り替えの条件は、期間ではなく「正規の機能の違反が無くなったこと」にする
- `'self'` は `blob:` を含まない。`new Worker(blobUrl)` や AudioWorklet を使うライブラリ（PDF や音声など）が止まる
- 許可する接続先を環境変数から組み立てると、設定が無いときに `undefined` という文字列が入る。URL として検証し、無ければビルドを失敗させる。本番にステージングの接続先を入れない
- 報告は、誰でも送れる信頼できない入力。大きさと形を検証し、送信の回数を制限する。URL のクエリには個人情報が入りうるので落とす
- `report-uri` は非推奨。`report-to` に対応していないブラウザのためだけに併記する。両者は、本文の形も違う
- 強制した後も、より厳しい案を Report-Only で並べて試せる

**コード例**:
```
Reporting-Endpoints: csp="/api/csp-report"
Content-Security-Policy-Report-Only: script-src 'nonce-{値}' 'strict-dynamic'; report-to csp
```

```ts
// app/api/csp-report/route.ts
import { z } from 'zod';

const MAX_BYTES = 64 * 1024;
const text = z.string().max(2_000);
const Reports = z
  .array(
    z.object({
      type: z.literal('csp-violation'),
      body: z.object({ documentURL: text, effectiveDirective: text, blockedURL: text.nullish() }),
    }),
  )
  .max(20);

const withoutQuery = (url: string) => url.split(/[?#]/, 1)[0];

export async function POST(request: Request) {
  // Good: 大きさと形を確かめ、必要な項目だけを記録する（回数の制限は CDN か WAF で行う）
  if (Number(request.headers.get('content-length') ?? Infinity) > MAX_BYTES) {
    return new Response(null, { status: 413 });
  }
  const parsed = Reports.safeParse(await request.json().catch(() => null));
  if (!parsed.success) return new Response(null, { status: 400 });

  for (const { body } of parsed.data) {
    logger.warn('csp violation', {
      page: withoutQuery(body.documentURL),
      directive: body.effectiveDirective,
      blocked: body.blockedURL ? withoutQuery(body.blockedURL) : null,
    });
  }
  return new Response(null, { status: 204 });
}

// Bad: 届いた JSON をそのままログに書く
// logger.warn('csp violation', await request.json());
```

**出典**:
- [MDN: Content-Security-Policy-Report-Only](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy-Report-Only) (MDN Web Docs)
- [MDN: CSPViolationReportBody](https://developer.mozilla.org/en-US/docs/Web/API/CSPViolationReportBody) (MDN Web Docs、report-to で届くレポートの配列形式と body のフィールド) ※2026-10-25 確認
- [MDN: CSP report-uri](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/report-uri) (MDN Web Docs、`application/csp-report` の `csp-report` 形式。report-to 対応ブラウザでは report-uri は無視される) ※2026-10-25 確認
- [script-src 'self' を強制したら blob: のワーカーが二度壊れた](https://qiita.com/Florian/items/e3db6da70cb913485041) (Qiita Florian、AudioWorklet と pdf.js のワーカーが enforce で壊れた事例と切り替え前のチェックリスト) ※2026-12-22に実際にfetch成功
- [I Shipped an Enforcing Content-Security-Policy on a Real Next.js](https://medium.com/@virendrapatil2902/i-shipped-an-enforcing-content-security-policy-on-a-real-next-js-4e12f83f2c28) (Medium、ビルド時 env var 埋め込みによるサイレント障害の実例) ※2026-07-24に実際にfetch成功

**バージョン**: CSP Level 3、Reporting API
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. Next.js の nonce は `proxy.ts` で作り、CSP をリクエストとレスポンスの両方のヘッダーに付ける

Next.js は、リクエスト側の CSP から nonce を読み取り、自分のスクリプトに付ける。レスポンスにだけ付けると、アプリのスクリプトがすべて止まる。

| 項目 | nonce（`proxy.ts`） | hash（`experimental.sri`） |
|---|---|---|
| ページの作り方 | 毎回の動的レンダリングが必須 | 静的なままでよい |
| Cache Components の静的なシェル | 使えない | 使える |
| 注意 | CDN でページを保存できない | 実験的。インラインスクリプトは対象外 |

**根拠**:
- ビルド時に作った HTML に nonce を入れると、全員に同じ値が配られ、意味がなくなる
- ルートの layout で `headers()` を読むと、配下の全ページが動的になる。応答時間とサーバーの費用に響くので、導入の前に必要性を確かめる
- `experimental.sri` が `integrity` を付けるのは、ビルドで作る JavaScript ファイルだけ。App Router がデータを渡すインラインスクリプトは許可されない、という報告がある。採用する前に Report-Only で確かめる
- `style-src` を nonce だけにすると、サーバーが出力した `style="..."` 属性も止まる。CSS に移すか、`style-src-attr` を別に決める
- CSP を `next.config.ts` にも書くと、両方の制限がかかり、正しい nonce でも止まる。静的なヘッダーは [`nextjs/security-headers.md`](../nextjs/security-headers.md) #1 で付け、CSP は 1 か所にする

**コード例**:
```ts
// proxy.ts
import { NextResponse, type NextRequest } from 'next/server';

export function proxy(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString('base64');
  const isDev = process.env.NODE_ENV === 'development'; // 開発時だけ、React が eval を使う
  const csp = [
    `default-src 'self'`,
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'${isDev ? " 'unsafe-eval'" : ''}`,
    `style-src 'self' ${isDev ? "'unsafe-inline'" : `'nonce-${nonce}'`}`,
    `img-src 'self' blob: data:`,
    `object-src 'none'`,
    `base-uri 'self'`,
    `form-action 'self'`,
    `frame-ancestors 'none'`,
  ].join('; ');

  const headers = new Headers(request.headers);
  headers.set('x-nonce', nonce);
  headers.set('Content-Security-Policy', csp); // Good: Next.js がここから nonce を読む

  const response = NextResponse.next({ request: { headers } });
  response.headers.set('Content-Security-Policy', csp);
  return response;
}

export const config = {
  matcher: [
    {
      source: '/((?!api|_next/static|_next/image|favicon.ico).*)',
      missing: [
        { type: 'header', key: 'next-router-prefetch' },
        { type: 'header', key: 'purpose', value: 'prefetch' },
      ],
    },
  ],
};
```

```tsx
// 外部のスクリプトには、自分で nonce を渡す
import { headers } from 'next/headers';
import Script from 'next/script';

export async function Analytics() {
  const nonce = (await headers()).get('x-nonce') ?? undefined;
  return <Script src="https://analytics.example.com/tag.js" nonce={nonce} />;
}

// Bad: x-nonce だけを渡し、リクエスト側の CSP を付け忘れる
```

**出典**:
- [Content Security Policy](https://nextjs.org/docs/app/guides/content-security-policy) (Next.js公式、nonce の仕組み、動的レンダリングの必須、`experimental.sri` の制約) ※2026-12-29 確認
- [Vercel 超え：Arkor は世界で唯一、Next.js の PPR でも Strict CSP に対応](https://zenn.dev/romanark/articles/arkor-ppr-strict-csp) (Zenn Arkor、`experimental.sri` はインラインの RSC スクリプトを許可できないという反例。自社ホスティングの紹介記事) ※2026-12-04に実際にfetch成功
- [Next.jsのサイトが全ページ毎回サーバー描画になっていた原因は、CSPのnonceだった](https://zenn.dev/kabubase/articles/zenn-shikenavi-static-csp) (Zenn 個人記事、ルートレイアウトの `headers()` による全ページ動的化の事例) ※2026-11-05 fetch

**バージョン**: Next.js 16+（v15 以前は `middleware.ts`）
**確信度**: 高
**最終更新**: 2026-12-29

---
