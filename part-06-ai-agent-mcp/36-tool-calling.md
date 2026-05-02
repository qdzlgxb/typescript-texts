# 36 工具调用与安全执行

## 学习目标

- 用 schema 描述工具参数。
- 把工具调用限制在最小权限内。
- 记录工具执行审计日志。

## 工程场景

Agent 需要调用 `analyzeText`、读取知识库和搜索文档。工具调用必须经过验证和权限检查。

## 核心概念

```ts
import { z } from "zod";

export const AnalyzeToolInput = z.object({
  text: z.string().min(1),
  limit: z.number().int().min(1).max(20).default(5),
});

export type AnalyzeToolInput = z.infer<typeof AnalyzeToolInput>;

export type Tool<I, O> = {
  name: string;
  description: string;
  inputSchema: z.ZodType<I>;
  execute(input: I, context: ToolContext): Promise<O>;
};
```

## 渐进案例

```ts
const analyzeTool: Tool<AnalyzeToolInput, TextReport> = {
  name: "analyze_text",
  description: "Analyze text and return word statistics",
  inputSchema: AnalyzeToolInput,
  async execute(input) {
    return analyzeText(input.text);
  },
};
```

执行前先 parse，再检查权限，再记录日志。

## 常见坑

- 模型传入的参数不验证。
- 工具可以访问任意文件或网络。
- 没有记录工具调用输入摘要和结果。

## 练习题

1. 定义 `ToolContext` 权限模型。
2. 为工具调用写审计事件类型。
3. 让工具执行失败返回结构化错误。

## 官方参考链接

- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)
- [Zod Documentation](https://zod.dev)

