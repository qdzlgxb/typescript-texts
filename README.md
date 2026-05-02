# TypeScript 从入门到精通：Bun 工程化与 AI 时代实践

本仓库是一套中文 TypeScript 教材，面向希望把 TypeScript 作为第一语言来学习工程开发，并进一步掌握 Bun 工具链、类型安全后端、AI Agent 与 MCP 的读者。教材以 TypeScript 6.0 稳定版为主线，覆盖 TypeScript 5.9 的重要特性，并在附录提示 TypeScript 7.0 Beta 的迁移方向。运行、依赖、脚本和测试全程使用 Bun。

教材不是官方文档翻译，而是以一个贯穿全书的 `ts-lab` 工程为主线：它从最小命令行文本工具开始，逐步演进为可测试库、HTTP API、数据库服务、AI 知识库、Agent 工具平台和 MCP 集成。所有代码以内嵌 Markdown 代码块交付，不额外创建源码目录。

## 学习路径

1. 入门阶段：搭好 VS Code + Bun 环境，写出能运行的 TypeScript 程序，理解值、类型、函数、集合、对象和错误。
2. 惯用阶段：掌握判别联合、接口、泛型、高级类型、测试、文档和可维护代码风格。
3. 工程阶段：使用 Bun 依赖管理、工作区、TSConfig、配置、日志、HTTP API、数据库和 schema 质量门禁构建服务。
4. 异步性能阶段：掌握事件循环、Promise、Stream、AbortController、Worker、背压、诊断和内存规划。
5. 生产安全阶段：理解构建部署、CI、漏洞管理、可观测性、兼容性和长期维护。
6. AI/MCP 阶段：以 provider-neutral 架构实现 Agent、工具调用、RAG、MCP Server/Client 和权限审计。

## 章节索引

### Part 01: Foundations

- [01 环境、VS Code、Bun 与第一个程序](part-01-foundations/01-environment-vscode-bun.md)
- [02 值、变量与基础类型](part-01-foundations/02-values-variables-types.md)
- [03 控制流与函数](part-01-foundations/03-control-flow-functions.md)
- [04 数组、元组、Map 与 Set](part-01-foundations/04-arrays-tuples-maps-sets.md)
- [05 对象、接口与类型别名](part-01-foundations/05-objects-interfaces-aliases.md)
- [06 错误处理入门](part-01-foundations/06-errors-basics.md)
- [07 命令行文本工具 ts-lab](part-01-foundations/07-cli-text-tool.md)

### Part 02: Idiomatic TypeScript

- [08 模块、导入导出与项目边界](part-02-idiomatic-typescript/08-modules-boundaries.md)
- [09 类型建模与判别联合](part-02-idiomatic-typescript/09-type-modeling-unions.md)
- [10 泛型与约束](part-02-idiomatic-typescript/10-generics-constraints.md)
- [11 高级类型与类型工具](part-02-idiomatic-typescript/11-advanced-types.md)
- [12 测试、类型测试与基准直觉](part-02-idiomatic-typescript/12-testing-type-tests.md)
- [13 文档、示例与代码风格](part-02-idiomatic-typescript/13-docs-style.md)
- [14 重构 ts-lab 为可测试库](part-02-idiomatic-typescript/14-refactor-ts-lab.md)

### Part 03: Engineering

- [15 Bun 依赖管理与脚本](part-03-engineering/15-bun-dependencies-scripts.md)
- [16 Workspaces 与多包开发](part-03-engineering/16-workspaces.md)
- [17 TSConfig、类型检查与工具链](part-03-engineering/17-tsconfig-toolchain.md)
- [18 配置、环境变量与命令行参数](part-03-engineering/18-configuration.md)
- [19 结构化日志与错误报告](part-03-engineering/19-logging-errors.md)
- [20 HTTP 服务与 REST API](part-03-engineering/20-http-rest-api.md)
- [21 数据库、Drizzle 与 Prisma](part-03-engineering/21-database-orm.md)
- [22 Schema、Coverage 与质量门禁](part-03-engineering/22-schema-coverage-quality.md)

### Part 04: Async Runtime & Performance

- [23 事件循环、Promise 与调度直觉](part-04-async-runtime-performance/23-event-loop-promises.md)
- [24 Stream、AsyncIterator 与流式处理](part-04-async-runtime-performance/24-streams-async-iterators.md)
- [25 AbortController、取消与超时](part-04-async-runtime-performance/25-abort-timeout.md)
- [26 Worker Pool、限流与背压](part-04-async-runtime-performance/26-worker-pool-rate-limit.md)
- [27 Worker、Atomics 与共享状态](part-04-async-runtime-performance/27-workers-atomics.md)
- [28 Profiling、诊断与性能分析](part-04-async-runtime-performance/28-profiling-diagnostics.md)
- [29 内存模型、GC 与容量规划](part-04-async-runtime-performance/29-memory-gc-capacity.md)

### Part 05: Production & Security

- [30 构建、交付与部署](part-05-production-security/30-build-deploy.md)
- [31 CI、测试矩阵与发布流程](part-05-production-security/31-ci-release.md)
- [32 漏洞管理与供应链安全](part-05-production-security/32-vulnerability-supply-chain.md)
- [33 可观测性与生产诊断](part-05-production-security/33-observability-diagnostics.md)
- [34 兼容性、版本化与长期维护](part-05-production-security/34-compatibility-maintenance.md)

### Part 06: AI Agent & MCP

- [35 Agent 架构与 Provider 抽象](part-06-ai-agent-mcp/35-agent-provider-abstraction.md)
- [36 工具调用与安全执行](part-06-ai-agent-mcp/36-tool-calling.md)
- [37 记忆、上下文与检索](part-06-ai-agent-mcp/37-memory-context-retrieval.md)
- [38 MCP 协议与 JSON-RPC](part-06-ai-agent-mcp/38-mcp-protocol-jsonrpc.md)
- [39 构建 MCP Server](part-06-ai-agent-mcp/39-mcp-server.md)
- [40 MCP Client、权限与审计](part-06-ai-agent-mcp/40-mcp-client-security.md)

### Appendix

- [命令速查](appendix/commands-cheatsheet.md)
- [标准库、Bun API 与生态库索引](appendix/standard-library-map.md)
- [TypeScript 语法与特性补全](appendix/typescript-language-deep-dive.md)
- [标准库与 Bun API 深入讲解](appendix/standard-library-deep-dive.md)
- [类型安全库实战](appendix/type-safe-libraries-lab.md)
- [后端库实战](appendix/backend-libraries-lab.md)
- [AI 开发库实战](appendix/ai-libraries-lab.md)
- [Vercel AI SDK 深入讲解](appendix/vercel-ai-sdk-deep-dive.md)
- [Hono 深入讲解](appendix/hono-deep-dive.md)
- [MCP TypeScript SDK 深入讲解](appendix/mcp-sdk-deep-dive.md)
- [练习提示与验收标准](appendix/exercise-hints.md)
- [官方参考资料](appendix/references.md)

## 官方资料基线

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript 6.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html)
- [TypeScript 5.9 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-9.html)
- [TSConfig Reference](https://www.typescriptlang.org/tsconfig)
- [Bun Documentation](https://bun.com/docs)
- [Bun TypeScript](https://bun.com/docs/typescript)
- [Bun Test](https://bun.com/docs/test)
- [VS Code TypeScript](https://code.visualstudio.com/docs/languages/typescript)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/specification)
