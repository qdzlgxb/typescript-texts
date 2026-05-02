# 后端库实战

本章用同一个 `Document` API 对比 Bun.serve、Hono、Elysia、Fastify、Drizzle 和 Prisma。主线采用 Hono + Zod + Drizzle，其他框架作为选型补充。

## 公共 schema

```ts
import { z } from "zod";

export const CreateDocumentSchema = z.object({
  title: z.string().min(1),
  content: z.string().min(1),
});

export type CreateDocumentInput = z.infer<typeof CreateDocumentSchema>;
```

## Bun.serve

```ts
Bun.serve({
  port: 3000,
  async fetch(request): Promise<Response> {
    const url = new URL(request.url);

    if (request.method === "GET" && url.pathname === "/healthz") {
      return Response.json({ ok: true });
    }

    if (request.method === "POST" && url.pathname === "/documents") {
      const body = await request.json();
      const input = CreateDocumentSchema.parse(body);
      return Response.json({ id: crypto.randomUUID(), ...input }, { status: 201 });
    }

    return Response.json({ message: "Not Found" }, { status: 404 });
  },
});
```

适合小型服务、工具 API、理解底层请求响应模型。

## Hono

安装：

```sh
bun add hono zod
```

```ts
import { Hono } from "hono";

export const app = new Hono();

app.get("/healthz", (context) => context.json({ ok: true }));

app.post("/documents", async (context) => {
  const body = await context.req.json();
  const result = CreateDocumentSchema.safeParse(body);

  if (!result.success) {
    return context.json({ code: "invalid-input", issues: result.error.issues }, 400);
  }

  return context.json({ id: crypto.randomUUID(), ...result.data }, 201);
});

Bun.serve({
  port: 3000,
  fetch: app.fetch,
});
```

Hono 是本书推荐主线：轻量、Web 标准友好、Bun 兼容好。

## Elysia

安装：

```sh
bun add elysia
```

```ts
import { Elysia, t } from "elysia";

new Elysia()
  .get("/healthz", () => ({ ok: true }))
  .post(
    "/documents",
    ({ body }) => ({ id: crypto.randomUUID(), ...body }),
    {
      body: t.Object({
        title: t.String({ minLength: 1 }),
        content: t.String({ minLength: 1 }),
      }),
    },
  )
  .listen(3000);
```

Elysia 适合 Bun-first 项目，框架级 schema 和路由类型体验更强。

## Fastify

安装：

```sh
bun add fastify
```

```ts
import Fastify from "fastify";

const server = Fastify();

server.get("/healthz", async () => ({ ok: true }));

server.post("/documents", async (request, reply) => {
  const result = CreateDocumentSchema.safeParse(request.body);
  if (!result.success) {
    return reply.status(400).send({ code: "invalid-input" });
  }
  return reply.status(201).send({ id: crypto.randomUUID(), ...result.data });
});

await server.listen({ port: 3000 });
```

Fastify 适合需要成熟插件生态和已有团队经验的服务端项目。

## Drizzle

安装：

```sh
bun add drizzle-orm bun:sqlite
bun add -d drizzle-kit
```

```ts
import { Database } from "bun:sqlite";
import { drizzle } from "drizzle-orm/bun-sqlite";
import { integer, sqliteTable, text } from "drizzle-orm/sqlite-core";

export const documents = sqliteTable("documents", {
  id: text("id").primaryKey(),
  title: text("title").notNull(),
  content: text("content").notNull(),
  createdAt: integer("created_at", { mode: "timestamp" }).notNull(),
});

export type DocumentRow = typeof documents.$inferSelect;
export type NewDocumentRow = typeof documents.$inferInsert;

const sqlite = new Database("ts-lab.db");
export const db = drizzle(sqlite);
```

领域类型和数据库行类型分开：

```ts
type Document = {
  id: string;
  title: string;
  content: string;
  createdAt: Date;
};

function toDocument(row: DocumentRow): Document {
  return {
    id: row.id,
    title: row.title,
    content: row.content,
    createdAt: row.createdAt,
  };
}
```

## Prisma

安装：

```sh
bun add prisma @prisma/client
bunx prisma init
```

Prisma 适合成熟迁移、可视化工具、团队熟悉度和多数据库支持。它通过 schema 文件生成客户端类型；Drizzle 更贴近 TypeScript 代码内 schema。两者都能服务 Bun 项目，选型取决于团队工作流。

## OpenAPI

常见路线：

- Zod schema 转 OpenAPI。
- TypeBox 生成 JSON Schema。
- Elysia 使用内置 schema 生态。
- ts-rest 先定义 REST 契约。

API 文档不应和代码分离维护。优先从 schema 或契约生成。

## 测试 Hono 路由

```ts
import { describe, expect, test } from "bun:test";
import { app } from "../src/app";

describe("POST /documents", () => {
  test("creates document", async () => {
    const response = await app.request("/documents", {
      method: "POST",
      body: JSON.stringify({ title: "TS", content: "Bun" }),
      headers: { "content-type": "application/json" },
    });

    expect(response.status).toBe(201);
  });
});
```

## 常见坑

- 请求体验证、业务逻辑、数据库写入全部塞进路由处理器。
- 把数据库行直接作为公开 API 类型。
- 没有为 400、404、500 错误响应建模。
- 上传文件不限制大小。
- WebSocket 消息不用判别联合。

