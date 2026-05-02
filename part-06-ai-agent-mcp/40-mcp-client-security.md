# 40 MCP Client、权限与审计

## 学习目标

- 理解 MCP Client 的信任边界。
- 为工具权限和审计建模。
- 设计用户确认与最小权限流程。

## 工程场景

`ts-lab` 也可以作为 MCP Client 调用其他 Server，例如文件系统、数据库或浏览器自动化工具。客户端必须控制权限。

## 核心概念

```ts
type ApprovalState =
  | { status: "pending"; reason: string }
  | { status: "approved"; approvedBy: string; at: Date }
  | { status: "denied"; deniedBy: string; at: Date };

type AuditEvent = {
  id: string;
  toolName: string;
  userId: string;
  inputSummary: string;
  approval: ApprovalState;
};
```

## 渐进案例

```ts
function requireApproval(toolName: string): boolean {
  return toolName.startsWith("file.") || toolName.startsWith("shell.");
}
```

高风险工具需要用户确认，低风险只读工具也要记录审计。

## 常见坑

- 把远端 MCP Server 当作完全可信。
- 工具结果直接进入模型上下文，未过滤敏感信息。
- 没有审计，事后无法追踪工具调用。

## 练习题

1. 设计 `ToolRisk = "low" | "medium" | "high"`。
2. 为高风险工具增加审批流程。
3. 把工具调用审计写入数据库。

## 官方参考链接

- [MCP Specification](https://modelcontextprotocol.io/specification)
- [OAuth 2.1](https://oauth.net/2.1/)

