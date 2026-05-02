# 19 结构化日志与错误报告

## 学习目标

- 使用结构化日志记录可检索事件。
- 区分业务错误和系统错误。
- 避免泄露敏感数据。

## 工程场景

`ts-lab api` 需要记录请求、分析任务、AI 调用和错误。日志应服务于排查，而不是随意输出字符串。

## 核心概念

```ts
type LogLevel = "debug" | "info" | "warn" | "error";

type LogEvent = {
  level: LogLevel;
  message: string;
  requestId?: string;
  fields?: Record<string, string | number | boolean>;
};

function log(event: LogEvent): void {
  console.log(JSON.stringify({
    time: new Date().toISOString(),
    ...event,
  }));
}
```

## 渐进案例

```ts
async function handleAnalyze(text: string, requestId: string): Promise<void> {
  log({ level: "info", message: "analyze.started", requestId });
  try {
    // run analysis
    log({ level: "info", message: "analyze.finished", requestId });
  } catch (error) {
    log({ level: "error", message: "analyze.failed", requestId, fields: { error: String(error) } });
  }
}
```

## 常见坑

- 日志只有自然语言，无法按字段检索。
- 打印密钥、token、完整用户输入。
- 把内部错误原样返回给客户端。

## 练习题

1. 为每个请求生成 `requestId`。
2. 增加 `redact` 函数遮盖敏感字段。
3. 把 CLI 错误也转换成结构化日志。

## 官方参考链接

- [Console API](https://developer.mozilla.org/docs/Web/API/console)
- [Bun Runtime](https://bun.com/docs/runtime)

