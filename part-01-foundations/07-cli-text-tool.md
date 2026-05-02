# 07 命令行文本工具 ts-lab

## 学习目标

- 把前面章节整合成最小 CLI。
- 使用 Bun 读取参数和文件。
- 为后续重构留下清晰类型边界。

## 工程场景

`ts-lab` 支持三个命令：`help`、`version`、`analyze <text>`。它现在仍是单文件程序，后续会拆成可测试库。

## 核心概念

CLI 的核心是把“外部输入”变成“内部命令类型”，再执行命令。

```ts
type Command =
  | { kind: "help" }
  | { kind: "version" }
  | { kind: "analyze"; text: string };

function parseCommand(args: readonly string[]): Command {
  const [name, ...rest] = args;
  if (name === "version") return { kind: "version" };
  if (name === "analyze") return { kind: "analyze", text: rest.join(" ") };
  return { kind: "help" };
}
```

## 渐进案例

```ts
function analyze(text: string): string {
  const words = text.trim().split(/\s+/).filter(Boolean);
  return JSON.stringify({
    chars: text.length,
    words: words.length,
  }, null, 2);
}

function run(command: Command): string {
  switch (command.kind) {
    case "help":
      return "usage: ts-lab [help|version|analyze <text>]";
    case "version":
      return "ts-lab 0.1.0";
    case "analyze":
      return analyze(command.text);
  }
}

console.log(run(parseCommand(Bun.argv.slice(2))));
```

运行：

```sh
bun run src/main.ts analyze "TypeScript first TypeScript"
```

## 常见坑

- 把参数解析、业务分析和输出格式混在一起，后续难测试。
- 对 `Bun.argv` 的位置做硬编码但没有封装。
- CLI 输出不稳定，导致测试难写。

## 练习题

1. 增加 `--json` 选项。
2. 支持 `analyze-file <path>`。
3. 把 `analyze` 函数改成返回对象，由 `run` 负责格式化。

## 官方参考链接

- [Bun Runtime](https://bun.com/docs/runtime)
- [Bun File I/O](https://bun.com/docs/api/file-io)

