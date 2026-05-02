# 24 Stream、AsyncIterator 与流式处理

## 学习目标

- 使用 `AsyncGenerator` 表达流式数据。
- 理解 Web Streams 的基本类型。
- 为 AI 流式输出建立内部事件模型。

## 工程场景

`ts-lab` 后续会把大文档切片，也会把 AI 回答逐段返回给客户端。流式处理能减少等待和内存峰值。

## 核心概念

```ts
async function* lines(path: string): AsyncGenerator<string> {
  const text = await Bun.file(path).text();
  for (const line of text.split("\n")) {
    yield line;
  }
}

for await (const line of lines("README.md")) {
  console.log(line);
}
```

## 渐进案例

```ts
type StreamEvent =
  | { type: "text"; value: string }
  | { type: "done" }
  | { type: "error"; message: string };

async function* streamSummary(text: string): AsyncGenerator<StreamEvent> {
  yield { type: "text", value: text.slice(0, 20) };
  yield { type: "done" };
}
```

把 SDK 事件转换成内部判别联合，避免业务层依赖 SDK 细节。

## 常见坑

- 一次性读入大文件。
- 流式事件没有稳定类型。
- 关闭和错误事件没有建模。

## 练习题

1. 写 `chunks(text, size)` 异步生成器。
2. 把 `StreamEvent` 渲染成 Server-Sent Events 文本。
3. 为错误事件写测试。

## 官方参考链接

- [Iterators and Generators](https://www.typescriptlang.org/docs/handbook/iterators-and-generators.html)
- [ReadableStream](https://developer.mozilla.org/docs/Web/API/ReadableStream)

