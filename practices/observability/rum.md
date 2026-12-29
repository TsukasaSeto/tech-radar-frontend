# Real User Monitoring（RUM）のベストプラクティス

> 指標の改善方法は [`performance/core-web-vitals.md`](../performance/core-web-vitals.md) を参照。

## ルール

### 1. Web Vitals は `web-vitals` で実ユーザーから集め、1 つの指標を 1 件として送る

Next.js では `useReportWebVitals` を、専用の Client Component で呼ぶ。指標は途中で更新されるので、ID ごとに最新の値を持っておき、ページが隠れるときにまとめて送る。

**根拠**:
- 同じ指標のコールバックは複数回呼ばれることがある。届くたびに `value` を分布へ足すと、途中の値も別の 1 件として数えられ、p75 がずれる
- 値が届いたときには、すでに次の画面へ移っていることがある。`window.location` ではなく、指標が持つ `navigationURL` を使う
- Next.js 16.5.3 の `useReportWebVitals` は、画面遷移（soft navigation）の指標も報告する。`navigationType` も送り、ページの読み込みと分けて集計する（#5）
- `useReportWebVitals` に渡す関数の参照が変わると、指標が重複して届く。モジュールの直下で定義した関数を渡す
- `sendBeacon` は、キューに積めないと `false` を返す。そのときは `fetch` の `keepalive` で送る

**コード例**:
```ts
// lib/web-vitals.ts
type VitalMetric = {
  id: string;
  name: string;
  value: number;
  rating: 'good' | 'needs-improvement' | 'poor';
  navigationType: string;
  navigationURL?: string;
};

const latest = new Map<string, object>();
const sent = new Set<string>();

export function collectVital(metric: VitalMetric) {
  if (sent.has(metric.id)) return; // 1 指標 1 件。送信後の更新は捨てる
  latest.set(metric.id, {
    id: metric.id,
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    navigationType: metric.navigationType,
    path: new URL(metric.navigationURL ?? location.href, location.origin).pathname,
  });
}

export function flushVitals() {
  if (document.visibilityState !== 'hidden' || latest.size === 0) return;
  const body = JSON.stringify([...latest.values()]);
  for (const id of latest.keys()) sent.add(id);
  latest.clear();
  if (navigator.sendBeacon('/api/vitals', body)) return;
  void fetch('/api/vitals', { method: 'POST', body, keepalive: true });
}
```

```tsx
// app/_components/web-vitals.tsx（layout.tsx に <WebVitals /> を置く）
'use client';
import { useReportWebVitals } from 'next/web-vitals';
import { useEffect } from 'react';
import { collectVital, flushVitals } from '@/lib/web-vitals';

export function WebVitals() {
  useReportWebVitals(collectVital);
  useEffect(() => {
    // web-vitals は capture 段階で最後の値を報告するので、capture を付けずに受ければその後に動く
    window.addEventListener('visibilitychange', flushVitals);
    return () => window.removeEventListener('visibilitychange', flushVitals);
  }, []);
  return null;
}
```

タブを隠した後に CLS や INP が悪化した分は、この方法では入らない。含めたい場合は更新のたびに送り、受信側で ID ごとに最新の 1 件へまとめる。

**出典**:
- [web-vitals](https://github.com/GoogleChrome/web-vitals) (GoogleChrome公式、まとめて送る方法、`navigationURL`) ※2026-12-29 確認
- [useReportWebVitals](https://nextjs.org/docs/app/api-reference/functions/use-report-web-vitals) (Next.js公式) ※2026-10-25 確認
- [Next.js 16.5.3 の web-vitals.ts](https://github.com/vercel/next.js/blob/v16.5.3/packages/next/src/client/web-vitals.ts) (Next.js公式リポジトリ、`reportSoftNavs`) ※2026-12-29 確認
- [Navigator.sendBeacon()](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon) (MDN) ※2026-10-25 確認

**バージョン**: web-vitals 6、Next.js 16.5
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. RUM の抽出率は費用で決め、率を変えたページは分けて評価する

抽出するかどうかは、ページの読み込みかセッションの単位で 1 回だけ決める。重要なページだけ率を上げるなら、全体の集計に混ぜない。

**根拠**:
- 指標ごとに抽選すると、同じ訪問の LCP と INP がそろわず、原因を調べられない
- 決済ページだけを 100% 集めて全体の p75 に混ぜると、決済ページの割合が実際より大きくなり、数字が偏る。ページごとに見るか、抽出率で重みを付ける
- Datadog の `sessionReplaySampleRate` は、抽出済みのセッションに対する割合。`sessionSampleRate: 10` と `5` の組み合わせなら、録画されるのは全体の 0.5%
- 件数が少ないと p75 は大きく揺れる。アクセスの少ないページは率を上げるか、集計期間を延ばす

**コード例**:
```ts
import { datadogRum } from '@datadog/browser-rum';

datadogRum.init({
  applicationId: process.env.NEXT_PUBLIC_DD_APPLICATION_ID!,
  clientToken: process.env.NEXT_PUBLIC_DD_CLIENT_TOKEN!,
  sessionSampleRate: 10,       // 全セッションの 10%
  sessionReplaySampleRate: 5,  // そのうちの 5%（全体の 0.5%）
  defaultPrivacyLevel: 'mask-user-input',
});
```

**出典**:
- [Configure Your Setup for Browser RUM Sampling](https://docs.datadoghq.com/real_user_monitoring/guide/sampling-browser-plans/) (Datadog公式、2 つの率の関係) ※2026-12-29 確認

**バージョン**: ツール非依存（例は @datadog/browser-rum 5+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. Web Vitals は p75 で評価し、ページのテンプレートと遷移の種類ごとに分けて集計する

良好と判定する閾値は、LCP 2.5 秒以下、INP 200ms 以下、CLS 0.1 以下で、いずれも p75 で見る。`web-vitals` の `LCPThresholds` などを使い、自前で数値を持たない。
Lighthouse は原因の調査に使い、総合スコアを目標にしない。

**根拠**:
- Google は Core Web Vitals を p75 で判定し、検索のランキングシステムでも使う。ただし、良好なら上位に表示されるという保証はない
- Lighthouse の総合スコアは複数の指標の加重平均で、INP を含まない。どの指標が悪いかが見えず、実ユーザーの体験とも一致しないことがある
- 生のパスで集計すると、1 ページあたりの件数が足りず p75 が安定しない。タグの種類も増え続ける。数字や UUID の置き換えだけでは、記事の slug などが残るので、ルートの一覧と照合する
- 受信 API は誰でも呼べる。指標名と数値の範囲を検証し、知らないパスは `other` にまとめる

**コード例**:
```ts
// app/api/vitals/route.ts
import { z } from 'zod';
import { recordVital } from '@/lib/metrics'; // 分布として記録する自前の関数

const Vitals = z.array(z.object({
  name: z.enum(['LCP', 'INP', 'CLS', 'FCP', 'TTFB']),
  value: z.number().nonnegative().max(600_000),
  navigationType: z.string().max(32),
  path: z.string().max(2048),
})).max(50);

const ROUTES: [RegExp, string][] = [
  [/^\/$/, '/'],
  [/^\/products\/[^/]+$/, '/products/[slug]'],
];

export async function POST(request: Request) {
  const parsed = Vitals.safeParse(await request.json().catch(() => null));
  if (!parsed.success) return new Response(null, { status: 400 });

  for (const { name, value, navigationType, path } of parsed.data) {
    const route = ROUTES.find(([pattern]) => pattern.test(path))?.[1] ?? 'other';
    recordVital(name, value, { route, navigationType });
  }
  return new Response(null, { status: 204 });
}
```

**出典**:
- [Defining the Core Web Vitals metrics thresholds](https://web.dev/articles/defining-core-web-vitals-thresholds) (web.dev)
- [web-vitals: Rating Thresholds](https://github.com/GoogleChrome/web-vitals#rating-thresholds) (GoogleChrome公式、閾値のエクスポート) ※2026-10-25 確認
- [Understanding page experience](https://developers.google.com/search/docs/appearance/page-experience) (Google検索セントラル、ランキングでの扱い) ※2026-12-29 確認
- [Lighthouseのパフォーマンススコアが改善の手がかりにならない理由](https://zenn.dev/miyanaga/articles/zenn-2026-12-25) (Zenn、加重平均で失われる情報) ※2026-12-25 fetch

**バージョン**: web-vitals 4+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 遅い INP は、attribution ビルドで操作した要素と原因のスクリプトを突き止める

`web-vitals/attribution` の `onINP` は、操作された要素、遅れの内訳、最も長く動いたスクリプトを返す。INP が 200ms を超えたときだけ、必要な項目を送る。改善方法は [`performance/core-web-vitals.md`](../performance/core-web-vitals.md) #3 を参照。

| 長い部分 | 疑うもの |
|---|---|
| `inputDelay` | 操作の前から動いていた別の処理 |
| `processingDuration` | イベントハンドラの中の処理 |
| `presentationDelay` | 再レンダリング、レイアウト、大きな DOM |

**根拠**:
- 数値だけでは、どの操作を直せばよいか分からない
- 原因のスクリプトは Long Animation Frames API から得ている。対応は Chrome 123 以降で、ほかのブラウザでは `longestScript` が空になる
- 別オリジンのスクリプトや、ごく短い実行は記録されないことがある
- INP はページごとの代表値なので、`onINP` で遅い操作をすべて列挙できるわけではない
- `processedEventEntries` は web-vitals 6 から既定で空になった。使うなら `includeProcessedEventEntries: true` を渡す

**コード例**:
```ts
import { onINP } from 'web-vitals/attribution';

onINP(({ id, value, attribution }) => {
  if (value <= 200) return;
  const script = attribution.longestScript;
  navigator.sendBeacon('/api/slow-interactions', JSON.stringify({
    id, // #1 と同じく、受信側で ID ごとに最新の 1 件へまとめる
    value,
    target: attribution.interactionTarget,
    inputDelay: attribution.inputDelay,
    processingDuration: attribution.processingDuration,
    presentationDelay: attribution.presentationDelay,
    script: script && {
      url: script.entry.sourceURL,
      invoker: script.entry.invoker,
      subpart: script.subpart,
    },
  }));
});
```

**出典**:
- [web-vitals: Attribution build](https://github.com/GoogleChrome/web-vitals#attribution-build) (GoogleChrome公式) ※2026-12-29 確認
- [web-vitals CHANGELOG](https://github.com/GoogleChrome/web-vitals/blob/main/CHANGELOG.md) (GoogleChrome公式、v6 の既定値の変更) ※2026-12-29 確認
- [Long Animation Frames API](https://developer.chrome.com/docs/web-platform/long-animation-frames) (Chrome for Developers)

**バージョン**: web-vitals 6（`longestScript`）、Chrome 123+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. SPA の画面遷移の Web Vitals は、ページの読み込みと分けて評価する

ページの読み込みと、JavaScript だけで切り替わる画面遷移（soft navigation）を 1 つの p75 に混ぜない。ダッシュボードとアラートは `navigationType` などで絞り込む。

**根拠**:
- 画面遷移は HTML の取得がなく JavaScript も実行済みなので、LCP が速く出やすい。混ぜると、何も改善していないのに全体の値が良くなる
- 分けて計測しないと、遷移後に起きた CLS や INP が、最初に開いたページの値に含まれる
- ページの読み込み用の閾値を、画面遷移の LCP にそのまま当てはめない
- 報告するのは Chromium 151 以降だけで、判定条件は今後変わる可能性がある。結果は一部の利用者のもの
- 計測ツールの更新で既定が変わることがある。Sentry SDK v11 と `@vercel/speed-insights` 2.1 以降は、既定で画面遷移も計測する。更新した前後の値を、改善の成果として比べない。課金対象の件数が増えることもある

**コード例**:
```ts
import { onLCP } from 'web-vitals';

// Good: 遷移の種類を付けて記録し、集計で分ける
onLCP(({ value, navigationType }) => {
  record('lcp', value, { navigationType }); // 画面遷移なら 'soft-navigation'
}, { reportSoftNavs: true });

// Bad: 種類を捨てて 1 つの p75 にまとめる
// onLCP(({ value }) => record('lcp', value), { reportSoftNavs: true });
```

**出典**:
- [web-vitals: Report metrics for soft navigations](https://github.com/GoogleChrome/web-vitals#report-metrics-for-soft-navigations) (GoogleChrome公式) ※2026-12-29 確認
- [Measuring soft navigation web vitals](https://blog.sentry.io/measuring-soft-navigation-web-vitals/) (Sentry公式ブログ) ※2026-10-29 fetch
- [Speed Insights now measures soft navigations](https://vercel.com/changelog/speed-insights-now-measures-soft-navigations) (Vercel公式) ※2026-11-18 fetch

**バージョン**: web-vitals 6、Chromium 151+
**確信度**: 高
**最終更新**: 2026-12-29

---
