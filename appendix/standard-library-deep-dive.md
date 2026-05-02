# 标准库与 Bun API 深入讲解

本章从 TypeScript 类型视角讲解标准库。重点不是背方法名，而是理解输入、输出、失败可能性和类型收窄。

## lib 与 target

`target` 影响输出目标，`lib` 影响可见的标准库类型。Bun 项目常用：

```json
{
  "compilerOptions": {
    "target": "ES2025",
    "lib": ["ES2025", "DOM", "DOM.Iterable", "DOM.AsyncIterable"],
    "types": ["bun"]
  }
}
```

`DOM` 在后端项目中也有价值，因为 `fetch`、`Request`、`Response`、`ReadableStream`、`AbortController` 都是 Web 标准 API。

## Array 与 ReadonlyArray

```ts
type Document = {
  id: string;
  title: string;
  score: number;
};

function topTitles(documents: readonly Document[], minScore: number): string[] {
  return documents
    .filter((document) => document.score >= minScore)
    .map((document) => document.title);
}
```

函数不修改数组时使用 `readonly T[]`。开启 `noUncheckedIndexedAccess` 后，索引访问更接近运行时事实：

```ts
const first = topTitles([], 0.8)[0];
if (first !== undefined) {
  console.log(first.toUpperCase());
}
```

## Object

`Object.keys` 返回 `string[]`，不是精确 key 联合。

```ts
const weights = {
  title: 0.4,
  content: 0.6,
} as const;

for (const key of Object.keys(weights) as Array<keyof typeof weights>) {
  console.log(key, weights[key]);
}
```

这种断言只适合对象来源完全受控的场景。外部对象必须先验证。

## Map 与 Set

```ts
type User = {
  id: string;
  email: string;
};

const users = new Map<string, User>();
users.set("user-1", { id: "user-1", email: "ada@example.com" });

const user = users.get("user-1");
if (user) {
  console.log(user.email);
}

const tags = new Set<string>(["typescript", "bun", "ai"]);
tags.add("api");
```

`Map#get` 返回 `T | undefined`。不要直接链式访问 `users.get(id).email`。

## Promise

```ts
type Result<T, E> =
  | { ok: true; value: T }
  | { ok: false; error: E };

async function readText(path: string): Promise<Result<string, string>> {
  try {
    return { ok: true, value: await Bun.file(path).text() };
  } catch (error) {
    return { ok: false, error: String(error) };
  }
}
```

`Promise.all` 适合所有任务都必须成功；`Promise.allSettled` 适合保留部分成功结果。

```ts
const results = await Promise.allSettled([
  readText("a.txt"),
  readText("b.txt"),
]);
```

## Iterator 与 AsyncIterator

```ts
function* range(max: number): Generator<number> {
  for (let index = 0; index < max; index += 1) {
    yield index;
  }
}

async function* readLines(path: string): AsyncGenerator<string> {
  const text = await Bun.file(path).text();
  for (const line of text.split("\n")) {
    yield line;
  }
}
```

异步迭代适合分页、文件流、模型流式输出和后台任务队列。

## Error

```ts
function errorMessage(error: unknown): string {
  if (error instanceof Error) {
    return error.message;
  }
  return String(error);
}
```

`catch` 捕获值应按 `unknown` 处理。不要假设所有抛出的值都是 `Error`。

## JSON

```ts
type JsonValue =
  | string
  | number
  | boolean
  | null
  | JsonValue[]
  | { [key: string]: JsonValue };

function toJson(value: JsonValue): string {
  return JSON.stringify(value);
}
```

`JSON.parse` 的结果应视为未知：

```ts
function parseJson(text: string): unknown {
  return JSON.parse(text);
}
```

后续用 Zod、Valibot、TypeBox 等 schema 库验证它。

## Intl

```ts
const currency = new Intl.NumberFormat("zh-CN", {
  style: "currency",
  currency: "CNY",
});

console.log(currency.format(199.9));

const date = new Intl.DateTimeFormat("zh-CN", {
  dateStyle: "medium",
  timeStyle: "short",
});

console.log(date.format(new Date()));
```

`Intl` 适合展示层格式化。领域模型里仍应保存稳定格式，例如 ISO 字符串或时间戳。

## RegExp

```ts
const pattern = /chapter-(\d+)/;
const match = pattern.exec("chapter-12");

if (match?.[1]) {
  const chapter = Number(match[1]);
  console.log(chapter);
}
```

匹配结果可能不存在，捕获组也可能不存在。TypeScript 6.0 的 ES2025 类型覆盖 `RegExp.escape` 等新 API。

## Date 与 Temporal

`Date` 简单可用，但时区和可变状态容易出错。跨系统传输建议用字符串：

```ts
type IsoDateTime = string;

type ApiRecord = {
  id: string;
  createdAt: IsoDateTime;
};
```

TypeScript 6.0 提供 Temporal 类型。运行时是否可用取决于环境和配置。使用前应确认目标运行时支持情况。

## Web API

Bun 支持大量 Web 标准 API：

```ts
const response = await fetch("https://example.com");
const request = new Request("https://example.com", { method: "GET" });
const headers = new Headers({ accept: "application/json" });
```

HTTP 服务中最常见的是 `Request`、`Response`、`URL`、`Headers`、`ReadableStream`、`AbortController`。

## Bun API

```ts
console.log(Bun.version);
console.log(Bun.revision);

const file = Bun.file("README.md");
const text = await file.text();

const server = Bun.serve({
  port: 3000,
  fetch(): Response {
    return Response.json({ ok: true });
  },
});

console.log(server.url);
```

Bun 专属 API 需要 `@types/bun` 和 `types: ["bun"]`。

## 练习

1. 写 `safeJsonParse(text)`，返回 `Result<unknown, string>`。
2. 用 `Map<string, Document>` 实现文档缓存。
3. 用 `AsyncGenerator` 模拟 AI 流式输出。
4. 使用 `Intl.NumberFormat` 格式化 token 成本。
5. 用 `AbortController` 给 `fetch` 增加超时。

