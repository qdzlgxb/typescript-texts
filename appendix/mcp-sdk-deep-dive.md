# MCP TypeScript SDK 深入讲解

MCP 是 Model Context Protocol，用于让模型应用以统一方式发现和调用工具、资源和提示模板。本章聚焦官方 TypeScript SDK 在 Bun 项目中的用法，并把协议层、工具层和权限审计分开。

说明：官方 TypeScript SDK 的 `main` 分支正在推进 v2 预发布；生产项目应优先使用 v1.x 稳定包 `@modelcontextprotocol/sdk`。本章以 v1.x 生产写法为主，并在末尾说明 v2 迁移关注点。

## 安装

```sh
bun add @modelcontextprotocol/sdk zod
```

MCP Server 最常见的本地传输是 stdio。它适合被 IDE、桌面客户端或本地 Agent 启动。

## 最小 Server

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new McpServer({
  name: "ts-lab",
  version: "0.1.0",
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

Server 元数据要稳定。客户端会依赖 name、version 和能力列表。

## 注册工具

工具是模型可以请求执行的能力。工具输入必须有 schema，输出要保持结构化。

```ts
import { z } from "zod";

const AnalyzeInputSchema = z.object({
  text: z.string().min(1),
  limit: z.number().int().min(1).max(20).default(5),
});

type AnalyzeInput = z.infer<typeof AnalyzeInputSchema>;

type TextReport = {
  chars: number;
  words: number;
  topWords: readonly { word: string; count: number }[];
};

function analyzeText(input: AnalyzeInput): TextReport {
  const words = input.text.trim().split(/\s+/).filter(Boolean);
  return {
    chars: input.text.length,
    words: words.length,
    topWords: [],
  };
}

server.tool(
  "analyze_text",
  {
    text: z.string().min(1),
    limit: z.number().int().min(1).max(20).default(5),
  },
  async (input) => {
    const report = analyzeText(input);
    return {
      content: [
        {
          type: "text",
          text: JSON.stringify(report, null, 2),
        },
      ],
    };
  },
);
```

工具返回给模型的内容应裁剪、脱敏、可审计。不要把内部对象、密钥或完整日志直接返回。

## 资源 Resources

资源用于暴露可读取上下文，例如文档、配置说明、课程章节。

```ts
server.resource(
  "course-readme",
  "ts-lab://course/readme",
  async () => {
    const text = await Bun.file("README.md").text();
    return {
      contents: [
        {
          uri: "ts-lab://course/readme",
          mimeType: "text/markdown",
          text,
        },
      ],
    };
  },
);
```

资源读取也需要权限边界。不要把整个文件系统作为资源暴露。

## 提示 Prompts

Prompt 模板用于向客户端提供可复用任务入口。

```ts
server.prompt(
  "summarize_chapter",
  {
    chapterTitle: z.string().min(1),
  },
  ({ chapterTitle }) => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `Summarize the TypeScript chapter: ${chapterTitle}`,
        },
      },
    ],
  }),
);
```

Prompt 不应绕过权限。它只是模板，不是可信指令。

## 权限上下文

把权限建模为显式上下文，不要散落在工具函数里。

```ts
type ToolPermission =
  | { scope: "read-resource"; uris: readonly string[] }
  | { scope: "analyze-text" };

type ToolContext = {
  userId: string;
  permissions: readonly ToolPermission[];
};

function canAnalyze(context: ToolContext): boolean {
  return context.permissions.some((permission) => permission.scope === "analyze-text");
}
```

stdio server 在本地运行时也不能假设完全可信。调用方可能传入恶意参数或超大输入。

## 审计日志

```ts
type McpAuditEvent = {
  id: string;
  toolName: string;
  userId: string;
  inputSummary: string;
  status: "allowed" | "denied" | "failed" | "succeeded";
  createdAt: string;
};

function audit(event: McpAuditEvent): void {
  console.log(JSON.stringify(event));
}
```

审计日志不要保存完整敏感输入。保存摘要、大小、资源标识和结果状态。

## 错误处理

工具错误应转换成模型能理解的结构化内容，同时服务端日志记录内部原因。

```ts
function toToolError(error: unknown): {
  content: readonly [{ type: "text"; text: string }];
  isError: true;
} {
  const message = error instanceof Error ? error.message : String(error);
  return {
    isError: true,
    content: [
      {
        type: "text",
        text: `Tool failed: ${message}`,
      },
    ],
  };
}
```

业务可预期失败可以返回 `isError: true`，系统异常还应进入日志和监控。

## MCP Client

客户端连接 Server 后可以列出工具并调用。业务层仍应封装自己的接口，避免到处依赖协议对象。

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

const client = new Client({
  name: "ts-lab-client",
  version: "0.1.0",
});

const transport = new StdioClientTransport({
  command: "bun",
  args: ["run", "src/mcp-server.ts"],
});

await client.connect(transport);

const tools = await client.listTools();
console.log(tools.tools.map((tool) => tool.name));
```

调用工具时要记录来源、用户、参数摘要和批准状态。

## 与 Agent 集成

```ts
type AgentTool = {
  name: string;
  description: string;
  call(input: unknown): Promise<unknown>;
};

function fromMcpTool(name: string, description: string): AgentTool {
  return {
    name,
    description,
    async call(input) {
      return client.callTool({ name, arguments: input });
    },
  };
}
```

Agent 不应直接调用所有 MCP 工具。先经过 allowlist、权限检查和用户确认。

## 测试

工具函数先做纯函数测试，MCP 传输另做集成测试。

```ts
import { expect, test } from "bun:test";

test("analyzes text", () => {
  const report = analyzeText({ text: "type type system", limit: 5 });
  expect(report.words).toBe(3);
});
```

集成测试可以启动 stdio server，但要避免依赖真实用户目录、真实密钥或无限制文件访问。

## v2 迁移关注点

官方 SDK v2 方向把 server 和 client 包拆得更细，并调整部分 API 设计。迁移时重点检查：

- 包名和导入路径。
- tool、resource、prompt 注册 API。
- transport API。
- schema 表达方式。
- 错误返回结构。
- 客户端调用结果类型。

在 v2 稳定前，生产教材和项目仍以 v1.x 稳定 SDK 为基线。

## 常见坑

- 把 MCP 工具当作可信本地函数。
- 暴露过宽资源，例如任意文件读取。
- 工具输入没有 schema。
- 没有审计日志。
- Agent 自动调用高风险工具，无用户确认。
- 业务层直接依赖 MCP 协议对象，导致后续替换困难。

## 官方参考链接

- [Model Context Protocol Specification](https://modelcontextprotocol.io/specification)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [MCP Server Concepts](https://modelcontextprotocol.io/docs/concepts/servers)
- [MCP Client Concepts](https://modelcontextprotocol.io/docs/concepts/clients)

