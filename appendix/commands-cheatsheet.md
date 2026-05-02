# 命令速查

## 初始化与依赖

```sh
bun init
bun add typescript @types/bun
bun add zod hono drizzle-orm bun:sqlite openai
bun add -d drizzle-kit
bun install --frozen-lockfile
bun pm ls
```

## 运行与构建

```sh
bun run src/main.ts
bun --watch src/main.ts
bun run dev
bun build src/main.ts --outdir dist --target bun
bun run dist/main.js
```

## 测试与质量

```sh
bun test
bun test --coverage
bunx tsc --noEmit
bun run check
```

## Workspaces

```sh
bun install
bun run --filter '*' check
```

## 数据库与工具

```sh
bunx drizzle-kit generate
bunx drizzle-kit migrate
bunx prisma init
```

## VS Code

- `TypeScript: Select TypeScript Version`
- `TypeScript: Restart TS Server`
- `Tasks: Run Task`
- `Debug: Start Debugging`

## 官方参考

- [Bun CLI](https://bun.com/docs/cli)
- [Bun Package Manager](https://bun.com/docs/pm)
- [Bun Test](https://bun.com/docs/test)

