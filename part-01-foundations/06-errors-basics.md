# 06 错误处理入门

## 学习目标

- 区分异常和可预期业务失败。
- 使用 `Result<T, E>` 建模失败。
- 安全处理 `unknown` 错误。

## 工程场景

`ts-lab` 解析命令和读取文件都可能失败。未知命令、空文本属于可预期失败；文件系统异常属于运行时异常。

## 核心概念

```ts
type Result<T, E> =
  | { ok: true; value: T }
  | { ok: false; error: E };

type ParseError =
  | { code: "empty-input"; message: string }
  | { code: "unknown-command"; command: string };

function parseText(input: string): Result<string, ParseError> {
  const text = input.trim();
  if (text.length === 0) {
    return { ok: false, error: { code: "empty-input", message: "Text is empty" } };
  }
  return { ok: true, value: text };
}
```

## 渐进案例

```ts
function getErrorMessage(error: unknown): string {
  if (error instanceof Error) {
    return error.message;
  }
  return String(error);
}

async function readTextFile(path: string): Promise<Result<string, string>> {
  try {
    return { ok: true, value: await Bun.file(path).text() };
  } catch (error) {
    return { ok: false, error: getErrorMessage(error) };
  }
}
```

## 常见坑

- `catch` 中直接访问 `error.message`。
- 用抛异常表达普通业务分支。
- `Result` 分支没有通过 `ok` 做类型缩小。

## 练习题

1. 为 `parseCommand` 返回 `Result<Command, ParseError>`。
2. 增加 `file-not-found` 错误类型。
3. 写 `formatError(error: ParseError): string` 并使用穷尽检查。

## 官方参考链接

- [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [Error](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error)

