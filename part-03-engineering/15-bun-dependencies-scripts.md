# 15 Bun 依赖管理与脚本

## 学习目标

- 使用 Bun 管理依赖、开发依赖和脚本。
- 理解 `package.json` 在 TypeScript 项目中的角色。
- 为 `ts-lab` 建立稳定工程命令。

## 工程场景

`ts-lab` 开始引入 schema、HTTP 框架、数据库和 AI SDK。依赖需要被明确分类，脚本需要覆盖开发、测试和类型检查。

## 核心概念

```sh
bun add zod
bun add -d typescript @types/bun
```

推荐脚本：

```json
{
  "scripts": {
    "dev": "bun --watch src/main.ts",
    "test": "bun test",
    "typecheck": "bunx tsc --noEmit",
    "check": "bun run typecheck && bun test"
  }
}
```

`bun.lock` 锁定依赖解析结果，应提交到仓库。

## 渐进案例

引入 Zod 解析外部输入：

```ts
import { z } from "zod";

export const AnalyzeInputSchema = z.object({
  text: z.string().min(1),
});

export type AnalyzeInput = z.infer<typeof AnalyzeInputSchema>;
```

## 常见坑

- 把开发依赖装成生产依赖。
- 只运行 `bun test`，不运行 `bunx tsc --noEmit`。
- 同一项目混用多套包管理命令。

## 练习题

1. 为 `ts-lab` 增加 `check` 脚本。
2. 安装 Zod 并写一个输入 schema。
3. 解释哪些依赖应该放在 `devDependencies`。

## 官方参考链接

- [Bun Package Manager](https://bun.com/docs/pm)
- [Bun Scripts](https://bun.com/docs/cli/run)

