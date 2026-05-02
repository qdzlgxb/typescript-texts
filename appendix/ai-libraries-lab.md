# AI 开发库实战

本章把 OpenAI SDK、Vercel AI SDK、LangChain.js 和 LangGraph.js 放进同一套 TypeScript 边界：输入验证、provider 抽象、结构化输出、流式事件、工具调用、RAG 和 Agent 状态。

## 共同领域类型

```ts
type AiMessage = {
  role: "system" | "user" | "assistant" | "tool";
  content: string;
};

type AiAnswer = {
  text: string;
  sources: readonly {
    documentId: string;
    chunkId: string;
  }[];
};

interface AiProvider {
  generate(messages: readonly AiMessage[], signal?: AbortSignal): Promise<string>;
}
```

业务层依赖 `AiProvider`，不直接依赖具体 SDK。

## OpenAI SDK

安装：

```sh
bun add openai zod
```

```ts
import OpenAI from "openai";

function createOpenAI(): OpenAI {
  const apiKey = Bun.env.OPENAI_API_KEY;
  if (!apiKey) {
    throw new Error("OPENAI_API_KEY is required");
  }
  return new OpenAI({ apiKey });
}

class OpenAIProvider implements AiProvider {
  constructor(private readonly client: OpenAI) {}

  async generate(messages: readonly AiMessage[]): Promise<string> {
    const response = await this.client.responses.create({
      model: "gpt-4.1-mini",
      input: messages.map((message) => `${message.role}: ${message.content}`).join("\n"),
    });

    return response.output_text;
  }
}
```

## 结构化输出

```ts
import { z } from "zod";

const SummarySchema = z.object({
  title: z.string(),
  bullets: z.array(z.string()),
  sentiment: z.enum(["positive", "neutral", "negative"]),
});

type Summary = z.infer<typeof SummarySchema>;

function parseSummary(input: unknown): Summary {
  return SummarySchema.parse(input);
}
```

模型输出是外部数据。即使提示词要求 JSON，也必须按 `unknown` 验证后再进入业务。

## Vercel AI SDK

安装：

```sh
bun add ai @ai-sdk/openai
```

```ts
import { openai } from "@ai-sdk/openai";
import { generateText } from "ai";

async function explain(topic: string): Promise<string> {
  const result = await generateText({
    model: openai("gpt-4.1-mini"),
    prompt: `Explain ${topic} in TypeScript terms.`,
  });

  return result.text;
}
```

Vercel AI SDK 适合多模型统一、流式响应和工具调用封装。

## 流式事件

不要让 UI 或 WebSocket 直接依赖 SDK 内部事件。先转成内部联合：

```ts
type StreamEvent =
  | { type: "text"; value: string }
  | { type: "tool-call"; name: string; input: unknown }
  | { type: "done" }
  | { type: "error"; message: string };

function encodeStreamEvent(event: StreamEvent): string {
  return JSON.stringify(event);
}
```

## 工具调用

```ts
const SearchInputSchema = z.object({
  query: z.string().min(1),
  limit: z.number().int().min(1).max(10).default(5),
});

type SearchInput = z.infer<typeof SearchInputSchema>;

type SearchResult = {
  id: string;
  title: string;
  snippet: string;
};

async function searchDocuments(input: SearchInput): Promise<SearchResult[]> {
  return [
    { id: "doc-1", title: "TypeScript", snippet: `Result for ${input.query}` },
  ];
}
```

工具执行流程：

1. 验证模型给出的参数。
2. 检查用户权限。
3. 执行最小能力工具。
4. 记录审计日志。
5. 把结果裁剪后再交回模型。

## RAG

```ts
type DocumentChunk = {
  id: string;
  documentId: string;
  content: string;
  embedding: readonly number[];
};

type RetrievalResult = {
  chunk: DocumentChunk;
  score: number;
};

function buildPrompt(question: string, results: readonly RetrievalResult[]): string {
  const context = results
    .map((result, index) => `[${index + 1}] ${result.chunk.content}`)
    .join("\n\n");

  return `Use the context to answer.\n\n${context}\n\nQuestion: ${question}`;
}
```

回答必须保留来源，不能只返回自然语言文本。

## LangChain.js

安装：

```sh
bun add langchain @langchain/openai
```

LangChain.js 适合编排 prompt、模型、retriever、parser 和工具。建议把 LangChain 输出转换成项目内部类型：

```ts
type ChainAnswer = {
  text: string;
  raw: unknown;
};
```

不要让内部领域模型直接依赖复杂链路对象。

## LangGraph.js

安装：

```sh
bun add @langchain/langgraph
```

LangGraph.js 适合多步骤、有状态、可恢复 Agent。先定义状态，再定义节点：

```ts
type AgentState = {
  question: string;
  retrieved: RetrievalResult[];
  draft?: string;
  final?: AiAnswer;
  steps: number;
};
```

Agent 必须有最大步骤、超时、错误策略和审计。

## 测试

```ts
import { expect, test } from "bun:test";

class FakeProvider implements AiProvider {
  async generate(): Promise<string> {
    return "fake answer";
  }
}

test("uses provider abstraction", async () => {
  const provider = new FakeProvider();
  await expect(provider.generate([{ role: "user", content: "hello" }])).resolves.toBe("fake answer");
});
```

AI 相关测试优先使用 fake provider 和固定响应。真实模型调用应放在单独的集成测试流程中。

## 常见坑

- 把模型输出当作可信 JSON。
- 工具调用没有权限和审计。
- RAG 不保存 source。
- Agent 没有最大步数。
- SDK 事件类型直接泄露到 UI、数据库或领域层。

