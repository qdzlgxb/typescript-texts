# 16 Workspaces 与多包开发

## 学习目标

- 使用 Bun workspaces 组织多包项目。
- 区分应用包、领域包和工具包。
- 避免过早拆分导致维护成本上升。

## 工程场景

`ts-lab` 的文本分析能力要同时供 CLI、HTTP API 和 MCP Server 使用。可以把核心领域代码拆成内部包。

## 核心概念

根 `package.json`：

```json
{
  "name": "ts-lab-workspace",
  "private": true,
  "workspaces": ["packages/*", "apps/*"],
  "scripts": {
    "check": "bun run --filter '*' check"
  }
}
```

目录：

```text
packages/
  textlab/
apps/
  cli/
  api/
```

## 渐进案例

`packages/textlab/package.json`：

```json
{
  "name": "@ts-lab/textlab",
  "type": "module",
  "exports": {
    ".": "./src/index.ts"
  },
  "scripts": {
    "test": "bun test",
    "typecheck": "bunx tsc --noEmit",
    "check": "bun run typecheck && bun test"
  }
}
```

应用包通过工作区依赖使用它：

```json
{
  "dependencies": {
    "@ts-lab/textlab": "workspace:*"
  }
}
```

## 常见坑

- 为小项目过早引入多包结构。
- 包之间形成循环依赖。
- 每个包的 TypeScript 配置不一致。

## 练习题

1. 把 `analyzeText` 移到 `packages/textlab`。
2. 创建 `apps/cli` 调用内部包。
3. 为每个包添加 `check` 脚本。

## 官方参考链接

- [Bun Workspaces](https://bun.com/docs/install/workspaces)
- [Project References](https://www.typescriptlang.org/docs/handbook/project-references.html)

