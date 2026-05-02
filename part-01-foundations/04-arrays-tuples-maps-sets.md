# 04 数组、元组、Map 与 Set

## 学习目标

- 使用数组、只读数组、元组、`Map` 和 `Set`。
- 理解索引访问可能得到 `undefined`。
- 用集合类型表达文本分析结果。

## 工程场景

`ts-lab analyze` 需要把文本切分成词，统计词频，并输出最高频词。

## 核心概念

```ts
type WordCount = readonly [word: string, count: number];

function tokenize(text: string): string[] {
  return text
    .toLowerCase()
    .split(/\s+/)
    .filter((word) => word.length > 0);
}

function countWords(words: readonly string[]): Map<string, number> {
  const counts = new Map<string, number>();
  for (const word of words) {
    counts.set(word, (counts.get(word) ?? 0) + 1);
  }
  return counts;
}
```

`readonly string[]` 表示函数不会修改输入数组。`Map#get` 返回 `number | undefined`，所以需要 `??`。

## 渐进案例

```ts
function topWords(text: string, limit: number): WordCount[] {
  const counts = countWords(tokenize(text));
  return [...counts.entries()]
    .sort((left, right) => right[1] - left[1])
    .slice(0, limit);
}

const ignored = new Set<string>(["the", "a", "an"]);
const result = topWords("the type system type type", 3)
  .filter(([word]) => !ignored.has(word));

console.log(result);
```

## 常见坑

- 对 `array[0]` 直接访问属性。
- 用普通数组表达固定位置含义，导致调用方猜测元素语义。
- 忽略 `Map#get` 可能不存在。

## 练习题

1. 增加 `uniqueWords(text): Set<string>`。
2. 把 `WordCount` 改成带命名元素的只读元组。
3. 开启 `noUncheckedIndexedAccess` 后修复索引访问错误。

## 官方参考链接

- [Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [MDN Map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map)

