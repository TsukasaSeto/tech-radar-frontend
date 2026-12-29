# Observability Practices

フロントエンドの可観測性に関するベストプラクティス。
エラー追跡、ロギング、トレーシング、メトリクス、RUM（Real User Monitoring）を扱う。

## トピック

- `error-tracking.md` - エラー追跡（Sentry の初期化、個人情報の除去、Source Map、ノイズ削減）
- `logging.md` - サーバーのログ（Pino、ログレベル、リクエスト ID）とシグナルの使い分け
- `tracing.md` - 分散トレーシング（OpenTelemetry の初期化と送信、Sentry との併用、AI エージェントの記録）
- `metrics.md` - 業務の指標、パーセンタイル、SLO に基づくアラート、ファネル
- `rum.md` - Real User Monitoring（Web Vitals計測、ユーザー体験計測）

## 関連カテゴリ

- `performance/core-web-vitals.md` - パフォーマンス指標の改善
- `api-client/error-handling.md` - APIエラーの処理
