# 39 构建 MCP Server

## 学习目标

- 把 `ts-lab` 工具注册为 MCP Server 能力。
- 验证工具输入并返回结构化结果。
- 设计 Server 内部边界。

## 工程场景

MCP 客户端可以发现 `analyze_text` 工具，并传入文本调用它。Server 负责校验、执行和返回结果。

## 核心概念

```ts
type McpTool = {
  name: string;
  description: string;
  inputSchema: unknown;
};

type ToolRegistry = {
  list(): readonly McpTool[];
  call(name: string, input: unknown): Promise<unknown>;
};
```

## 渐进案例

```ts
class InMemoryToolRegistry implements ToolRegistry {
  constructor(private readonly tools: readonly Tool<unknown, unknown>[]) {}

  list(): readonly McpTool[] {
    return this.tools.map((tool) => ({
      name: tool.name,
      description: tool.description,
      inputSchema: tool.inputSchema,
    }));
  }

  async call(name: string, input: unknown): Promise<unknown> {
    const tool = this.tools.find((item) => item.name === name);
    if (!tool) throw new Error(`Unknown tool: ${name}`);
    return tool.execute(tool.inputSchema.parse(input), { userId: "local", permissions: [] });
  }
}
```

## 常见坑

- 工具注册表允许重复名称。
- Server 层绕过工具输入 schema。
- 没有把工具错误转换成协议错误。

## 练习题

1. 检查重复工具名。
2. 为 `tools/list` 和 `tools/call` 建模。
3. 为未知工具返回 JSON-RPC 错误。

## 官方参考链接

- [MCP Server Concepts](https://modelcontextprotocol.io/docs/concepts/servers)
- [Zod Documentation](https://zod.dev)

