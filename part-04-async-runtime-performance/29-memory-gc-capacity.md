# 29 内存模型、GC 与容量规划

## 学习目标

- 理解对象分配、引用和 GC 的工程影响。
- 避免一次性加载过大数据。
- 为文档处理服务做容量估算。

## 工程场景

`ts-lab` 开始处理大文档和批量导入。内存峰值来自文件内容、切片、向量、模型上下文和响应缓存。

## 核心概念

```ts
type CapacityPlan = {
  maxUploadBytes: number;
  maxChunksPerDocument: number;
  maxConcurrentJobs: number;
};

const plan: CapacityPlan = {
  maxUploadBytes: 5 * 1024 * 1024,
  maxChunksPerDocument: 200,
  maxConcurrentJobs: 3,
};
```

容量限制应该写成配置和类型，而不是埋在多个函数中。

## 渐进案例

```ts
function assertSize(bytes: number, maxBytes: number): void {
  if (bytes > maxBytes) {
    throw new Error(`File too large: ${bytes}`);
  }
}
```

大文本处理优先分块和流式传递，避免复制多份完整字符串。

## 常见坑

- 无限制上传文件。
- 批处理时把所有中间结果都保存在内存。
- 缓存没有大小和过期策略。

## 练习题

1. 为上传文件增加大小限制。
2. 设计 `ChunkingConfig`。
3. 估算 1000 篇文档同时处理时的内存上限。

## 官方参考链接

- [Bun File I/O](https://bun.com/docs/api/file-io)
- [Memory Management](https://developer.mozilla.org/docs/Web/JavaScript/Memory_management)

