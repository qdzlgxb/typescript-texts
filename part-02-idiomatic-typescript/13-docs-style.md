# 13 文档、示例与代码风格

## 学习目标

- 为公共类型和函数写有用文档。
- 保持 TypeScript-first 的代码风格。
- 让示例可复制、可运行、可检查。

## 工程场景

`ts-lab` 即将被拆成库和 CLI。库的公共 API 需要稳定文档，CLI 用户需要明确示例。

## 核心概念

文档应解释契约和边界，不重复代码表面含义。

```ts
/**
 * Analyze normalized text and return a stable report shape.
 *
 * External callers should validate or normalize input before calling this
 * function. Empty text is allowed and produces zero words.
 */
export function analyzeText(text: string): TextReport {
  const words = text.trim().length === 0 ? [] : text.trim().split(/\s+/);
  return { chars: text.length, words: words.length, topWords: [] };
}
```

## 渐进案例

README 示例应包含安装、运行和类型检查：

```sh
bun run src/main.ts analyze "TypeScript first"
bunx tsc --noEmit
bun test
```

代码风格建议：

- 公共函数显式返回类型。
- 外部输入使用 `unknown` 或 schema。
- 类型导入使用 `import type`。
- 领域层不依赖框架。

## 常见坑

- 注释描述“代码正在做什么”，却不解释“为什么这样设计”。
- 示例依赖隐藏前置步骤。
- 文档中的命令和实际脚本不一致。

## 练习题

1. 为 `analyzeText` 写 JSDoc。
2. 为 `Reporter` 接口写一个最小示例。
3. 检查所有示例命令是否使用 Bun。

## 官方参考链接

- [TSDoc](https://tsdoc.org)
- [TypeScript Declaration Files](https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html)

