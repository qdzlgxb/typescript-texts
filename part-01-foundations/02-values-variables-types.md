# 02 值、变量与基础类型

## 学习目标

- 掌握类型标注和类型推断的分工。
- 使用 `string`、`number`、`boolean`、`null`、`undefined`、字面量类型建模。
- 理解 `unknown` 优先于 `any` 的原因。

## 工程场景

`ts-lab` 需要保存应用名称、版本、运行模式和命令结果。先用基础类型把这些值建模清楚。

## 核心概念

TypeScript-first 的写法不是给每个局部变量都写类型，而是在边界处写清契约，让局部实现交给推断。

```ts
type RuntimeMode = "development" | "test" | "production";

type CommandResult = {
  ok: boolean;
  message: string;
  exitCode: number;
};

function formatResult(result: CommandResult): string {
  return `${result.exitCode}: ${result.message}`;
}
```

外部输入先按 `unknown` 处理：

```ts
function readText(input: unknown): string {
  if (typeof input === "string") {
    return input;
  }
  throw new Error("Expected text");
}
```

## 渐进案例

```ts
type AppConfig = {
  mode: RuntimeMode;
  verbose: boolean;
};

const config: AppConfig = {
  mode: "development",
  verbose: true,
};

const result: CommandResult = {
  ok: true,
  message: `running in ${config.mode}`,
  exitCode: 0,
};

console.log(formatResult(result));
```

## 常见坑

- 用宽泛的 `string` 表达有限选项。
- 对来自命令行、文件、环境变量的数据直接断言。
- 为所有局部变量写显式类型，反而遮蔽推断能力。

## 练习题

1. 定义 `LogLevel = "debug" | "info" | "warn" | "error"`。
2. 为 `ts-lab` 增加 `AppConfig`，包含 `logLevel`。
3. 写 `parseMode(input: unknown): RuntimeMode`。

## 官方参考链接

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)

