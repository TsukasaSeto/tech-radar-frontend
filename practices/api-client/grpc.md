# gRPC / Connect クライアントのベストプラクティス

## ルール

### 1. ブラウザからの RPC は、サーバーが対応するプロトコルに合わせて transport を選ぶ

`@connectrpc/connect-web` は、Connect と gRPC-Web の両方に対応する。サーバーを選べるなら、変換用のプロキシが要らない Connect に対応させる。

| サーバー | 方法 |
|---|---|
| Connect に対応 | `createConnectTransport()` |
| gRPC-Web に対応 | `createGrpcWebTransport()` |
| 素の gRPC だけ | Envoy などの変換層か、サーバー側での中継（#2） |

**根拠**:
- ブラウザは、素の gRPC を直接呼べない
- Connect のクライアントストリーミングと双方向ストリーミングは、gRPC-Web の transport では使えない
- v2 では、サービスの定義も `protoc-gen-es` が `*_pb.ts` に生成する。v1 の `protoc-gen-connect-es` は使わない
- 応答の `user` のようなメッセージ型の項目は、いつでも `undefined` になりうる。型に従って確かめる

**コード例**:
```yaml
# buf.gen.yaml
version: v2
plugins:
  - local: protoc-gen-es
    out: src/gen
    opt: target=ts
```

```ts
// Good: lib/user-client.ts
import { createClient } from '@connectrpc/connect';
import { createConnectTransport } from '@connectrpc/connect-web';
import { type User, UserService } from '@/gen/user/v1/user_pb';

const transport = createConnectTransport({
  baseUrl: 'https://api.example.com',
  defaultTimeoutMs: 5_000,
});
const client = createClient(UserService, transport);

export async function fetchUser(id: string, signal?: AbortSignal): Promise<User> {
  const { user } = await client.getUser({ id }, signal ? { signal } : {});
  if (!user) throw new Error('応答に user がありません');
  return user;
}
```

```ts
// Bad: v1 の生成物。v2 では作られない
import { UserService } from '@/gen/user/v1/user_connect';
```

**出典**:
- [Connect for Web: Choosing a protocol](https://connectrpc.com/docs/web/choosing-a-protocol/) (Connect公式、transport とサーバーの対応) ※2026-12-31 確認
- [Connect for Web: Generating code](https://connectrpc.com/docs/web/generating-code/) (Connect公式、v2 の生成の設定) ※2026-12-31 確認
- [connect-es MIGRATING.md](https://github.com/connectrpc/connect-es/blob/main/MIGRATING.md) (Connect公式、v1 から v2 への変更) ※2026-12-31 確認

**バージョン**: @connectrpc/connect 2.x、@connectrpc/connect-web 2.x、@bufbuild/protobuf 2.x、Buf CLI 1.32+（`version: v2`）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. ストリーミングは、ブラウザから直接受けるか、サーバーで SSE に変換するかを条件で選ぶ

| 条件 | 方法 |
|---|---|
| ブラウザから届くサーバーが、Connect か gRPC-Web に対応 | `for await` で直接受ける |
| 素の gRPC だけ、内部のネットワークにある、認証情報を渡せない | Route Handler で受け、SSE に変換する |
| クライアント・双方向ストリーミング | Connect の transport で直接つなぐ。サーバーで WebSocket を有効にする |

**根拠**:
- クライアント・双方向ストリーミングは、WebSocket で送られる。サーバー側で明示的に有効にし、許可する RPC ヘッダーと `Origin` を指定する
- WebSocket では、RPC のヘッダーが最初のメッセージで届く。HTTP のミドルウェアからは見えないので、認証は interceptor で行う
- 中継では、ブラウザの切断を上流に伝える。伝えないと、上流のストリームが残り続ける
- `ReadableStream` は `pull` で 1 件ずつ読む。`start` の中で読み続けると、受け手が遅いときにメモリにたまる
- `EventSource` は、正常に終わっても接続し直す。終わりのあるストリームでは、終了のイベントを送り、受け手で `close()` を呼ぶ
- メッセージの JSON への変換には `toJson` を使う。64bit の整数は、`JSON.stringify` では例外になる

**コード例**:
```ts
// Good: ブラウザで直接受ける
export async function subscribe(signal: AbortSignal, onReceive: (item: Notification) => void) {
  for await (const item of client.streamNotifications({}, { signal })) onReceive(item);
}
```

```ts
// Good: app/api/notifications/route.ts — 素の gRPC を SSE に変換する
import { toJson } from '@bufbuild/protobuf';
import { createClient } from '@connectrpc/connect';
import { createGrpcTransport } from '@connectrpc/connect-node';
import { NotificationSchema, NotificationService } from '@/gen/notification/v1/notification_pb';

const client = createClient(
  NotificationService,
  createGrpcTransport({ baseUrl: 'http://notification.internal:50051' }),
);

export function GET(request: Request): Response {
  const canceled = new AbortController();
  const signal = AbortSignal.any([request.signal, canceled.signal]);
  const items = client.streamNotifications({}, { signal })[Symbol.asyncIterator]();
  const encoder = new TextEncoder();

  const body = new ReadableStream<Uint8Array>({
    async pull(controller) {
      const { done, value } = await items.next();
      if (done) {
        controller.enqueue(encoder.encode('event: end\ndata: {}\n\n'));
        controller.close();
        return;
      }
      const json = JSON.stringify(toJson(NotificationSchema, value));
      controller.enqueue(encoder.encode(`data: ${json}\n\n`));
    },
    cancel() {
      canceled.abort(); // ブラウザが切断したら、上流も止める
    },
  });
  return new Response(body, {
    headers: { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache' },
  });
}
```

```ts
// Good: 受け手は、終了のイベントで接続を閉じる
const source = new EventSource('/api/notifications');
source.addEventListener('message', (event) => onReceive(JSON.parse(event.data)));
source.addEventListener('end', () => source.close());
```

```ts
// Bad: signal を渡さないので、切断しても上流を読み続ける
for await (const item of client.streamNotifications({})) {
  controller.enqueue(encoder.encode(`data: ${JSON.stringify(item)}\n\n`));
}
```

**出典**:
- [Connect for Web: Streaming](https://connectrpc.com/docs/web/streaming/) (Connect公式、ブラウザでの 3 種類のストリーミングと WebSocket) ※2026-12-31 確認
- [Connect for Web: Cancellation and timeouts](https://connectrpc.com/docs/web/cancellation-and-timeouts/) (Connect公式、`signal` での中断) ※2026-12-31 確認
- [Bidirectional streaming Protobuf RPC is now in the browser](https://buf.build/blog/streaming-protobuf-in-the-browser) (Buf公式ブログ、WebSocket の有効化と、許可するヘッダー) ※2026-12-13に実際にfetch成功
- [Connect がブラウザで双方向ストリーミングに対応したので試してみた](https://qiita.com/orange-na/items/0cf3f442920146bc0916) (Qiita、HTTP のミドルウェアからは認証ヘッダーが見えない) ※2026-12-13に実際にfetch成功

**バージョン**: @connectrpc/connect 2.x（クライアント・双方向ストリーミングは 2.4+）、@connectrpc/connect-node 2.x
**確信度**: 中
**最終更新**: 2026-12-31

---
