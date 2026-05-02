# 类型安全库实战

本章把 Zod、Valibot、TypeBox、tRPC、ts-rest 和 Effect Schema 放进同一条类型链路：外部输入先是 `unknown`，通过运行时验证后进入领域模型，再传递到 API 和测试。

## 共同业务模型

```ts
type Document = {
  id: string;
  title: string;
  content: string;
  tags: readonly string[];
  createdAt: Date;
};
```

外部创建请求不应直接写成 `Document`，因为客户端不能传 `id` 和 `createdAt`。

```ts
type CreateDocumentInput = {
  title: string;
  content: string;
  tags?: readonly string[];
};
```

## Zod

安装：

```sh
bun add zod
```

```ts
import { z } from "zod";

export const CreateDocumentSchema = z.object({
  title: z.string().min(1),
  content: z.string().min(1),
  tags: z.array(z.string().min(1)).default([]),
});

export type CreateDocumentInput = z.infer<typeof CreateDocumentSchema>;

export function createDocument(input: unknown): Document {
  const data = CreateDocumentSchema.parse(input);
  return {
    id: crypto.randomUUID(),
    title: data.title,
    content: data.content,
    tags: data.tags,
    createdAt: new Date(),
  };
}
```

`parse` 失败会抛错；API handler 中通常使用 `safeParse`，把验证错误转成 400 响应。

## Valibot

安装：

```sh
bun add valibot
```

```ts
import * as v from "valibot";

export const CreateDocumentValibot = v.object({
  title: v.pipe(v.string(), v.minLength(1)),
  content: v.pipe(v.string(), v.minLength(1)),
  tags: v.optional(v.array(v.string()), []),
});

export type CreateDocumentValibotInput = v.InferOutput<typeof CreateDocumentValibot>;

export function parseWithValibot(input: unknown): CreateDocumentValibotInput {
  return v.parse(CreateDocumentValibot, input);
}
```

Valibot 的组合方式适合希望 schema 体积小、管道清晰的项目。

## TypeBox

安装：

```sh
bun add @sinclair/typebox
```

```ts
import { Type, type Static } from "@sinclair/typebox";

export const CreateDocumentTypeBox = Type.Object({
  title: Type.String({ minLength: 1 }),
  content: Type.String({ minLength: 1 }),
  tags: Type.Optional(Type.Array(Type.String())),
});

export type CreateDocumentTypeBoxInput = Static<typeof CreateDocumentTypeBox>;
```

TypeBox 生成 JSON Schema 风格结构，适合 OpenAPI、网关、跨语言契约和高性能验证器。

## Effect Schema

安装：

```sh
bun add effect
```

```ts
import { Schema } from "effect";

export const CreateDocumentEffect = Schema.Struct({
  title: Schema.String,
  content: Schema.String,
  tags: Schema.optional(Schema.Array(Schema.String)),
});

export type CreateDocumentEffectInput = Schema.Schema.Type<typeof CreateDocumentEffect>;
```

Effect Schema 适合已经使用 Effect 处理错误、依赖和并发的项目。

## tRPC

安装：

```sh
bun add @trpc/server @trpc/client zod
```

```ts
import { initTRPC } from "@trpc/server";
import { z } from "zod";

const t = initTRPC.create();

export const appRouter = t.router({
  createDocument: t.procedure
    .input(CreateDocumentSchema)
    .mutation(({ input }) => createDocument(input)),
  getDocument: t.procedure
    .input(z.object({ id: z.string() }))
    .query(({ input }) => ({
      id: input.id,
      title: "Example",
      content: "",
      tags: [],
      createdAt: new Date(),
    })),
});

export type AppRouter = typeof appRouter;
```

tRPC 适合同一组织内的端到端 TypeScript 应用。服务端路由定义会推导客户端调用类型。

## ts-rest

安装：

```sh
bun add @ts-rest/core zod
```

```ts
import { initContract } from "@ts-rest/core";
import { z } from "zod";

const c = initContract();

export const contract = c.router({
  createDocument: {
    method: "POST",
    path: "/documents",
    body: CreateDocumentSchema,
    responses: {
      201: z.object({
        id: z.string(),
        title: z.string(),
        content: z.string(),
        tags: z.array(z.string()),
        createdAt: z.string(),
      }),
    },
  },
});
```

ts-rest 适合 REST 契约优先、跨团队、需要客户端生成或 OpenAPI 集成的项目。

## 选型判断

| 场景 | 推荐 |
| --- | --- |
| 通用输入验证 | Zod |
| 轻量 schema | Valibot |
| JSON Schema / OpenAPI | TypeBox |
| Effect 生态 | Effect Schema |
| 端到端过程调用 | tRPC |
| REST 契约共享 | ts-rest |

## 测试

```ts
import { describe, expect, test } from "bun:test";

describe("CreateDocumentSchema", () => {
  test("accepts valid input", () => {
    const result = CreateDocumentSchema.safeParse({
      title: "TypeScript",
      content: "Bun-first course",
    });
    expect(result.success).toBe(true);
  });

  test("rejects empty title", () => {
    const result = CreateDocumentSchema.safeParse({
      title: "",
      content: "content",
    });
    expect(result.success).toBe(false);
  });
});
```

运行：

```sh
bun test
bunx tsc --noEmit
```

## 常见坑

- schema 和 TypeScript 类型分开手写，时间久了不一致。
- `safeParse` 失败分支没有返回结构化错误。
- 只验证 HTTP body，不验证环境变量、数据库结果和 AI 输出。
- 为小型 REST API 过早引入端到端 RPC 框架。

