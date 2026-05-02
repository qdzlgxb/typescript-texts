# 20 HTTP 服务与 REST API

## 学习目标

- 使用 Bun 与 Hono 构建 HTTP API。
- 设计 JSON 请求和响应。
- 将 `textlab` 暴露为 REST 服务。

## 工程场景

`ts-lab` 从 CLI 扩展为服务：客户端提交文本，服务返回字符数、词数和高频词。

## 核心概念

```sh
bun add hono zod
```

```ts
import { Hono } from "hono";
import { z } from "zod";
import { analyzeText } from "@ts-lab/textlab";

const AnalyzeSchema = z.object({
  text: z.string().min(1),
});

const app = new Hono();

app.post("/analyze", async (context) => {
  const body = await context.req.json();
  const input = AnalyzeSchema.parse(body);
  return context.json(analyzeText(input.text));
});
```

## 渐进案例

```ts
app.get("/healthz", (context) => {
  return context.json({ ok: true });
});

Bun.serve({
  port: 3000,
  fetch: app.fetch,
});
```

框架选型：

- Hono：轻量、Web 标准友好，适合作为本书主线。
- Elysia：Bun-first，内置 schema 和强类型路由，适合追求框架级类型推断。
- Fastify：生态成熟，适合已有插件和团队经验的服务端项目。

## 常见坑

- 对 `await req.json()` 的结果直接信任。
- 路由处理器同时承担验证、业务、存储和格式化。
- 把内部错误堆栈返回给客户端。

## 练习题

1. 增加 `GET /healthz`。
2. 为 `POST /analyze` 的空文本返回 400。
3. 为路由写 `bun:test` 测试。

## 官方参考链接

- [Hono Documentation](https://hono.dev)
- [Bun HTTP Server](https://bun.com/docs/api/http)
