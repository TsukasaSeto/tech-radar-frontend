# カスタムメトリクスのベストプラクティス

> OpenTelemetry の初期化と送信先の設定は [`tracing.md`](./tracing.md) #1、Web Vitals は [`rum.md`](./rum.md)、ログやトレースとの使い分けは [`logging.md`](./logging.md) #4 を参照。

## ルール

### 1. 稼働の指標と業務の成果を別々に測り、率は分母と分子をそろえて計算する

CPU やレイテンシが正常でも、利用者が目的を果たせているとは限らない。「決済の成功数」のような業務の指標を、試行・成功・失敗の組で記録する。

| 種類 | 記録するもの | 例 |
|---|---|---|
| Counter | 回数 | 決済の試行、成功、失敗 |
| Histogram / Distribution | 値の分布 | API の応答時間、カートの点数 |
| Gauge | その時点の値 | キューの滞留数 |

**根拠**:
- 失敗率の分母は試行数、離脱率の分母は開始した人数。例外の件数から離脱率は出せない。画面を閉じた人は例外を起こさない（離脱の測り方は #4）
- 属性には、失敗理由のコードのような決まった種類の値を入れる。エラーメッセージの全文は、種類が増え続けるうえ個人情報も混ざる
- 値の種類が多い属性を持てるかは送信先で違う。Prometheus などの時系列データベースでは、ユーザー ID を入れるとその数だけ時系列が増える。Sentry の Application Metrics は `user.id` での集計に対応している
- エラーにならない異常（決済拒否の急増など）は、エラー追跡だけでは気づけない

**コード例**:
```ts
import { metrics } from '@opentelemetry/api';

const meter = metrics.getMeter('checkout');
const attempts = meter.createCounter('app.payment.attempts');
const results = meter.createCounter('app.payment.results');

export async function pay(order: Order) {
  attempts.add(1, { method: order.paymentMethod });
  try {
    const result = await submitPayment(order);
    // Good: 拒否は例外ではないが、業務上の失敗として数える
    results.add(1, { outcome: result.ok ? 'success' : result.declineCode });
    return result;
  } catch (error) {
    results.add(1, { outcome: 'error' });
    throw error;
  }
}

// Bad: 例外の件数を「離脱数」と呼ぶ
// catch { checkoutAbandoned.add(1) }
```

**出典**:
- [Metrics](https://opentelemetry.io/docs/concepts/signals/metrics/) (OpenTelemetry公式、計器の種類)
- [Metrics](https://docs.sentry.io/platforms/javascript/guides/nextjs/metrics/) (Sentry公式、属性と `user.id`) ※2026-12-29 確認
- [Should you use a log or a metric?](https://blog.sentry.io/when-you-need-a-metric/) (Sentry公式ブログ) ※2026-10-22 fetch

**バージョン**: @opentelemetry/api 1.3+。Sentry で送る場合は @sentry/nextjs 10.25+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 応答時間は平均ではなく分布で記録し、パーセンタイルで見る

応答時間は Histogram で記録し、p50・p75・p95・p99 を並べて見る。平均値だけを記録すると、遅い側の体験が見えず、後からパーセンタイルも計算できない。

**根拠**:
- p99 は「99% の測定値がこの値以下」という境界で、「最も遅い 1% の利用者」ではない。利用者単位で見たいなら、利用者ごとに集計する
- サーバーごとに計算した p99 を平均しても、全体の p99 にはならない。分布のまま集めてから計算する
- バケットの境界は、目標値の前後を細かくする。粗いと推定の誤差が大きくなる
- 属性の URL はテンプレート（`/users/{id}`）にする。生のパスを入れると時系列が際限なく増える

**コード例**:
```ts
import { metrics } from '@opentelemetry/api';

const duration = metrics.getMeter('api-client').createHistogram('app.api.duration', {
  unit: 'ms',
  advice: { explicitBucketBoundaries: [50, 100, 200, 300, 500, 1000, 2000, 5000] },
});

// template には '/users/{id}'、url には実際の URL を渡す
export async function measuredFetch(template: string, url: string, init?: RequestInit) {
  const start = performance.now();
  let status: number | undefined;
  try {
    const res = await fetch(url, init);
    status = res.status;
    return res;
  } finally {
    duration.record(performance.now() - start, {
      'url.template': template,
      'http.request.method': init?.method ?? 'GET',
      ...(status === undefined
        ? { 'error.type': 'network' }
        : { 'http.response.status_code': status }),
    });
  }
}

// Bad: 平均値だけを記録する
// meter.createObservableGauge('api.avg_latency')
```

**出典**:
- [HTTP attributes](https://opentelemetry.io/docs/specs/semconv/registry/attributes/http/) (OpenTelemetry公式、`http.method` / `http.status_code` は現在の名前に置き換えられた)
- [Histograms and summaries](https://prometheus.io/docs/practices/histograms/) (Prometheus公式、集約とバケットの選び方)
- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) (Google SRE Book、平均値の問題)

**バージョン**: @opentelemetry/api 1.7+（`advice`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. アラートは SLO から逆算し、長短 2 つの期間がそろって悪化したときに発火させる

固定のしきい値ではなく、SLO で許される失敗の量（エラーバジェット）を消費する速さで判定する。今すぐ人が動く必要があるものだけを呼び出しの対象にする。

30 日間の SLO での目安:

| 長い期間 | 短い期間 | 消費速度 | 消費する予算 |
|---|---|---|---|
| 1 時間 | 5 分 | 14.4 倍 | 2% |
| 6 時間 | 30 分 | 6 倍 | 5% |

**根拠**:
- 長い期間だけで判定すると、復旧した後も鳴り続ける。短い期間は長い期間の 1/12 が目安
- 誤報が多いアラートは無視されるようになり、本物の障害を見落とす
- SLO をまだ決めていない指標は、過去の分布から決めたしきい値で始め、呼び出しではなく通知にとどめる
- Web Vitals の p75 や決済の成功率など、利用者側の指標も対象にする
- アラートの定義はコードで管理し、変更をレビューする

**コード例**:
```jsonc
// Datadog Monitor API に渡す定義。SLO の ID と期間は自分のものに置き換える
{
  "name": "決済 API: エラーバジェットを急速に消費",
  "type": "slo alert",
  "query": "burn_rate(\"<slo_id>\").over(\"30d\").long_window(\"1h\").short_window(\"5m\") > 14.4",
  "message": "対応手順: <手順書の URL> @pagerduty-checkout",
  "options": { "thresholds": { "critical": 14.4 } }
}
```

**アンチパターン**:
- 「エラー率 1% 超」のような固定値だけで呼び出す。アクセスの少ない時間帯は、数件の失敗で鳴る

**出典**:
- [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) (Google SRE Workbook、消費速度と 2 つの期間) ※2026-12-29 確認
- [Burn Rate Alerts](https://docs.datadoghq.com/service_level_objectives/burn_rate/) (Datadog公式、`long_window` と `short_window`) ※2026-12-29 確認

**バージョン**: ツール非依存（例は Datadog）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 複数ステップの到達段階は、回数の合計ではなく、利用者ごとの最大到達番号で測る

購入や登録の流れでは、ステップに番号を振り、**完了したとき**だけ Gauge で送る。`user.id` ごとに `max()` を取ると、その人がどこまで進んだかが分かる。

| 知りたいこと | 集計 | グループ化 |
|---|---|---|
| 各利用者がどこまで進んだか | `max()` | `user.id` |
| 各訪問でどこまで進んだか | `max()` | `replay.id` |
| 各ステップに何人到達したか | `count_unique(user.id)` | `funnel.step` |

**根拠**:
- Counter の合計は、二重クリックや再訪でも増えるので、実際より先へ進んだように見える
- 表示した時点で送ると、到達ではなく閲覧を数えてしまう。検証に失敗した「次へ」も送らない
- `max()` は選んだ期間だけを見る。期間外に完了した人は、離脱に見える
- `replay.id` があるのは Session Replay の対象になった訪問だけなので、全訪問の離脱率とはみなさない
- 同じ人が何度も試す流れでは、`user.id` ごとの最大値に複数回の試行が混ざる。試行ごとに見るなら、試行の ID を属性に足す

**コード例**:
```ts
import * as Sentry from '@sentry/nextjs';

const CHECKOUT_STEPS = { cart: 1, address: 2, payment: 3, completed: 4 } as const;

// 事前に Sentry.setUser({ id }) を呼んでおく（渡すのは id だけ）
export function trackCheckoutStep(step: keyof typeof CHECKOUT_STEPS) {
  Sentry.metrics.gauge('funnel.checkout.stage', CHECKOUT_STEPS[step], {
    attributes: { 'funnel.step': step },
  });
}

// Bad: 二重送信や再訪で増える
// Sentry.metrics.count('funnel.checkout.step_completed', 1)
```

**出典**:
- [Using Application Metrics to understand product adoption](https://blog.sentry.io/using-application-metrics-to-understand-product-adoption/) (Sentry公式ブログ、集計方法と `max()` の制約) ※2026-12-14 fetch
- [Metrics](https://docs.sentry.io/platforms/javascript/guides/nextjs/metrics/) (Sentry公式、`gauge` と既定の属性) ※2026-12-29 確認

**バージョン**: @sentry/nextjs 10.25+
**確信度**: 高
**最終更新**: 2026-12-29

---
