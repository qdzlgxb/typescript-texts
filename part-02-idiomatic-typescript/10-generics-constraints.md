# 10 泛型与约束

## 学习目标

- 使用泛型表达输入输出关系。
- 使用 `extends`、`keyof` 和索引访问。
- 避免没有实际关系的泛型。

## 工程场景

`ts-lab` 后续会处理文档、报告、任务等带 `id` 的实体。我们需要通用索引和查询工具。

## 核心概念

```ts
type Entity = {
  id: string;
};

function indexById<T extends Entity>(items: readonly T[]): Map<string, T> {
  return new Map(items.map((item) => [item.id, item]));
}

function pick<T, K extends keyof T>(value: T, key: K): T[K] {
  return value[key];
}
```

泛型不是“任意类型”的装饰，而是关系：`T` 从输入流向输出。

## 渐进案例

```ts
type Document = {
  id: string;
  title: string;
  content: string;
};

const documents = indexById<Document>([
  { id: "doc-1", title: "Types", content: "..." },
]);

const first = documents.get("doc-1");
if (first) {
  console.log(pick(first, "title"));
}
```

## 常见坑

- 泛型参数只出现一次，无法表达关系。
- 约束太宽，函数体内无法安全访问属性。
- 滥用显式泛型参数，遮蔽推断。

## 练习题

1. 实现 `groupBy<T, K extends string | number>`。
2. 实现 `pluck<T, K extends keyof T>`。
3. 为 `TextReport` 增加 `id` 后复用 `indexById`。

## 官方参考链接

- [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [Keyof Type Operator](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html)

