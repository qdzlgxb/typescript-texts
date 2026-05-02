# 28 Profiling、诊断与性能分析

## 学习目标

- 建立性能问题的定位流程。
- 使用 Bun 与运行时工具观察耗时。
- 区分 CPU、I/O、内存和外部服务瓶颈。

## 工程场景

`ts-lab api` 在批量分析文档时变慢。先收集证据，再决定优化方向。

## 核心概念

最小诊断信息：

```ts
type Timing = {
  name: string;
  startedAt: number;
  durationMs: number;
};

async function measure<T>(name: string, task: () => Promise<T>): Promise<T> {
  const startedAt = performance.now();
  try {
    return await task();
  } finally {
    console.log(JSON.stringify({
      name,
      durationMs: performance.now() - startedAt,
    }));
  }
}
```

## 渐进案例

```ts
const report = await measure("analyzeText", async () => {
  return analyzeText(text);
});
```

先用请求级、任务级和外部调用级计时定位范围，再考虑 profiling。

## 常见坑

- 没有基线就优化。
- 把外部 API 慢误判成代码慢。
- 只看平均值，不看尾延迟。

## 练习题

1. 为 HTTP handler 增加耗时日志。
2. 记录 AI 调用和数据库调用耗时。
3. 对同一输入重复运行，观察波动。

## 官方参考链接

- [Bun Runtime](https://bun.com/docs/runtime)
- [Performance API](https://developer.mozilla.org/docs/Web/API/Performance)

