# 35 Agent 架构与 Provider 抽象

## 学习目标

- 理解 Agent 的最小组成：模型、工具、状态和执行循环。
- 用 TypeScript 接口隔离模型供应商。
- 为 `ts-lab` 设计 provider-neutral Agent。

## 工程场景

`ts-lab` 已经有文本分析能力。现在让用户用自然语言提出任务，例如“统计这段文本中最常见的 5 个词”，Agent 决定是否调用工具。

## 核心概念

业务代码不应直接依赖某个模型 SDK 的请求结构。先定义稳定领域接口，再为 OpenAI、其他云模型或本地模型提供适配器。

```ts
export type Message = {
  role: "system" | "user" | "assistant" | "tool";
  content: string;
};

export type ModelRequest = {
  messages: readonly Message[];
  tools: readonly ToolSpec[];
};

export type ModelResponse = {
  message: Message;
  toolCalls: readonly ToolCall[];
};

export interface Provider {
  generate(request: ModelRequest, signal?: AbortSignal): Promise<ModelResponse>;
}
```

## 渐进案例

```ts
export type Agent = {
  provider: Provider;
  tools: ToolRegistry;
  maxSteps: number;
};

export async function runAgent(agent: Agent, input: string): Promise<string> {
  const response = await agent.provider.generate({
    messages: [{ role: "user", content: input }],
    tools: agent.tools.specs(),
  });
  return response.message.content;
}
```

生态位置：

- OpenAI SDK：适合直接使用 OpenAI API 能力。
- Vercel AI SDK：适合多模型统一、流式响应和工具调用。
- LangChain.js：适合链式编排、retriever 和大量集成。
- LangGraph.js：适合有状态、多步骤、可恢复的 Agent 流程。

## 常见坑

- 业务层到处出现 provider 专有结构。
- 把模型输出当作可信指令。
- Agent 循环没有最大步数、超时和审计。

## 练习题

1. 为 `Provider` 写 `FakeProvider`。
2. 给 `Agent` 增加 `maxSteps`。
3. 为 `Message.role` 增加穷尽检查。

## 官方参考链接

- [OpenAI API Docs](https://platform.openai.com/docs)
- [Vercel AI SDK](https://ai-sdk.dev)
