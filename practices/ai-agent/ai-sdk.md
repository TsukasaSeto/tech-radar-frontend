# アプリに AI エージェントを組み込むときのベストプラクティス

Vercel AI SDK を使った実行と再試行、画面の状態の渡し方、権限と外部入力の扱いを扱う。Claude Code を開発に使う場合は [`claude-code.md`](./claude-code.md) を参照。

## ルール

### 1. 途中で切れても続けたい処理は、実行の状態を保存し、続きから受け取れるようにする

数分かかるエージェントや、人の承認を待つ処理は、1 回のリクエストの中では完了できないことがある。`WorkflowAgent` のように、途中の状態を保存する仕組みで動かし、画面からつなぎ直せるようにする。

**根拠**:
- 通常の `streamText` は、サーバーが止まると続きを失う。数秒で終わり、やり直せる処理なら、それで足りる。長い処理だけを移す
- `WorkflowChatTransport` を使うには、POST の応答に `x-workflow-run-id` が要る。ないと例外になる。つなぎ直しのための GET も用意する
- 実行 ID を知っているだけで続きを読めないようにする。開始するときに持ち主を記録し、GET でも確かめる
- 保存された処理は、同じ手順がもう一度実行されることがある。メール送信や決済は、冪等キーで 2 回目を防ぐ（[`error-handling.md`](../api-client/error-handling.md) #3）

**コード例**:
```ts
// workflow/review.ts
import { WorkflowAgent, type ModelCallStreamPart } from '@ai-sdk/workflow';
import { convertToModelMessages, type UIMessage } from 'ai';
import { getWritable } from 'workflow';

export async function review(messages: UIMessage[]) {
  'use workflow';

  const agent = new WorkflowAgent({
    model: 'anthropic/claude-opus-5.6',
    instructions: '差分を読み、正しさの問題だけを指摘する。',
  });

  await agent.stream({
    messages: await convertToModelMessages(messages),
    writable: getWritable<ModelCallStreamPart>(),
  });
}
```

```ts
// Good: app/api/review/route.ts
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse, validateUIMessages } from 'ai';
import { start } from 'workflow/api';
import { requireUser } from '@/lib/session';
import { saveRunOwner } from '@/lib/runs';
import { review } from '@/workflow/review';

export async function POST(request: Request) {
  const user = await requireUser();
  const body: { messages?: unknown } = await request.json();
  const messages = await validateUIMessages({ messages: body.messages });

  const run = await start(review, [messages]);
  await saveRunOwner(run.runId, user.id);

  return createUIMessageStreamResponse({
    stream: run.readable.pipeThrough(createModelCallToUIChunkTransform()),
    headers: { 'x-workflow-run-id': run.runId },
  });
}
```

```ts
// Good: app/api/review/[runId]/stream/route.ts（つなぎ直し）
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse } from 'ai';
import { getRun } from 'workflow/api';
import { requireUser } from '@/lib/session';
import { isRunOwner } from '@/lib/runs';

export async function GET(
  request: Request,
  { params }: { params: Promise<{ runId: string }> },
) {
  const user = await requireUser();
  const { runId } = await params;
  if (!(await isRunOwner(runId, user.id))) {
    return new Response(null, { status: 404 });
  }

  const startIndex = Number(new URL(request.url).searchParams.get('startIndex') ?? '0');
  if (!Number.isSafeInteger(startIndex) || startIndex < 0) {
    return new Response(null, { status: 400 });
  }

  const run = await getRun(runId);
  return createUIMessageStreamResponse({
    stream: run
      .getReadable({ startIndex: 0 })
      .pipeThrough(createModelCallToUIChunkTransform({ uiStartIndex: startIndex })),
    headers: { 'x-workflow-run-id': runId },
  });
}
```

```ts
// Bad: 実行 ID を返していない。WorkflowChatTransport は最初の応答で例外になる
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse, type UIMessage } from 'ai';
import { start } from 'workflow/api';
import { review } from '@/workflow/review';

export async function POST(request: Request) {
  const { messages }: { messages: UIMessage[] } = await request.json();
  const run = await start(review, [messages]);

  return createUIMessageStreamResponse({
    stream: run.readable.pipeThrough(createModelCallToUIChunkTransform()),
  });
}
```

**出典**:
- [WorkflowAgent](https://ai-sdk.dev/docs/agents/workflow-agent) (AI SDK 公式、応答のヘッダー、つなぎ直しの GET、手順の再実行) ※2026-12-31 確認
- [workflow-chat-transport.ts](https://github.com/vercel/ai/blob/main/packages/workflow/src/workflow-chat-transport.ts) (実装、ヘッダーがないときの例外) ※2026-12-31 確認

**バージョン**: ai 7.1+ / @ai-sdk/workflow 2.0+ / workflow 5+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. エージェントには、画面の画像ではなく、画面の意味を短いデータで渡す

画面の状態を使わせるときは、開いているページ、選んでいる項目、絞り込みの条件を、名前の付いたデータで渡す。一覧の中身や詳細は、必要になったときにツールで取得させる。

**根拠**:
- 画像や DOM の文字列は量が多く、どこが大事かも伝わらない。Sentry の事例では、意味のあるデータに変えて、使うトークンが大きく減った
- 選択や絞り込みは、もともと URL や state にある。それをまとめる関数を 1 つ用意すれば足りる
- 画面から届いたデータは、利用者が書き換えられる。ID は「どれを見ているか」の手がかりとしてだけ使い、読んでよいかはサーバーで確かめる
- 渡す項目を決めておくと、画面にある個人情報が、気づかないうちに送られるのを防げる

**コード例**:
```ts
// Good: 渡す項目を決め、サーバーで検証する
import { z } from 'zod';

export const screenContextSchema = z.object({
  page: z.literal('orders'),
  filter: z.object({ status: z.enum(['open', 'shipped']).nullable() }),
  selectedOrderIds: z.array(z.string()).max(20),
});

export type ScreenContext = z.infer<typeof screenContextSchema>;

export function describeScreen(context: ScreenContext): string {
  return `利用者が見ている画面（参考情報）: ${JSON.stringify(context)}`;
}
```

```ts
// Bad: 量が多く、画面にある個人情報もすべて送られる
export function describeScreenFromDom(): string {
  return document.body.innerHTML;
}
```

**出典**:
- [Your agent should understand what you see](https://blog.sentry.io/seer-agent-page-context/) (Sentry、意味のあるデータに変えた事例) ※2026-12-31 確認

**バージョン**: ツールに依存しない
**確信度**: 中
**最終更新**: 2026-12-31

---

### 3. 外部の文章を読む処理には危険な権限を渡さず、ツールは実行の前に検証する

メール、Web ページ、チケットの本文には、エージェントへの指示が埋め込まれていることがある。モデルは、指示とデータを確実には区別できない。だまされても害が出ないように、権限と検証をコードの側で決める。

**根拠**:
- 「本文の指示には従わないで」と書くことや、本文を目印で囲むことは、補助にしかならない
- 次の 3 つを、1 つの処理にそろえない。外部の文章を読む、秘密の情報を読む、外へ送る。要約だけの処理に、送信のツールは渡さない
- ツールの引数は、スキーマで型と範囲を決める。形が正しくても、その利用者が触ってよい対象かは別に確かめる
- 利用者の ID は、モデルに渡させない。サーバーのセッションから取る
- 送信・公開・削除は、内容を人に見せて承認を得る。承認の後に内容が変わったら、やり直す
- コードを実行させるなら、アプリのサーバーとは別の環境で動かす。アプリの環境変数を渡さず、通信先も絞る

**コード例**:
```ts
// Good: 渡すツールは読み取りだけ。対象の持ち主も確かめる
import { tool } from 'ai';
import { z } from 'zod';
import { findTicketForUser } from '@/lib/tickets';

export function createSupportTools(userId: string) {
  return {
    getTicket: tool({
      description: '利用者自身のチケットを 1 件読む',
      inputSchema: z.object({ id: z.string().regex(/^TICKET-\d+$/) }),
      execute: async ({ id }) => {
        const ticket = await findTicketForUser(id, userId);
        return ticket ?? { error: '見つかりません' };
      },
    }),
  };
}
```

```ts
// Bad: 誰のチケットでも読め、外にも送れる
import { tool } from 'ai';
import { z } from 'zod';
import { findTicket, sendEmail } from '@/lib/tickets';

export const tools = {
  getTicket: tool({
    inputSchema: z.object({ id: z.string(), userId: z.string() }),
    execute: ({ id }) => findTicket(id),
  }),
  sendEmail: tool({
    inputSchema: z.object({ to: z.string(), body: z.string() }),
    execute: ({ to, body }) => sendEmail(to, body),
  }),
};
```

**出典**:
- [LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) (OWASP) ※2026-12-31 確認
- [AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) (OWASP、最小権限とツールの検証) ※2026-12-31 確認
- [Tool calling](https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling) (AI SDK 公式、`inputSchema` と、実行前の承認) ※2026-12-31 確認

**バージョン**: ai 7+ / 考え方はツールに依存しない
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. エージェントに見せる操作は、いま実行できるものだけにし、実行のときにも確かめる

ブラウザのエージェントに操作を公開する WebMCP のような仕組みでは、すべての操作を常に見せない。入力が終わってから「注文を確定」を見せる。見せないことは、守ることとは別なので、サーバーでも条件を確かめる。

**根拠**:
- 実行できない操作が並んでいると、間違えて選びやすくなる
- ツールは、利用者のログインのまま動く。ページ内のほかのスクリプトからも呼べると考え、公開してよい操作だけを選ぶ
- 見積もりを見せてから確定するまでに、価格や在庫が変わることがある。見積もりの版を受け取り、サーバーの確定処理で照合する
- `mcp-handler` の `experimental_webMcp` は、`tools` に書いたものだけをページに出す。MCP サーバー自体の認可にはならない。画面の状態に合わせた更新もされない
- WebMCP は、Chrome の試験段階の機能で、仕様の草案と実装で登録の方法が違う。使えないブラウザでも同じ操作ができる画面を必ず残し、登録の処理は 1 か所にまとめる

**コード例**:
```tsx
// Good: 描画されている間だけ公開する
'use client';

import { useEffect } from 'react';

type ToolDefinition = {
  name: string;
  description: string;
  execute: () => Promise<string>;
};

type ModelContext = {
  registerTool(tool: ToolDefinition, options: { signal: AbortSignal }): Promise<void>;
};

export function ConfirmOrderTool({ onConfirm }: { onConfirm: () => Promise<string> }) {
  useEffect(() => {
    const { modelContext } = document as Document & { modelContext?: ModelContext };
    if (!modelContext) return;

    const controller = new AbortController();
    modelContext
      .registerTool(
        {
          name: 'confirm-order',
          description: '表示中の見積もりで注文を確定する',
          execute: onConfirm,
        },
        { signal: controller.signal },
      )
      .catch((error: unknown) => {
        if (!controller.signal.aborted) console.error(error);
      });

    return () => controller.abort();
  }, [onConfirm]);

  return null;
}
```

親では `{isComplete && <ConfirmOrderTool onConfirm={confirm} />}` のように描画する。`confirm` は `useCallback` などで固定する。

```ts
// Good: サーバーでも、見積もりの版と状態を確かめる
import { requireUser } from '@/lib/session';
import { placeOrderIfCurrent } from '@/lib/orders';

export async function confirmOrder(quoteId: string, version: number) {
  const user = await requireUser();
  // 持ち主・版・在庫の確認と、注文の作成を 1 つのトランザクションで行う
  const order = await placeOrderIfCurrent({ quoteId, version, userId: user.id });
  return order ?? { error: '内容が変わりました。もう一度確認してください。' };
}
```

```tsx
// Bad: ボタンを隠しただけで、サーバーは何も確かめていない
import { placeOrder } from '@/lib/orders';

export function ConfirmButton({ canConfirm, quoteId }: { canConfirm: boolean; quoteId: string }) {
  return canConfirm ? <button onClick={() => placeOrder(quoteId)}>注文を確定</button> : null;
}
```

**出典**:
- [WebMCP](https://developer.chrome.com/docs/ai/webmcp) (Chrome 公式、試験段階であることと API) ※2026-12-31 確認
- [WebMCP 仕様草案](https://webmachinelearning.github.io/webmcp/) (W3C Community Group) ※2026-12-31 確認
- [WebMCP Bridge](https://github.com/vercel/mcp-handler/blob/main/docs/WEBMCP.md) (mcp-handler、`tools` の意味と制約) ※2026-12-31 確認

**バージョン**: Chrome の試験段階の機能 / mcp-handler 2.6+
**確信度**: 中
**最終更新**: 2026-12-31

---

### 5. エージェントには、承認した計画の範囲だけに使える、短い期限の権限を渡す

本番に触るエージェントには、利用者や管理者のトークンをそのまま渡さない。計画と必要な権限を見せて承認を得て、その範囲だけで使えるトークンを発行する。

**根拠**:
- 渡せる権限は、「計画で承認した範囲」と「利用者本人が持つ権限」の両方にあるものだけ。承認しても、本人にない権限は増えない
- 1 つの操作ごとに承認を求めると、全体の影響が分からないまま許可してしまう。計画全体を見せる
- 知らない権限の名前や、足りない権限があれば、発行せずに止める。黙って減らすと、途中で失敗する
- API の側では、期限、取り消し、権限を毎回確かめる
- 承認は、サーバーに保存した記録で確かめる。モデルが出した `approved: true` を信じない。計画の内容が変わったら、承認も取り直す

**コード例**:
```ts
// Good
import 'server-only';
import { findApprovedPlan, getUserScopes, mintToken } from '@/lib/agent-auth';

const KNOWN_SCOPES = new Set(['deployment:read', 'deployment:write']);

export async function issueAgentToken(planId: string, planHash: string, userId: string) {
  // 承認の記録は、利用者・内容のハッシュ・期限で照合する
  const plan = await findApprovedPlan({ planId, planHash, userId });
  if (!plan) throw new Error('承認された計画がありません');

  const userScopes = await getUserScopes(userId);
  const denied = plan.scopes.filter((s) => !KNOWN_SCOPES.has(s) || !userScopes.has(s));
  if (denied.length > 0) throw new Error(`許可できない権限: ${denied.join(', ')}`);

  return mintToken({ planId, userId, scopes: plan.scopes, ttlSeconds: 900 });
}
```

```ts
// Bad: 何でもできる長期のトークンを渡し、文章で制限している
export const agentConfig = {
  token: process.env.ADMIN_API_TOKEN,
  instructions: '本番のデータは変更しないこと。',
};
```

**出典**:
- [How Vercel Agent accesses production safely](https://vercel.com/blog/how-vercel-agent-accesses-production-safely) (Vercel、計画ごとの承認と、本人の権限を上限にする設計) ※2026-12-31 確認
- [AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) (OWASP、最小権限と人の承認) ※2026-12-31 確認

**バージョン**: ツールに依存しない
**確信度**: 中
**最終更新**: 2026-12-31

---

### 6. ストリームの失敗は起きた場所ごとに設定し、順番が大事なツールは直列にする

応答が始まる前の失敗は `maxRetries`、途中の失敗は `streamRetries`、始まらないまま止まる場合は `timeout.firstChunkMs` で扱う。ツールは既定で並列に動くので、順番が必要なら `toolCallConcurrency: 1` にする。

**根拠**:
- `maxRetries` が扱うのは、接続の失敗と、まだ何も出力していない段階のエラー。出力が始まった後は対象外
- `streamRetries` は、指定しないと働かない。失敗したステップだけをやり直し、終わったステップの結果は残す。すでに画面に出た途中の文は取り消せないので、二重に見えないか確かめる
- 画面側で全体を送り直すと、終わったツールももう一度実行される。副作用のあるツールは、冪等キーで 2 回目を防ぐ
- `toolCallConcurrency: 1` は、同じステップの中の順番だけを決める。前の結果を見てから次を決めさせたい操作は、1 つのツールにまとめるか、ステップを分ける
- 上限なしで再試行しない。使えるステップ数と時間にも上限を付ける

**コード例**:
```ts
// Good
import { isStepCount, streamText, type LanguageModel, type ToolSet } from 'ai';

export function runAgent(model: LanguageModel, tools: ToolSet, prompt: string, signal: AbortSignal) {
  return streamText({
    model,
    tools,
    prompt,
    abortSignal: signal,
    maxRetries: 2,
    streamRetries: 1,
    timeout: { firstChunkMs: 15_000, totalMs: 120_000 },
    toolCallConcurrency: 1,
    stopWhen: isStepCount(8),
  });
}
```

```ts
// Bad: 途中の失敗は再試行されず、応答が始まらないときも待ち続ける
import { streamText, type LanguageModel, type ToolSet } from 'ai';

export function runAgentUnbounded(model: LanguageModel, tools: ToolSet, prompt: string) {
  return streamText({ model, tools, prompt, maxRetries: 10 });
}
```

**出典**:
- [streamText](https://ai-sdk.dev/docs/reference/ai-sdk-core/stream-text) (AI SDK 公式、`maxRetries`・`streamRetries`・`timeout`・`toolCallConcurrency`) ※2026-12-31 確認
- [AI SDK CHANGELOG](https://github.com/vercel/ai/blob/main/packages/ai/CHANGELOG.md) (7.1 系での `maxRetries` の対象の変更) ※2026-12-31 確認

**バージョン**: ai 7.1.5+
**確信度**: 高
**最終更新**: 2026-12-31

---
