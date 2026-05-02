# 31 CI、测试矩阵与发布流程

## 学习目标

- 把类型检查和测试放进 CI。
- 设计分支、版本和发布步骤。
- 使用测试矩阵覆盖运行环境。

## 工程场景

`ts-lab` 进入团队协作阶段。每个变更都必须自动验证，避免只在作者机器上可用。

## 核心概念

CI 最小步骤：

```sh
bun install --frozen-lockfile
bun run check
bun run build
```

GitHub Actions 示例：

```yaml
name: ci
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
      - run: bun install --frozen-lockfile
      - run: bun run check
      - run: bun run build
```

## 渐进案例

发布流程：

1. 更新版本和变更记录。
2. 运行 `bun run check`。
3. 构建产物。
4. 打 tag。
5. 部署或发布包。

## 常见坑

- CI 没有锁定依赖。
- 只测主包，不测 workspace 子包。
- 发布流程没有回滚方案。

## 练习题

1. 为 `ts-lab` 写 GitHub Actions。
2. 增加 Bun 版本矩阵。
3. 设计失败后回滚步骤。

## 官方参考链接

- [Bun CI](https://bun.com/docs/guides/runtime/cicd)
- [GitHub Actions](https://docs.github.com/actions)

