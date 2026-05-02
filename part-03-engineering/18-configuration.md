# 18 配置、环境变量与命令行参数

## 学习目标

- 把环境变量视为外部输入。
- 使用 schema 验证配置。
- 统一 CLI 参数和服务配置模型。

## 工程场景

`ts-lab api` 需要读取端口、数据库路径和模型密钥。它们来自环境变量，不能直接当作可信配置。

## 核心概念

```ts
import { z } from "zod";

const EnvSchema = z.object({
  PORT: z.coerce.number().int().min(1).default(3000),
  DATABASE_URL: z.string().default("knowledge.db"),
  OPENAI_API_KEY: z.string().optional(),
});

export type Env = z.infer<typeof EnvSchema>;

export function readEnv(input: unknown): Env {
  return EnvSchema.parse(input);
}
```

## 渐进案例

```ts
const env = readEnv(Bun.env);

Bun.serve({
  port: env.PORT,
  fetch() {
    return Response.json({ ok: true });
  },
});
```

CLI 参数也应该先解析成内部类型：

```ts
type ServeCommand = {
  kind: "serve";
  port: number;
};
```

## 常见坑

- 只在类型层声明环境变量，却没有运行时验证。
- 把密钥打印到日志。
- 配置散落在各个模块里直接读取。

## 练习题

1. 增加 `LOG_LEVEL` schema。
2. 支持 `--port 4000` 覆盖环境变量。
3. 为缺少必填配置写测试。

## 官方参考链接

- [Bun Environment Variables](https://bun.com/docs/runtime/env)
- [Zod Documentation](https://zod.dev)

