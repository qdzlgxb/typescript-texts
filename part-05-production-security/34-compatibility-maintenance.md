# 34 兼容性、版本化与长期维护

## 学习目标

- 为公共 API 和类型设计版本策略。
- 理解 TypeScript、Bun 和库版本升级风险。
- 建立长期维护清单。

## 工程场景

`ts-lab` 的内部包开始被多个应用使用。随意改变类型会破坏调用方。

## 核心概念

公共类型变更分类：

- 兼容：新增可选字段、新增联合分支但调用方不要求穷尽。
- 可能破坏：收窄字段类型、删除字段、改变错误码。
- 明确破坏：重命名导出、改变函数参数顺序。

```ts
export type ApiVersion = "v1" | "v2";
```

## 渐进案例

```ts
type AnalyzeResponseV1 = {
  chars: number;
  words: number;
};

type AnalyzeResponseV2 = AnalyzeResponseV1 & {
  topWords: readonly { word: string; count: number }[];
};
```

保留旧版本响应，新增版本承载扩展能力。

## 常见坑

- 公共类型没有变更记录。
- 升级 TypeScript 后不阅读 release notes。
- 依赖 `latest` 部署生产。

## 练习题

1. 为 `AnalyzeResponse` 设计 v1/v2。
2. 写一份升级 TypeScript 的检查清单。
3. 在附录记录当前版本基线。

## 官方参考链接

- [TypeScript Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/overview.html)
- [Bun Changelog](https://bun.com/blog)

