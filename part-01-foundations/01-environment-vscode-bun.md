# 01 环境、VS Code、Bun 与第一个程序

## 学习目标

- 安装并确认 Bun、TypeScript 与 VS Code 工作区。
- 理解 `ts-lab` 是贯穿全书的工程边界。
- 写出、运行并类型检查第一个 TypeScript 程序。

## 工程场景

`ts-lab` 从一个最小命令行工具开始。它先输出版本和帮助信息，后续会逐步扩展为文本分析库、HTTP 服务、AI 知识库和 MCP 工具平台。

## 核心概念

Bun 在本书中同时承担运行时、依赖管理、脚本执行和测试运行器。TypeScript 负责静态检查与编辑器类型体验。VS Code 需要使用工作区里的 TypeScript SDK，避免编辑器版本和命令行版本不一致。

```sh
mkdir ts-lab
cd ts-lab
bun init
bun add typescript @types/bun
```

推荐 `tsconfig.json`：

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

VS Code 工作区建议：

```json
{
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.preferences.preferTypeOnlyAutoImports": true,
  "editor.formatOnSave": true
}
```

推荐插件：

- Bun for Visual Studio Code：识别 Bun 项目、运行与调试 `.ts` 文件。
- ESLint：在团队项目中执行静态规则。
- Prettier：统一 Markdown、JSON 和 TypeScript 格式。
- Error Lens：把类型错误直接显示在代码行。
- Pretty TypeScript Errors：改善复杂类型错误的阅读体验。
- GitLens：查看变更历史和作者上下文。
- Todo Tree：集中查看 `TODO` 和 `FIXME`。
- REST Client 或 Thunder Client：在编辑器内调用 HTTP API。

`.vscode/settings.json` 完整示例：

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.organizeImports": "explicit"
  },
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.preferences.preferTypeOnlyAutoImports": true,
  "typescript.preferences.includePackageJsonAutoImports": "on",
  "typescript.inlayHints.parameterNames.enabled": "literals",
  "typescript.inlayHints.propertyDeclarationTypes.enabled": true,
  "typescript.inlayHints.functionLikeReturnTypes.enabled": true,
  "typescript.updateImportsOnFileMove.enabled": "always",
  "files.exclude": {
    "**/.git": true,
    "**/node_modules": true,
    "**/dist": true,
    "**/.bun": true,
    "**/coverage": true
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/dist": true,
    "**/coverage": true
  },
  "testing.automaticallyOpenPeekView": "never"
}
```

`.vscode/launch.json` 示例：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug current TypeScript file with Bun",
      "type": "bun",
      "request": "launch",
      "program": "${file}",
      "cwd": "${workspaceFolder}",
      "stopOnEntry": false
    },
    {
      "name": "Debug ts-lab",
      "type": "bun",
      "request": "launch",
      "program": "${workspaceFolder}/src/main.ts",
      "cwd": "${workspaceFolder}",
      "args": ["help"],
      "stopOnEntry": false
    },
    {
      "name": "Debug Bun test file",
      "type": "bun",
      "request": "launch",
      "program": "${file}",
      "cwd": "${workspaceFolder}"
    }
  ]
}
```

`.vscode/tasks.json` 示例：

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "bun: dev",
      "type": "shell",
      "command": "bun",
      "args": ["run", "dev"],
      "group": "build",
      "problemMatcher": []
    },
    {
      "label": "bun: test",
      "type": "shell",
      "command": "bun",
      "args": ["test"],
      "group": "test",
      "problemMatcher": []
    },
    {
      "label": "bun: typecheck",
      "type": "shell",
      "command": "bunx",
      "args": ["tsc", "--noEmit"],
      "group": "build",
      "problemMatcher": "$tsc"
    },
    {
      "label": "bun: check",
      "type": "shell",
      "command": "bun",
      "args": ["run", "check"],
      "group": "build",
      "problemMatcher": "$tsc"
    }
  ]
}
```

排查顺序：

1. 执行 `TypeScript: Select TypeScript Version`，选择工作区版本。
2. 执行 `TypeScript: Restart TS Server`。
3. 确认 `bun add typescript @types/bun` 已执行。
4. 确认 `tsconfig.json` 包含 `"types": ["bun"]`。
5. 用 `bunx tsc --noEmit` 对比编辑器提示和命令行结果。

## 渐进案例

```ts
// src/main.ts
type AppInfo = {
  name: "ts-lab";
  version: string;
};

const app: AppInfo = {
  name: "ts-lab",
  version: "0.1.0",
};

console.log(`${app.name} ${app.version}`);
```

```sh
bun run src/main.ts
bunx tsc --noEmit
```

## 常见坑

- Bun 能运行 `.ts` 不代表已经完成类型检查。
- 缺少 `@types/bun` 会导致 `Bun`、`bun:test` 缺少类型。
- VS Code 若未选择工作区 TypeScript，错误提示可能和命令行不同。
- 调试配置依赖 Bun 扩展能力；如果当前扩展不支持某项调试模式，先使用任务和终端保证运行路径稳定。

## 练习题

1. 为 `ts-lab` 增加 `help` 输出。
2. 在 VS Code 中执行 `TypeScript: Select TypeScript Version` 并选择工作区版本。
3. 创建 `.vscode/tasks.json`，添加 `bun test` 和 `bunx tsc --noEmit` 任务。
4. 创建 `.vscode/launch.json`，用断点调试 `src/main.ts`。

## 官方参考链接

- [Bun Installation](https://bun.com/docs/installation)
- [Bun TypeScript](https://bun.com/docs/typescript)
- [VS Code TypeScript](https://code.visualstudio.com/docs/languages/typescript)
- [VS Code Debugging](https://code.visualstudio.com/docs/editor/debugging)
- [VS Code Tasks](https://code.visualstudio.com/docs/editor/tasks)
