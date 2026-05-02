# Vercel AI SDK 深入讲解

Vercel AI SDK 是 TypeScript AI 应用的高层抽象。它的价值不只是“调用模型”，而是用统一 API 管理模型提供商、结构化输出、流式响应、工具调用和前端/后端之间的数据流。Bun 项目可以直接使用 AI SDK Core。

## 安装

```sh
bun add ai @ai-sdk/openai zod
```

环境变量：

```sh
OPENAI_API_KEY=your-key
```

读取配置：

```ts
type AiConfig = {
  openaiApiKey: string;
};

function readAiConfig(): AiConfig {
  const openaiApiKey = Bun.env.OPENAI_API_KEY;
  if (!openaiApiKey) {
    throw new Error("OPENAI_API_KEY is required");
  }
  return { openaiApiKey };
}
```

## 核心模型调用：generateText

`generateText` 适合一次性文本生成，例如摘要、分类解释、短回答。

```ts
import { openai } from "@ai-sdk/openai";
import { generateText } from "ai";

export async function explainType(topic: string): Promise<string> {
  const result = await generateText({
    model: openai("gpt-4.1-mini"),
    system: "You explain programming topics with precise TypeScript examples.",
    prompt: `Explain ${topic}.`,
  });

  return result.text;
}
```

工程边界建议：业务层不要到处直接调用 `generateText`。先定义领域接口。

```ts
export interface TextGenerator {
  generate(prompt: string, signal?: AbortSignal): Promise<string>;
}

export class AiSdkTextGenerator implements TextGenerator {
  async generate(prompt: string): Promise<string> {
    const result = await generateText({
      model: openai("gpt-4.1-mini"),
      prompt,
    });
    return result.text;
  }
}
```

测试时替换为 fake 实现。

## 流式输出：streamText

流式输出适合聊天、长回答、AI 编程助手和知识库问答。不要把 SDK 内部事件直接泄露到前端；先转换成项目内部事件。

```ts
import { openai } from "@ai-sdk/openai";
import { streamText } from "ai";

export type AiStreamEvent =
  | { type: "text"; value: string }
  | { type: "done" }
  | { type: "error"; message: string };

export async function* streamAnswer(question: string): AsyncGenerator<AiStreamEvent> {
  try {
    const result = streamText({
      model: openai("gpt-4.1-mini"),
      prompt: question,
    });

    for await (const textPart of result.textStream) {
      yield { type: "text", value: textPart };
    }

    yield { type: "done" };
  } catch (error) {
    yield { type: "error", message: error instanceof Error ? error.message : String(error) };
  }
}
```

把流转成 Server-Sent Events：

```ts
function encodeSse(event: AiStreamEvent): string {
  return `data: ${JSON.stringify(event)}\n\n`;
}

export function streamResponse(question: string): Response {
  const stream = new ReadableStream<Uint8Array>({
    async start(controller) {
      const encoder = new TextEncoder();
      for await (const event of streamAnswer(question)) {
        controller.enqueue(encoder.encode(encodeSse(event)));
      }
      controller.close();
    },
  });

  return new Response(stream, {
    headers: {
      "content-type": "text/event-stream; charset=utf-8",
      "cache-control": "no-cache",
    },
  });
}
```

## 结构化输出：generateObject

模型输出不是可信数据。结构化输出应由 schema 约束，并在业务层得到稳定类型。

```ts
import { openai } from "@ai-sdk/openai";
import { generateObject } from "ai";
import { z } from "zod";

export const SummarySchema = z.object({
  title: z.string(),
  bullets: z.array(z.string()),
  sentiment: z.enum(["positive", "neutral", "negative"]),
});

export type Summary = z.infer<typeof SummarySchema>;

export async function summarizeDocument(content: string): Promise<Summary> {
  const result = await generateObject({
    model: openai("gpt-4.1-mini"),
    schema: SummarySchema,
    prompt: `Summarize this document:\n\n${content}`,
  });

  return result.object;
}
```

结构化输出的目标是减少“模型看起来像 JSON，但业务实际无法信任”的问题。schema 仍然是业务边界的一部分。

## 工具调用

工具调用的输入必须由 schema 验证，执行前还要做权限检查。

```ts
import { openai } from "@ai-sdk/openai";
import { generateText, tool } from "ai";
import { z } from "zod";

type SearchResult = {
  id: string;
  title: string;
  snippet: string;
};

async function searchDocuments(query: string, limit: number): Promise<SearchResult[]> {
  return [
    {
      id: "doc-1",
      title: "TypeScript Handbook",
      snippet: `Matched ${query}`,
    },
  ].slice(0, limit);
}

export async function answerWithTools(question: string): Promise<string> {
  const result = await generateText({
    model: openai("gpt-4.1-mini"),
    prompt: question,
    tools: {
      searchDocuments: tool({
        description: "Search the local TypeScript knowledge base.",
        parameters: z.object({
          query: z.string().min(1),
          limit: z.number().int().min(1).max(10).default(5),
        }),
        execute: async ({ query, limit }) => {
          return searchDocuments(query, limit);
        },
      }),
    },
  });

  return result.text;
}
```

工具执行流程：

1. 模型提出工具调用。
2. SDK 按 schema 解析参数。
3. 业务层检查权限、配额、资源边界。
4. 执行工具。
5. 记录审计日志。
6. 把裁剪后的结果交回模型。

## RAG 组合

```ts
type Chunk = {
  id: string;
  documentId: string;
  content: string;
};

type RetrievalResult = {
  chunk: Chunk;
  score: number;
};

function buildContext(results: readonly RetrievalResult[]): string {
  return results
    .map((result, index) => `[${index + 1}] ${result.chunk.content}`)
    .join("\n\n");
}

export async function answerFromContext(
  question: string,
  results: readonly RetrievalResult[],
): Promise<string> {
  const context = buildContext(results);
  const result = await generateText({
    model: openai("gpt-4.1-mini"),
    system: "Answer using only the provided context. Cite source numbers.",
    prompt: `Context:\n${context}\n\nQuestion: ${question}`,
  });
  return result.text;
}
```

RAG 的类型链路要保留 source。不要只返回模型文本。

## Hono 集成

```ts
import { Hono } from "hono";
import { z } from "zod";

const AskSchema = z.object({
  question: z.string().min(1),
});

export const aiRoutes = new Hono();

aiRoutes.post("/ask", async (context) => {
  const body = await context.req.json();
  const input = AskSchema.parse(body);
  const answer = await explainType(input.question);
  return context.json({ answer });
});

aiRoutes.post("/ask/stream", async (context) => {
  const body = await context.req.json();
  const input = AskSchema.parse(body);
  return streamResponse(input.question);
});
```

## 测试

```ts
import { expect, test } from "bun:test";

class FakeTextGenerator implements TextGenerator {
  async generate(prompt: string): Promise<string> {
    return `fake: ${prompt}`;
  }
}

test("uses text generator abstraction", async () => {
  const generator = new FakeTextGenerator();
  await expect(generator.generate("hello")).resolves.toBe("fake: hello");
});
```

真实模型调用放进集成测试，并用环境变量显式开启。默认单元测试只使用 fake provider。

## 常见坑

- 业务层直接依赖模型 SDK 对象，导致替换 provider 困难。
- 把模型输出当作可信 JSON。
- 工具调用没有权限、审计和资源限制。
- SDK 流式事件直接泄露给 UI，后续升级成本高。
- 没有超时和取消策略。

## 官方参考链接

- [AI SDK Core](https://ai-sdk.dev/docs/ai-sdk-core)
- [generateText](https://ai-sdk.dev/docs/reference/ai-sdk-core/generate-text)
- [streamText](https://ai-sdk.dev/docs/reference/ai-sdk-core/stream-text)
- [Tool Calling](https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling)
- [Generating Structured Data](https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data)

