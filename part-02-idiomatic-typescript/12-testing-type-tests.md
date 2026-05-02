# 12 测试、类型测试与基准直觉

## 学习目标

- 使用 `bun:test` 测试行为。
- 使用类型级测试验证工具类型。
- 理解微基准只能辅助决策。

## 工程场景

`ts-lab` 的文本分析函数已经成为核心业务，必须先通过测试保护，再继续重构和扩展。

## 核心概念

```ts
// test/report.test.ts
import { describe, expect, test } from "bun:test";
import { analyzeText } from "../src/domain/report";

describe("analyzeText", () => {
  test("counts words", () => {
    expect(analyzeText("type type system").words).toBe(3);
  });
});
```

类型级测试：

```ts
type Equal<A, B> =
  (<T>() => T extends A ? 1 : 2) extends
  (<T>() => T extends B ? 1 : 2) ? true : false;

type Expect<T extends true> = T;
type Case = Expect<Equal<Awaited<Promise<string>>, string>>;
```

## 渐进案例

```json
{
  "scripts": {
    "test": "bun test",
    "typecheck": "bunx tsc --noEmit",
    "check": "bun run typecheck && bun test"
  }
}
```

运行：

```sh
bun run check
bun test --coverage
```

## 常见坑

- 只测成功路径，不测空输入和异常输入。
- 为了测试通过使用 `as any`。
- 运行测试但不运行类型检查。

## 练习题

1. 为 `parseCommand` 写表驱动风格测试。
2. 为 `ValueOf<T>` 写类型级测试。
3. 增加 `bun run check` 脚本。

## 官方参考链接

- [Bun Test](https://bun.com/docs/test)
- [Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)

