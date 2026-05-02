# 08 模块、导入导出与项目边界

## 学习目标

- 使用 ESM 组织 TypeScript 项目。
- 区分值导入与类型导入。
- 为 `ts-lab` 建立领域、CLI 和基础设施边界。

## 工程场景

`ts-lab` 单文件已经开始变大。现在把文本分析、命令解析和入口文件拆开，让业务逻辑能被测试和复用。

## 核心概念

```ts
// src/domain/report.ts
export type TextReport = {
  chars: number;
  words: number;
};

export function analyzeText(text: string): TextReport {
  return {
    chars: text.length,
    words: text.trim().split(/\s+/).filter(Boolean).length,
  };
}
```

```ts
// src/main.ts
import { analyzeText } from "./domain/report";
import type { TextReport } from "./domain/report";

const report: TextReport = analyzeText("TypeScript first");
console.log(report);
```

## 渐进案例

推荐边界：

```text
src/
  domain/
  cli/
  infrastructure/
  main.ts
```

`domain/` 不依赖 Bun、HTTP、数据库或 AI SDK。外部系统依赖放到 `infrastructure/`。

## 常见坑

- 类型导入没有写 `import type`。
- 领域层依赖运行时 API，导致测试困难。
- 路径别名过早引入，掩盖项目结构问题。

## 练习题

1. 把 `analyzeText` 移到 `src/domain/report.ts`。
2. 把 `parseCommand` 移到 `src/cli/command.ts`。
3. 用 `bunx tsc --noEmit` 检查导入是否正确。

## 官方参考链接

- [Modules](https://www.typescriptlang.org/docs/handbook/2/modules.html)
- [Bun TypeScript](https://bun.com/docs/typescript)

