# ロギングの責任分担

どの層が何を記録するかだけを扱う。

> ログの書き方は [`observability/logging.md`](../observability/logging.md)、送るデータの絞り込みは [`observability/error-tracking.md`](../observability/error-tracking.md) #3、トレースは [`observability/tracing.md`](../observability/tracing.md) を参照。

## ルール

### 1. 業務上の出来事と、動作の観測を分け、記録する層を決める

注文や権限の変更のような業務上の出来事は、それを行った処理が記録する。応答時間やエラー率のような動作の観測は、計装の仕組みに任せる。

| 場所 | 記録するもの |
|---|---|
| DAL、業務処理 | 誰が、何に、何をして、どうなったか |
| Server Action、Route Handler | 認証の失敗、入力検証の失敗、外部呼び出しの失敗 |
| `instrumentation.ts` | サーバーの計装の初期化、`onRequestError` での未処理のエラー |
| `instrumentation-client.ts` | ブラウザの計装の初期化 |
| Proxy | リクエスト ID の付与だけ |

**根拠**:
- 業務上の出来事は、後から調べるために項目の名前と形をそろえておく必要がある。動作の観測は、量を減らすためのサンプリングが前提になる。混ぜると、必要な記録まで間引かれる
- 保存期間は、監査の要件、調査に必要な期間、個人情報の有無から決める
- Proxy は、ページの描画とは別に実行される。Proxy で作った `AsyncLocalStorage` の値は、後の処理に届かない前提で作る。リクエスト ID はヘッダーで渡す（[`observability/logging.md`](../observability/logging.md) #3）

**コード例**:
```ts
// Good: 権限を変えた処理が、結果と一緒に記録する
export async function changeRole(targetId: string, role: Role) {
  const session = await verifySession();
  if (!session?.isAdmin) throw new AuthorizationError();
  await db.user.update({ where: { id: targetId }, data: { role } });
  logger.info({ event: 'user.role_changed', actorId: session.userId, targetId, role });
}
```

```ts
// Bad: 文章だけなので、誰が誰の権限を変えたのかを検索できない
logger.info('権限を変更しました');
```

**出典**:
- [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) (OWASP公式、記録する出来事と項目) ※2026-12-31 確認
- [instrumentation.js](https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation) (Next.js公式、`onRequestError`) ※2026-12-31 確認
- [proxy.js](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) (Next.js公式、共有モジュールやグローバル変数に頼らない) ※2026-12-31 確認

**バージョン**: Next.js 16+
**確信度**: 高
**最終更新**: 2026-12-31

---
