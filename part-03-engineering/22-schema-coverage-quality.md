# 22 Schema、Coverage 与质量门禁

## 学习目标

- 用 schema 保护外部输入边界。
- 使用覆盖率辅助发现未测路径。
- 建立自动化质量门禁。

## 工程场景

`ts-lab` 已有 CLI、库和 API。每次改动都应通过类型检查、单元测试、覆盖率和 schema 测试。

## 核心概念

```ts
import { z } from "zod";

export const ApiErrorSchema = z.object({
  code: z.string(),
  message: z.string(),
});

export type ApiError = z.infer<typeof ApiErrorSchema>;
```

质量命令：

```sh
bunx tsc --noEmit
bun test --coverage
```

## 渐进案例

```json
{
  "scripts": {
    "typecheck": "bunx tsc --noEmit",
    "test": "bun test",
    "coverage": "bun test --coverage",
    "check": "bun run typecheck && bun run coverage"
  }
}
```

CI 中只运行脚本，不手写重复命令。

常用 schema 与契约库：

- Zod：通用校验、错误信息清晰、生态广。
- Valibot：轻量、管道式组合。
- TypeBox：JSON Schema 与 OpenAPI 场景。
- Effect Schema：Effect 生态中的解析和编码。
- tRPC：端到端过程调用类型。
- ts-rest：REST 契约共享和客户端生成。

## 常见坑

- 只为请求体写 schema，不验证环境变量和 AI 输出。
- 覆盖率高但断言弱。
- 在测试中通过宽断言绕过类型。

## 练习题

1. 为 API 错误响应写 schema。
2. 为环境变量 schema 写失败测试。
3. 把 `bun run check` 作为提交前必跑命令。

## 官方参考链接

- [Bun Test Coverage](https://bun.com/docs/test/coverage)
- [Zod Documentation](https://zod.dev)
