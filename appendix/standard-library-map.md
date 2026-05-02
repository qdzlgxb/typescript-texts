# 标准库、Bun API 与生态库索引

## TypeScript 与标准内置对象

| 主题 | 学习重点 |
| --- | --- |
| `Array` / `ReadonlyArray` | 集合变换、只读输入、索引访问安全 |
| `Map` / `Set` | 字典、去重、`get` 可能返回 `undefined` |
| `Promise` | 异步结果、并发、错误传播 |
| `Iterator` / `AsyncIterator` | 流式处理、分页、模型输出流 |
| `Error` | `unknown` 错误、错误消息提取 |
| `JSON` | `JSON.parse` 返回未知数据，需要 schema |
| `Intl` | 数字、日期、列表和相对时间本地化 |
| `RegExp` | 文本解析、匹配结果可能不存在 |
| `Date` / Temporal 类型 | 时间建模、序列化边界 |

## Bun API

| API | 用途 |
| --- | --- |
| `Bun.argv` | CLI 参数 |
| `Bun.env` | 环境变量读取 |
| `Bun.file` | 文件读取 |
| `Bun.serve` | HTTP 服务 |
| `bun:test` | 测试、mock、断言、覆盖率 |
| `bun:sqlite` | SQLite 数据库 |
| Worker | CPU 密集任务隔离 |

## 类型安全生态

| 库 | 适用场景 |
| --- | --- |
| Zod | 通用 schema、运行时验证、类型推断 |
| Valibot | 轻量、管道式 schema |
| TypeBox | JSON Schema、OpenAPI、高性能验证 |
| Effect Schema | Effect 生态、编码解码、组合式错误 |
| tRPC | 同团队前后端端到端类型 |
| ts-rest | REST 契约共享、OpenAPI 友好 |

## 后端生态

| 库 | 适用场景 |
| --- | --- |
| Hono | Web 标准、轻量 API、Bun 友好 |
| Elysia | Bun-first、内置 schema、强类型路由 |
| Fastify | 成熟插件生态、传统服务端工程 |
| Drizzle ORM | TypeScript schema、轻量 SQL 类型 |
| Prisma | 生成式客户端、成熟迁移和工具 |

## AI 生态

| 库 | 适用场景 |
| --- | --- |
| OpenAI SDK | 直接调用 OpenAI API |
| Vercel AI SDK | 多模型统一、流式输出、工具调用 |
| LangChain.js | 链式编排、retriever、工具集成 |
| LangGraph.js | 有状态 Agent、图式工作流 |

## 官方参考

- [MDN Standard Built-ins](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects)
- [Bun API](https://bun.com/docs/api)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)

