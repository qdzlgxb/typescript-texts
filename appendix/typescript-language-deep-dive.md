# TypeScript 语法与特性补全

本附录补足主线章节中没有展开的语言特性。它不是孤立语法表，而是按工程用途组织：什么时候用、如何建模、哪些地方容易误用。

## 类型别名、接口与声明合并

`type` 适合联合、交叉、条件类型、映射类型和模板字面量类型。`interface` 适合描述可扩展对象形状，特别是第三方库上下文扩展。

```ts
type Result<T, E> =
  | { ok: true; value: T }
  | { ok: false; error: E };

interface RequestContext {
  requestId: string;
}

interface RequestContext {
  userId?: string;
}
```

声明合并应谨慎使用。它适合框架扩展，不适合把业务对象分散到多个文件中拼出来。

## 类、抽象类与访问控制

TypeScript 的类适合有状态对象、生命周期和共享实现。

```ts
abstract class CommandHandler<TCommand> {
  async execute(command: TCommand): Promise<void> {
    await this.before(command);
    await this.run(command);
  }

  protected async before(_command: TCommand): Promise<void> {}

  protected abstract run(command: TCommand): Promise<void>;
}

class AnalyzeHandler extends CommandHandler<{ text: string }> {
  protected async run(command: { text: string }): Promise<void> {
    console.log(command.text.length);
  }
}
```

`private` 和 `protected` 是设计约束，不应被当成安全边界。跨进程、跨网络和外部输入仍需要运行时验证。

## 枚举取舍

新项目中优先使用字面量联合和对象常量。

```ts
const LogLevels = {
  Debug: "debug",
  Info: "info",
  Warn: "warn",
  Error: "error",
} as const;

type LogLevel = (typeof LogLevels)[keyof typeof LogLevels];
```

这种写法输出简单、类型精确，适合配置、状态和 API 字段。`enum` 更适合需要与已有协议或旧代码兼容的场景。

## Utility Types

标准工具类型是工程类型设计的基础。

```ts
type User = {
  id: string;
  email: string;
  displayName: string;
  createdAt: Date;
};

type CreateUserInput = Pick<User, "email" | "displayName">;
type PatchUserInput = Partial<Pick<User, "email" | "displayName">>;
type PublicUser = Omit<User, "createdAt">;
type UserRecord = Record<string, User>;
```

常用工具：

| 工具 | 用途 |
| --- | --- |
| `Partial<T>` | 所有属性变可选 |
| `Required<T>` | 所有属性变必选 |
| `Readonly<T>` | 所有属性变只读 |
| `Pick<T, K>` | 选取属性 |
| `Omit<T, K>` | 排除属性 |
| `Record<K, V>` | 构造键值对象 |
| `Extract<T, U>` | 从联合中提取成员 |
| `Exclude<T, U>` | 从联合中排除成员 |
| `NonNullable<T>` | 排除 `null` 和 `undefined` |
| `ReturnType<T>` | 获取函数返回类型 |
| `Parameters<T>` | 获取函数参数元组 |
| `Awaited<T>` | 获取异步结果类型 |

## 条件类型、infer 与分发

```ts
type ElementOf<T> = T extends readonly (infer Item)[] ? Item : never;
type AsyncValue<T> = T extends Promise<infer Value> ? Value : T;

type A = ElementOf<string[]>;
type B = AsyncValue<Promise<number>>;
```

条件类型遇到联合类型会分发：

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type Distributed = ToArray<string | number>;
```

`Distributed` 是 `string[] | number[]`。如果需要整体处理联合，包一层元组：

```ts
type ToSingleArray<T> = [T] extends [unknown] ? T[] : never;
type Combined = ToSingleArray<string | number>;
```

## 模板字面量类型

```ts
type Entity = "user" | "document";
type Action = "read" | "write" | "delete";
type Permission = `${Entity}:${Action}`;

const permission: Permission = "document:read";
```

适合权限、事件名、缓存键、路由键等受约束字符串。

## satisfies 与配置对象

`satisfies` 能检查对象满足约束，同时保留精确字面量。

```ts
type RouteConfig = Record<string, {
  method: "GET" | "POST";
  path: string;
}>;

const routes = {
  health: { method: "GET", path: "/healthz" },
  analyze: { method: "POST", path: "/analyze" },
} satisfies RouteConfig;

type RouteName = keyof typeof routes;
```

如果写成 `const routes: RouteConfig = ...`，键名会变宽，不利于后续推断。

## const type parameters

```ts
function defineTools<const T extends Record<string, { description: string }>>(tools: T): T {
  return tools;
}

const tools = defineTools({
  analyzeText: { description: "Analyze text" },
  summarize: { description: "Summarize document" },
});

type ToolName = keyof typeof tools;
```

这类写法常见于路由、工具注册、状态机、schema 和配置定义。

## 模块解析与类型导入

Bun 项目推荐：

```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "verbatimModuleSyntax": true,
    "types": ["bun"]
  }
}
```

类型导入：

```ts
import type { TextReport } from "./domain/report";
import { analyzeText } from "./domain/report";
```

`import type` 让值边界和类型边界分开，能减少运行时导入误解。

## 声明文件

`.d.ts` 用于描述外部模块、全局扩展和库发布类型。业务类型优先放在 `.ts` 文件中。

```ts
// src/types/app.d.ts
declare namespace App {
  type Environment = "development" | "test" | "production";
}
```

模块扩展：

```ts
declare module "hono" {
  interface ContextVariableMap {
    requestId: string;
  }
}
```

## JSX 与 TSX

当项目包含前端或服务端渲染时，使用 `.tsx`。类型边界仍然应放在组件 props 上。

```tsx
type ButtonProps = {
  label: string;
  disabled?: boolean;
  onPress(): void;
};

export function Button(props: ButtonProps) {
  return (
    <button disabled={props.disabled} onClick={props.onPress}>
      {props.label}
    </button>
  );
}
```

TSX 不改变 TypeScript-first 原则：props、事件、外部输入和服务响应仍需要明确类型。

## 装饰器

装饰器适合框架、依赖注入、ORM、元数据和横切关注点。业务代码中不要为普通函数强行引入装饰器。

```ts
function logClass(value: Function, context: ClassDecoratorContext): void {
  console.log(`class registered: ${String(context.name)}`);
}

@logClass
class AnalyzeService {}
```

使用装饰器前要确认目标 TypeScript 版本、运行时和框架要求。

## TypeScript 6.0 迁移要点

- 新项目使用现代 `target` 和 ESM 模块。
- 明确配置 `types`，例如 Bun 项目写 `"types": ["bun"]`。
- 清理旧式模块解析和过时编译选项。
- 关注 `es2025`、Temporal 类型、Iterator/Set/Map 新类型。
- 为 TypeScript 7.0 的原生编译器迁移保留类型检查基线。

## 练习

1. 用 `satisfies` 定义 `routes`，并推导 `RouteName`。
2. 用模板字面量类型定义 `ToolEvent`。
3. 为 Hono 上下文写一个模块扩展声明。
4. 把一个 `enum` 改写为 `as const` 对象和字面量联合。

