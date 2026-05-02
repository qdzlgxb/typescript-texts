# 17 TSConfig、类型检查与工具链

## 学习目标

- 读懂 `tsconfig.json` 的核心选项。
- 使用严格检查保护工程边界。
- 配置 VS Code、Bun 和 TypeScript 一致工作。

## 工程场景

`ts-lab` 进入多模块阶段后，类型检查必须可重复、可自动化，不能只依赖编辑器红线。

## 核心概念

推荐应用配置：

```json
{
  "compilerOptions": {
    "target": "ES2025",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "verbatimModuleSyntax": true,
    "types": ["bun"],
    "skipLibCheck": true
  },
  "include": ["src", "test"]
}
```

VS Code 任务：

```json
{
  "label": "bun: typecheck",
  "type": "shell",
  "command": "bunx",
  "args": ["tsc", "--noEmit"],
  "problemMatcher": "$tsc"
}
```

## 渐进案例

```sh
bunx tsc --noEmit
bun test
```

库包若需要发布类型，可开启：

```json
{
  "compilerOptions": {
    "declaration": true,
    "emitDeclarationOnly": true,
    "outDir": "dist"
  }
}
```

## 常见坑

- `include` 漏掉 `test` 或 `types`。
- 编辑器使用内置 TypeScript，命令行使用项目 TypeScript。
- 用声明文件伪造运行时存在的值。

## 练习题

1. 开启 `noUncheckedIndexedAccess` 并修复报错。
2. 创建 VS Code `tasks.json` 的类型检查任务。
3. 对比应用包和库包的 `tsconfig`。

## 官方参考链接

- [TSConfig Reference](https://www.typescriptlang.org/tsconfig)
- [VS Code TypeScript](https://code.visualstudio.com/docs/languages/typescript)

