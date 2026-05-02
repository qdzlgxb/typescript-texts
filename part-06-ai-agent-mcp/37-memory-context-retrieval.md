# 37 记忆、上下文与检索

## 学习目标

- 区分短期上下文、长期记忆和知识检索。
- 为 RAG 数据流建模。
- 保留引用来源。

## 工程场景

`ts-lab` 的 AI 知识库需要把文档切片、检索相关内容，并让回答带来源。

## 核心概念

```ts
export type DocumentChunk = {
  id: string;
  documentId: string;
  content: string;
  embedding: readonly number[];
};

export type RetrievalResult = {
  chunk: DocumentChunk;
  score: number;
};

export type Answer = {
  text: string;
  sources: readonly { documentId: string; chunkId: string }[];
};
```

## 渐进案例

```ts
function buildContext(results: readonly RetrievalResult[]): string {
  return results
    .map((result, index) => `[${index + 1}] ${result.chunk.content}`)
    .join("\n\n");
}
```

回答应引用检索结果，不应凭空生成 source。

## 常见坑

- 只保存文本，不保存 source。
- 把所有历史消息塞进上下文。
- 检索结果没有分数和过滤策略。

## 练习题

1. 设计 `MemoryEntry` 类型。
2. 给 `Answer` 增加置信度字段。
3. 为 `buildContext` 写测试。

## 官方参考链接

- [OpenAI Embeddings](https://platform.openai.com/docs/guides/embeddings)
- [LangChain.js Retrieval](https://js.langchain.com)

