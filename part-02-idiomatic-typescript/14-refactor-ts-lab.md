# 14 重构 ts-lab 为可测试库

## 学习目标

- 把 CLI 入口和核心业务分离。
- 为文本分析库建立稳定导出。
- 用测试保护重构。

## 工程场景

`ts-lab` 不再只是 CLI。HTTP API、AI 工具和 MCP Server 都会调用同一套文本分析能力。

## 核心概念

推荐结构：

```text
src/
  domain/
    report.ts
  cli/
    command.ts
    render.ts
  main.ts
test/
  report.test.ts
```

`main.ts` 只负责连接输入输出：

```ts
import { parseCommand } from "./cli/command";
import { renderCommand } from "./cli/render";

const command = parseCommand(Bun.argv.slice(2));
const output = await renderCommand(command);
console.log(output);
```

## 渐进案例

```ts
// src/domain/report.ts
export type TextReport = {
  chars: number;
  words: number;
};

export function analyzeText(text: string): TextReport {
  const normalized = text.trim();
  return {
    chars: text.length,
    words: normalized.length === 0 ? 0 : normalized.split(/\s+/).length,
  };
}
```

测试只依赖领域函数：

```ts
import { expect, test } from "bun:test";
import { analyzeText } from "../src/domain/report";

test("analyzes empty text", () => {
  expect(analyzeText("").words).toBe(0);
});
```

## 常见坑

- 在领域函数里读取 `Bun.argv` 或文件。
- 重构前没有测试，导致行为漂移。
- 导出过多内部类型。

## 练习题

1. 拆分 `domain`、`cli`、`main.ts`。
2. 为 `parseCommand` 和 `analyzeText` 写测试。
3. 让 `main.ts` 保持少于 20 行。

## 官方参考链接

- [Bun Test](https://bun.com/docs/test)
- [Modules](https://www.typescriptlang.org/docs/handbook/2/modules.html)

