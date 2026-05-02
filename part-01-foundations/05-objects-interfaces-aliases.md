# 05 对象、接口与类型别名

## 学习目标

- 使用对象类型描述数据结构。
- 区分 `interface` 和 `type` 的常见用途。
- 理解结构化类型系统。

## 工程场景

`ts-lab` 的分析结果要从字符串变成结构化报告，后续 CLI、HTTP API 和 AI 工具都会复用这个报告类型。

## 核心概念

```ts
export type WordCount = {
  word: string;
  count: number;
};

export interface TextReport {
  chars: number;
  words: number;
  topWords: readonly WordCount[];
}

export function analyzeText(text: string): TextReport {
  const words = text.split(/\s+/).filter(Boolean);
  return {
    chars: text.length,
    words: words.length,
    topWords: [],
  };
}
```

经验规则：对象契约和可扩展公共 API 可用 `interface`；联合、交叉、类型工具和别名更适合 `type`。

## 渐进案例

```ts
interface Reporter {
  render(report: TextReport): string;
}

const jsonReporter: Reporter = {
  render(report) {
    return JSON.stringify(report, null, 2);
  },
};

console.log(jsonReporter.render(analyzeText("TypeScript first")));
```

TypeScript 是结构化类型系统：只要形状兼容，就能赋给接口。

## 常见坑

- 为所有对象都用类，导致模型过重。
- 用可选属性表达互斥状态。
- 在多个文件里隐式合并同一个接口，降低可读性。

## 练习题

1. 增加 `MarkdownReporter`。
2. 定义 `ReportFormat = "json" | "markdown"`。
3. 写 `createReporter(format: ReportFormat): Reporter`。

## 官方参考链接

- [Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [Interfaces](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#interfaces)

