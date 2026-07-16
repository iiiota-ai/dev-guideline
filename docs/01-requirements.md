# Requirements Guideline

需求文档的重点是让团队对“为什么做、做什么、不做什么、怎么验收”达成一致。

## Required sections

- Background: 为什么现在要做。
- Goal: 用户或业务层面的目标。
- Scope: 本次包含和不包含的范围。
- User flow: 用户如何完成关键动作。
- Acceptance criteria: 可验证的完成条件。
- Constraints: 时间、技术、兼容性、合规等约束。
- Risks: 已知风险和缓解方式。

## Acceptance criteria

验收标准应使用可观察行为描述：

- 推荐：当用户输入无效邮箱时，表单展示错误信息并阻止提交。
- 避免：邮箱校验体验要好。

## Change control

需求变更应记录：

- 变更内容。
- 变更原因。
- 对工期、质量、兼容性和测试范围的影响。
- 谁确认了变更。

## Edge cases

需求阶段至少确认：

- 空状态。
- 加载中。
- 错误状态。
- 权限不足。
- 网络或外部服务失败。
- 数据量极大或极小。
- 并发或重复提交。
