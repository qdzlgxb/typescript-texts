# 26 Worker Pool、限流与背压

## 学习目标

- 理解并发数限制和背压。
- 为批量文档处理设计任务队列。
- 避免外部服务被瞬时请求打爆。

## 工程场景

`ts-lab` 要批量分析大量文档，并调用 AI 生成摘要。直接 `Promise.all` 所有任务会造成内存和外部服务压力。

## 核心概念

```ts
async function mapLimit<T, R>(
  items: readonly T[],
  limit: number,
  worker: (item: T) => Promise<R>,
): Promise<R[]> {
  const results: R[] = [];
  let index = 0;

  async function run(): Promise<void> {
    while (index < items.length) {
      const current = items[index];
      index += 1;
      if (current !== undefined) {
        results.push(await worker(current));
      }
    }
  }

  await Promise.all(Array.from({ length: limit }, () => run()));
  return results;
}
```

## 渐进案例

```ts
const summaries = await mapLimit(documents, 3, async (document) => {
  return summarizeDocument(document.content);
});
```

限流要靠明确数字和队列策略，而不是依赖运行时“自然变慢”。

## 常见坑

- 对几千个任务直接 `Promise.all`。
- 没有重试、超时和失败策略。
- 结果顺序要求不清晰。

## 练习题

1. 修改 `mapLimit`，保持输入顺序。
2. 增加失败重试次数。
3. 为超过队列长度的请求返回背压错误。

## 官方参考链接

- [Promise](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [Bun Workers](https://bun.com/docs/api/workers)

