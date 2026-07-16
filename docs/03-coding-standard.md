# Coding Standard

代码规范服务于可读性、可维护性和长期演进。

## General rules

- 优先遵循项目已有风格。
- 命名表达业务含义，避免只有作者能懂的缩写。
- 函数保持单一职责，复杂逻辑拆分为可命名的小步骤。
- 公共 API 保持稳定，变更时提供迁移说明。
- 错误处理要显式，避免吞掉异常。
- 日志应帮助定位问题，不记录敏感信息。

## Structure

- 业务逻辑、基础设施、展示层尽量分离。
- 共享代码必须有清晰边界，不把临时需求提前抽象成通用模块。
- 配置集中管理，并区分默认值、环境变量和运行时参数。

## Comments

注释解释原因和约束，不重复代码做了什么。

推荐：

```text
// Keep this timeout below gateway idle timeout to avoid partial writes.
```

避免：

```text
// Set timeout to 25 seconds.
```

## Error handling

- 面向用户的错误信息应可理解。
- 面向开发者的错误信息应可定位。
- 外部依赖失败要有超时、重试或降级策略。
- 不用异常控制正常流程。

## Configuration

- 本地示例配置使用 `.env.example` 或同类文件。
- 密钥和个人配置不提交。
- 配置项要有说明、默认值和作用范围。
