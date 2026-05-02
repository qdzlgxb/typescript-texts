# 25 AbortController、取消与超时

## 学习目标

- 使用 `AbortController` 表达取消。
- 为外部请求设置超时。
- 让服务尊重客户端断开。

## 工程场景

AI 调用、远程检索和数据库查询都可能变慢。`ts-lab api` 不能无限等待。

## 核心概念

```ts
function timeoutSignal(milliseconds: number): AbortSignal {
  const controller = new AbortController();
  setTimeout(() => controller.abort(), milliseconds);
  return controller.signal;
}

async function fetchWithTimeout(url: string, ms: number): Promise<Response> {
  return fetch(url, { signal: timeoutSignal(ms) });
}
```

## 渐进案例

```ts
async function summarizeWithTimeout(text: string, signal: AbortSignal): Promise<string> {
  if (signal.aborted) {
    throw new Error("Request aborted");
  }
  await Bun.sleep(50);
  return text.slice(0, 100);
}
```

API 路由应把请求的取消信号传给下游任务。

## 常见坑

- 只设置服务端超时，不传给下游调用。
- 取消后仍继续写数据库或发送响应。
- 把超时错误和业务失败混在一起。

## 练习题

1. 实现 `withTimeout<T>(task, ms)`。
2. 为超时错误定义类型。
3. 在 HTTP handler 中传递 `request.signal`。

## 官方参考链接

- [AbortController](https://developer.mozilla.org/docs/Web/API/AbortController)
- [Fetch API](https://developer.mozilla.org/docs/Web/API/Fetch_API)

