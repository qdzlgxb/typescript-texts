# 23 事件循环、Promise 与调度直觉

## 学习目标

- 理解异步任务、Promise 和调度顺序。
- 设计不会阻塞服务的异步 API。
- 用类型表达异步结果。

## 工程场景

`ts-lab api` 需要同时处理 HTTP 请求、文件读取、数据库访问和 AI 调用。异步边界必须清晰。

## 核心概念

```ts
type AsyncResult<T, E> = Promise<
  | { ok: true; value: T }
  | { ok: false; error: E }
>;

async function readDocument(path: string): AsyncResult<string, string> {
  try {
    return { ok: true, value: await Bun.file(path).text() };
  } catch (error) {
    return { ok: false, error: String(error) };
  }
}
```

`async` 函数总是返回 `Promise<T>`。不要让异步函数的错误形态隐式散落在 `throw` 中。

## 渐进案例

```ts
const [config, prompt] = await Promise.all([
  Bun.file("config.json").text(),
  Bun.file("prompt.txt").text(),
]);

console.log(config.length + prompt.length);
```

并发不是无限并行。对外部服务和大文件要配合限流。

## 常见坑

- 忘记 `await`，把 `Promise<T>` 当成 `T`。
- 在请求处理器中执行大量同步 CPU 工作。
- `catch` 中把错误当作 `Error`。

## 练习题

1. 写 `settle<T>(task: Promise<T>)`。
2. 用 `Promise.allSettled` 读取多个文件。
3. 为异步错误返回设计判别联合。

## 官方参考链接

- [Promise](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [Bun File I/O](https://bun.com/docs/api/file-io)

