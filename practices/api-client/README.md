# API Client Practices

REST / GraphQL / gRPC など、フロントエンドからのAPI通信に関するベストプラクティス。
クライアントライブラリの選定、型安全性、エラー処理、キャッシュ戦略を扱う。

## トピック

- `rest.md` - REST の共通クライアント、中断と上限時間、OpenAPI からの生成
- `graphql.md` - GraphQL のフラグメント、型の生成、更新後のキャッシュ、CDN
- `grpc.md` - gRPC / Connect の transport の選択とストリーミング
- `error-handling.md` - API エラーの分類と再試行の判断
- `caching.md` - クライアント側のキャッシュ（TanStack Query, SWR）
- `type-safety.md` - 契約の形式の選択、応答の検証、CI での契約の確認

## 関連カテゴリ

- `observability/error-tracking.md` - APIエラーの監視
- `observability/tracing.md` - 分散トレーシング
- `architecture/error-handling.md` - アプリ全体のエラー処理戦略
