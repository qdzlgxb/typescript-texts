# 21 数据库、Drizzle 与 Prisma

## 学习目标

- 使用 Drizzle 建模 SQLite 表。
- 理解数据库行类型和领域类型的区别。
- 了解 Prisma 的适用场景。

## 工程场景

`ts-lab api` 需要保存文档、分析报告和后续 AI 摘要。数据库边界必须有类型和迁移策略。

## 核心概念

```sh
bun add drizzle-orm bun:sqlite
bun add -d drizzle-kit
```

```ts
import { integer, sqliteTable, text } from "drizzle-orm/sqlite-core";

export const documents = sqliteTable("documents", {
  id: text("id").primaryKey(),
  title: text("title").notNull(),
  content: text("content").notNull(),
  createdAt: integer("created_at", { mode: "timestamp" }).notNull(),
});

export type DocumentRow = typeof documents.$inferSelect;
export type NewDocumentRow = typeof documents.$inferInsert;
```

## 渐进案例

```ts
import { Database } from "bun:sqlite";
import { drizzle } from "drizzle-orm/bun-sqlite";

const sqlite = new Database("ts-lab.db");
export const db = drizzle(sqlite);
```

Prisma 安装：

```sh
bun add prisma @prisma/client
bunx prisma init
```

Drizzle 更贴近 TypeScript 文件内 schema；Prisma 更依赖生成流程和成熟工具链。

## 常见坑

- 把数据库行直接作为 API 响应。
- 迁移文件和代码 schema 不一致。
- 忽略事务边界。

## 练习题

1. 定义 `reports` 表。
2. 写 `toDocument(row: DocumentRow): Document`。
3. 比较 Drizzle 与 Prisma 的类型生成方式。

## 官方参考链接

- [Drizzle ORM](https://orm.drizzle.team)
- [Prisma Docs](https://www.prisma.io/docs)

