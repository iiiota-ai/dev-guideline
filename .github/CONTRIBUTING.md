# Contributing

感谢你参与项目建设。本文档说明提交变更前需要遵守的基本约定。

## Before you start

- 先确认 Issue、需求说明或任务背景是否清楚。
- 对较大的变更，先提交设计说明或 ADR。
- 避免把多个无关目标放进同一个 Pull Request。

## Development flow

1. 从默认分支创建工作分支。
2. 按需求补充或更新文档、模板和测试。
3. 本地完成必要验证。
4. 创建 Pull Request，并按模板填写说明。
5. 根据评审意见调整。

## Pull request expectations

PR 应说明：

- 为什么要改。
- 改了什么。
- 如何验证。
- 风险和回滚方式。

## Review expectations

评审重点包括：

- 行为是否符合需求。
- 边界和错误场景是否考虑。
- 测试是否覆盖主要风险。
- 文档和模板是否同步更新。
- 是否引入安全、兼容性或维护风险。

## Commit style

推荐使用清晰的动词开头：

```text
Add release checklist template
Update review guideline
Fix issue template labels
```

不强制提交格式，但提交信息应能让维护者理解变更意图。
