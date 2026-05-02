# 27 Worker、Atomics 与共享状态

## 学习目标

- 理解 Bun Worker 的适用场景。
- 区分 I/O 并发和 CPU 并行。
- 了解 `SharedArrayBuffer` 与 `Atomics` 的边界。

## 工程场景

`ts-lab` 的大文本分词、嵌入预处理或压缩任务可能消耗 CPU。此时应考虑 Worker，而不是阻塞主线程。

## 核心概念

```ts
const worker = new Worker(new URL("./worker.ts", import.meta.url).href);

worker.postMessage({ type: "analyze", text: "large text" });

worker.onmessage = (event: MessageEvent<unknown>) => {
  console.log(event.data);
};
```

Worker 消息应先建模：

```ts
type WorkerMessage =
  | { type: "analyze"; text: string }
  | { type: "stop" };
```

## 渐进案例

```ts
function isWorkerMessage(input: unknown): input is WorkerMessage {
  return typeof input === "object" && input !== null && "type" in input;
}
```

`Atomics` 和共享内存只适合少数性能关键路径。多数业务先用消息传递。

## 常见坑

- 把 I/O 等待任务丢给 Worker，却没有收益。
- Worker 消息没有运行时验证。
- 过早使用共享内存，增加调试成本。

## 练习题

1. 为 Worker 输入和输出各定义判别联合。
2. 把大文本分析放到 Worker。
3. 对比 Worker 版本和普通异步版本的复杂度。

## 官方参考链接

- [Bun Workers](https://bun.com/docs/api/workers)
- [Atomics](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Atomics)

