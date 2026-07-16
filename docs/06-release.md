# Release Guideline

发布流程应让每次变更可追踪、可验证、可回滚。

## Versioning

推荐使用语义化版本：

- MAJOR: 不兼容变更。
- MINOR: 向后兼容的新能力。
- PATCH: 向后兼容的问题修复。

内部项目也应至少维护清晰的构建号或发布日期版本。

## Release checklist

发布前使用 `templates/release-checklist.md`。

## Rollout strategy

根据风险选择：

- Full rollout: 低风险、小范围变更。
- Phased rollout: 中等风险，按用户、区域或流量逐步放量。
- Feature flag: 需要快速开关或灰度控制的功能。
- Blue-green or canary: 基础设施或核心路径变更。

## Rollback

每次发布前必须明确：

- 什么信号触发回滚。
- 谁有权限执行回滚。
- 回滚步骤。
- 数据是否需要回滚或修复。
- 回滚后如何验证服务恢复。

## Post-release

发布后观察：

- 错误率。
- 延迟。
- 资源使用。
- 关键业务指标。
- 用户反馈和支持工单。
