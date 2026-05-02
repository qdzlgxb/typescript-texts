# 11 高级类型与类型工具

## 学习目标

- 使用条件类型、映射类型、模板字面量类型。
- 理解 `infer`、`satisfies` 和 const type parameters。
- 为配置和路由设计可推断 API。

## 工程场景

`ts-lab` 需要声明命令表，并从命令表自动推导命令名、参数和处理器类型。

## 核心概念

```ts
type CommandSpec = {
  description: string;
  run(args: readonly string[]): Promise<string>;
};

function defineCommands<const T extends Record<string, CommandSpec>>(commands: T): T {
  return commands;
}

const commands = defineCommands({
  version: {
    description: "Print version",
    async run() {
      return "ts-lab 0.1.0";
    },
  },
});

type CommandName = keyof typeof commands;
```

`const` 类型参数和 `satisfies` 都能保留配置对象的精确键名。

## 渐进案例

```ts
type AsyncReturn<T> = T extends (...args: never[]) => Promise<infer R> ? R : never;
type CommandOutput = AsyncReturn<typeof commands.version.run>;

type EventName<Name extends string> = `command:${Name}:finished`;
type VersionFinished = EventName<"version">;
```

## 常见坑

- 类型工具过度复杂，调用方难理解。
- 忘记条件类型对联合类型会分发。
- 用断言绕过配置错误，而不是用 `satisfies` 检查。

## 练习题

1. 实现 `ValueOf<T>`。
2. 实现 `RequiredByKey<T, K>`。
3. 用模板字面量类型定义命令事件名。

## 官方参考链接

- [Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)
- [Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)

