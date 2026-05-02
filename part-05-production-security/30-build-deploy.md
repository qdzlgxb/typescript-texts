# 30 构建、交付与部署

## 学习目标

- 区分开发运行、构建产物和部署入口。
- 使用 Bun 构建可交付服务。
- 为环境差异设计配置。

## 工程场景

`ts-lab api` 要从本地开发进入服务器或容器环境。部署时应固定入口、配置和健康检查。

## 核心概念

开发运行：

```sh
bun run dev
```

构建单文件入口：

```sh
bun build src/main.ts --outdir dist --target bun
```

生产运行：

```sh
bun run dist/main.js
```

## 渐进案例

```json
{
  "scripts": {
    "dev": "bun --watch src/main.ts",
    "build": "bun build src/main.ts --outdir dist --target bun",
    "start": "bun run dist/main.js",
    "check": "bun run typecheck && bun test"
  }
}
```

部署前先运行 `bun run check`，再构建。

## 常见坑

- 生产环境直接使用 watch 模式。
- 构建前没有类型检查。
- 健康检查端点依赖数据库或外部模型，导致误判。

## 练习题

1. 增加 `GET /healthz` 和 `GET /readyz`。
2. 写 `build` 与 `start` 脚本。
3. 列出本地、测试、生产三套配置差异。

## 官方参考链接

- [Bun Build](https://bun.com/docs/bundler)
- [Bun Runtime](https://bun.com/docs/runtime)

