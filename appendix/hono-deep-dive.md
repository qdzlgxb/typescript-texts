# Hono 深入讲解

Hono 是一个基于 Web 标准 API 的轻量后端框架。它适合 Bun、边缘运行时和传统服务端环境。本章以 Bun + Hono + Zod 为主线，讲清路由、上下文、中间件、验证、错误处理、测试、RPC 和工程分层。

## 安装

```sh
bun add hono zod @hono/zod-validator
bun add -d @types/bun typescript
```

最小服务：

```ts
import { Hono } from "hono";

const app = new Hono();

app.get("/healthz", (context) => {
  return context.json({ ok: true });
});

Bun.serve({
  port: 3000,
  fetch: app.fetch,
});
```

## 路由与上下文

```ts
const app = new Hono();

app.get("/documents/:id", (context) => {
  const id = context.req.param("id");
  return context.json({ id, title: "TypeScript" });
});

app.get("/search", (context) => {
  const query = context.req.query("q") ?? "";
  return context.json({ query });
});
```

Hono 的 `context` 包含请求、响应构造、变量、环境绑定等能力。业务逻辑不要直接散落在 handler 中，应拆成 service。

## 请求体验证

使用 `@hono/zod-validator` 可以把 Zod schema 接入路由。

```ts
import { Hono } from "hono";
import { zValidator } from "@hono/zod-validator";
import { z } from "zod";

const CreateDocumentSchema = z.object({
  title: z.string().min(1),
  content: z.string().min(1),
});

const app = new Hono();

app.post(
  "/documents",
  zValidator("json", CreateDocumentSchema),
  (context) => {
    const input = context.req.valid("json");
    return context.json(
      {
        id: crypto.randomUUID(),
        ...input,
      },
      201,
    );
  },
);
```

验证后的 `input` 已经是 schema 推断出的 TypeScript 类型。

## 中间件

中间件用于请求级横切逻辑：requestId、日志、认证、CORS、安全头、限流。

```ts
import type { MiddlewareHandler } from "hono";

type Variables = {
  requestId: string;
};

const requestId: MiddlewareHandler<{ Variables: Variables }> = async (context, next) => {
  context.set("requestId", crypto.randomUUID());
  await next();
};

const app = new Hono<{ Variables: Variables }>();
app.use("*", requestId);

app.get("/healthz", (context) => {
  return context.json({
    ok: true,
    requestId: context.get("requestId"),
  });
});
```

常用官方中间件：

```ts
import { cors } from "hono/cors";
import { logger } from "hono/logger";
import { secureHeaders } from "hono/secure-headers";

app.use("*", logger());
app.use("*", secureHeaders());
app.use("/api/*", cors());
```

## 错误处理

统一错误响应能避免 handler 中到处写重复分支。

```ts
class AppError extends Error {
  constructor(
    readonly code: string,
    readonly status: 400 | 401 | 403 | 404 | 500,
    message: string,
  ) {
    super(message);
  }
}

app.onError((error, context) => {
  if (error instanceof AppError) {
    return context.json(
      {
        code: error.code,
        message: error.message,
      },
      error.status,
    );
  }

  return context.json(
    {
      code: "internal-error",
      message: "Internal Server Error",
    },
    500,
  );
});
```

不要把内部错误堆栈返回给客户端。日志中记录内部细节，响应中保留稳定错误码。

## 分层结构

```text
src/
  app.ts
  routes/
    documents.ts
  services/
    document-service.ts
  domain/
    document.ts
  infrastructure/
    db.ts
```

`app.ts`：

```ts
import { Hono } from "hono";
import { documentRoutes } from "./routes/documents";

export const app = new Hono();

app.get("/healthz", (context) => context.json({ ok: true }));
app.route("/documents", documentRoutes);
```

`main.ts`：

```ts
import { app } from "./app";

Bun.serve({
  port: Number(Bun.env.PORT ?? "3000"),
  fetch: app.fetch,
});
```

这样测试可以直接导入 `app`，不需要启动端口。

## 测试

Hono 的 `app.request` 适合单元测试和轻量集成测试。

```ts
import { describe, expect, test } from "bun:test";
import { app } from "../src/app";

describe("GET /healthz", () => {
  test("returns ok", async () => {
    const response = await app.request("/healthz");
    expect(response.status).toBe(200);
    await expect(response.json()).resolves.toEqual({ ok: true });
  });
});
```

测试 POST：

```ts
test("creates document", async () => {
  const response = await app.request("/documents", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({
      title: "Hono",
      content: "Type-safe API",
    }),
  });

  expect(response.status).toBe(201);
});
```

## Hono RPC

Hono 可以把服务端路由类型用于客户端调用。适合 TypeScript 全栈项目。

```ts
// server
const routes = app
  .get("/healthz", (context) => context.json({ ok: true }))
  .post("/documents", zValidator("json", CreateDocumentSchema), (context) => {
    const input = context.req.valid("json");
    return context.json({ id: crypto.randomUUID(), ...input }, 201);
  });

export type AppType = typeof routes;
```

```ts
// client
import { hc } from "hono/client";
import type { AppType } from "./server";

const client = hc<AppType>("http://localhost:3000");
const response = await client.healthz.$get();
```

RPC 类型不能替代运行时校验。服务端仍要验证请求。

## 文件上传

```ts
app.post("/upload", async (context) => {
  const form = await context.req.formData();
  const file = form.get("file");

  if (!(file instanceof File)) {
    return context.json({ code: "file-required" }, 400);
  }

  if (file.size > 5 * 1024 * 1024) {
    return context.json({ code: "file-too-large" }, 400);
  }

  const text = await file.text();
  return context.json({ chars: text.length });
});
```

上传必须限制大小、类型和业务格式。

## 与 Drizzle 集成

```ts
type DocumentService = {
  create(input: { title: string; content: string }): Promise<{ id: string }>;
};

function createDocumentRoutes(service: DocumentService): Hono {
  const routes = new Hono();

  routes.post("/", zValidator("json", CreateDocumentSchema), async (context) => {
    const input = context.req.valid("json");
    const document = await service.create(input);
    return context.json(document, 201);
  });

  return routes;
}
```

handler 依赖 service 接口，测试时传 fake service，生产时传 Drizzle 实现。

## 常见坑

- handler 中同时做验证、业务、数据库、AI 调用和格式化。
- 没有统一错误响应。
- 中间件变量没有通过 Hono 泛型建模。
- Hono RPC 当作安全机制，忽略服务端验证。
- 测试通过真实端口启动服务，导致测试慢且不稳定。

## 官方参考链接

- [Hono Getting Started](https://hono.dev/docs/)
- [Hono Routing](https://hono.dev/docs/api/routing)
- [Hono Middleware](https://hono.dev/docs/concepts/middleware)
- [Hono Validation](https://hono.dev/docs/guides/validation)
- [Hono RPC](https://hono.dev/docs/guides/rpc)
- [Hono Testing](https://hono.dev/docs/guides/testing)

