# 09 类型建模与判别联合

## 学习目标

- 用判别联合表达业务状态。
- 避免可选字段堆叠出的非法状态。
- 用 `never` 保证新增状态被处理。

## 工程场景

`ts-lab` 的命令执行结果不再只有字符串，还需要表达成功、失败、无输出和 JSON 输出。

## 核心概念

```ts
type CommandOutput =
  | { kind: "text"; value: string }
  | { kind: "json"; value: unknown }
  | { kind: "empty" };

type CommandFailure =
  | { code: "invalid-command"; message: string }
  | { code: "invalid-input"; message: string };

type CommandResult =
  | { ok: true; output: CommandOutput }
  | { ok: false; error: CommandFailure };
```

## 渐进案例

```ts
function renderOutput(output: CommandOutput): string {
  switch (output.kind) {
    case "text":
      return output.value;
    case "json":
      return JSON.stringify(output.value, null, 2);
    case "empty":
      return "";
  }
}
```

如果新增 `kind: "markdown"`，这个函数会提醒你补充分支。

## 常见坑

- 用 `{ data?: T; error?: E }` 表达结果，允许 data 和 error 同时存在。
- 判别字段不稳定，例如有时叫 `type`，有时叫 `kind`。
- 为了省事把错误写成裸字符串。

## 练习题

1. 为 `CommandOutput` 增加 `markdown` 分支。
2. 写 `renderResult(result: CommandResult): string`。
3. 为每个错误码提供清晰消息。

## 官方参考链接

- [Discriminated Unions](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions)

