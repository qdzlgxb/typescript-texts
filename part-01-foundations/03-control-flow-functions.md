# 03 控制流与函数

## 学习目标

- 理解控制流分析如何缩小类型。
- 设计函数参数、返回值和对象参数。
- 使用 `never` 做穷尽检查。

## 工程场景

`ts-lab` 开始解析命令：`help`、`version`、`analyze`。命令是有限集合，适合用判别联合表达。

## 核心概念

```ts
type Command =
  | { kind: "help" }
  | { kind: "version" }
  | { kind: "analyze"; text: string };

function assertNever(value: never): never {
  throw new Error(`Unexpected command: ${JSON.stringify(value)}`);
}

function runCommand(command: Command): string {
  switch (command.kind) {
    case "help":
      return "usage: ts-lab [help|version|analyze]";
    case "version":
      return "ts-lab 0.1.0";
    case "analyze":
      return `chars: ${command.text.length}`;
    default:
      return assertNever(command);
  }
}
```

函数边界建议显式写返回类型，局部表达式让推断完成。

## 渐进案例

```ts
function parseCommand(args: readonly string[]): Command {
  const [name, ...rest] = args;

  if (name === "help") return { kind: "help" };
  if (name === "version") return { kind: "version" };
  if (name === "analyze") return { kind: "analyze", text: rest.join(" ") };

  return { kind: "help" };
}

const command = parseCommand(Bun.argv.slice(2));
console.log(runCommand(command));
```

## 常见坑

- 用多个可选属性表达互斥命令。
- `switch` 缺少穷尽检查。
- 函数参数太多，调用处难以阅读；超过两个参数优先考虑对象参数。

## 练习题

1. 增加 `stats` 命令，返回行数和单词数。
2. 给未知命令建模为 `{ kind: "unknown"; name: string }`。
3. 修改 `runCommand`，让新增命令触发穷尽检查。

## 官方参考链接

- [Control Flow Analysis](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)

