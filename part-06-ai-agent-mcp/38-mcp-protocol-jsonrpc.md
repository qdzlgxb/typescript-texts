# 38 MCP 协议与 JSON-RPC

## 学习目标

- 理解 MCP 基于 JSON-RPC 的通信形态。
- 用 TypeScript 类型描述请求、响应和通知。
- 区分协议类型和业务类型。

## 工程场景

`ts-lab` 要把文本分析能力暴露给支持 MCP 的客户端。先理解消息模型，再实现 Server。

## 核心概念

```ts
type JsonRpcId = string | number;

type JsonRpcRequest<TParams> = {
  jsonrpc: "2.0";
  id: JsonRpcId;
  method: string;
  params?: TParams;
};

type JsonRpcResponse<TResult> = {
  jsonrpc: "2.0";
  id: JsonRpcId;
  result: TResult;
};

type JsonRpcError = {
  jsonrpc: "2.0";
  id: JsonRpcId | null;
  error: { code: number; message: string };
};
```

## 渐进案例

```ts
type ToolListResult = {
  tools: readonly {
    name: string;
    description: string;
    inputSchema: unknown;
  }[];
};
```

协议层只负责收发和校验消息，工具执行仍走内部 `Tool` 抽象。

## 常见坑

- 把 JSON-RPC 消息直接传入业务层。
- 错误码和业务错误混用。
- 没有验证 `method` 和 `params`。

## 练习题

1. 定义 JSON-RPC notification 类型。
2. 写 `isJsonRpcRequest(input: unknown)`。
3. 把工具列表转换成 MCP 工具响应。

## 官方参考链接

- [MCP Specification](https://modelcontextprotocol.io/specification)
- [JSON-RPC 2.0](https://www.jsonrpc.org/specification)

