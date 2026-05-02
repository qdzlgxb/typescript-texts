# 33 可观测性与生产诊断

## 学习目标

- 建立日志、指标、追踪三类信号。
- 设计 requestId 和 traceId 贯穿链路。
- 为生产故障保留足够上下文。

## 工程场景

用户反馈 `POST /ask` 很慢。你需要知道时间花在检索、数据库、模型还是网络上。

## 核心概念

```ts
type RequestContext = {
  requestId: string;
  startedAt: number;
};

function createRequestContext(): RequestContext {
  return {
    requestId: crypto.randomUUID(),
    startedAt: performance.now(),
  };
}
```

## 渐进案例

```ts
function finishRequest(context: RequestContext, status: number): void {
  console.log(JSON.stringify({
    event: "request.finished",
    requestId: context.requestId,
    status,
    durationMs: performance.now() - context.startedAt,
  }));
}
```

后续可以把日志接入 OpenTelemetry 或云服务采集器。

## 常见坑

- 没有 requestId，无法串起一次请求的日志。
- 指标缺少标签设计，无法定位具体接口。
- 只在失败时记录，成功路径没有基线。

## 练习题

1. 为 Hono 中间件增加 requestId。
2. 记录检索、数据库和模型调用耗时。
3. 为错误响应隐藏内部错误，但记录内部原因。

## 官方参考链接

- [OpenTelemetry](https://opentelemetry.io)
- [Performance API](https://developer.mozilla.org/docs/Web/API/Performance)

