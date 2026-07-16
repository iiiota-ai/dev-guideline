# GitHub 协作模板

Languages: [中文](README.zh-CN.md) | [English](README.en.md)

本目录用于存放 GitHub 自动识别的协作模板。它们会在创建 Issue 或 Pull Request 时生效，用来统一信息结构、减少遗漏，并让评审和排查更高效。

## 当前结构

```text
.github/
├── CODEOWNERS
├── CONTRIBUTING.md
├── CONTRIBUTING.en.md
├── CONTRIBUTING.zh-CN.md
├── ISSUE_TEMPLATE/
│   ├── bug_report.md
│   ├── config.yml
│   └── feature_request.md
├── PULL_REQUEST_TEMPLATE/
│   └── default.md
├── README.md
├── README.en.md
├── README.zh-CN.md
├── SECURITY.md
├── SECURITY.en.md
├── SECURITY.zh-CN.md
├── dependabot.yml
└── workflows/
    └── ci.yml
```

## Issue 模板

Issue 模板位于：

```text
.github/ISSUE_TEMPLATE/
```

当前包含：

- `bug_report.md`: 用于提交缺陷。
- `feature_request.md`: 用于提交新功能或改进建议。
- `config.yml`: 控制 Issue 模板选择页，例如是否允许空白 Issue、展示外部支持链接。

当用户在 GitHub 页面点击 `New issue` 时，GitHub 会读取该目录下的 Markdown 文件，并展示可选模板。

每个 Issue 模板顶部的 YAML front matter 会控制模板在 GitHub 页面中的表现：

```yaml
---
name: Bug report
about: Report a reproducible defect
title: "[Bug] "
labels: bug
assignees: ""
---
```

字段含义：

- `name`: 模板显示名称。
- `about`: 模板说明。
- `title`: 新建 Issue 时预填的标题。
- `labels`: 自动添加的标签。
- `assignees`: 自动指派人，留空表示不自动指派。

### 文件名是否固定

Issue 模板的文件名不是固定的。比如 `bug_report.md` 可以改成 `defect.md`。

真正需要保持的是目录位置：

```text
.github/ISSUE_TEMPLATE/
```

文件通常使用 `.md` 格式。

## Pull Request 模板

Pull Request 模板位于：

```text
.github/PULL_REQUEST_TEMPLATE/default.md
```

当用户在 GitHub 上创建 Pull Request 时，模板内容会预填到 PR 描述框中。

当前模板包含：

- `Summary`: 说明本次变更目的。
- `Changes`: 列出主要改动。
- `Verification`: 说明如何验证。
- `Risk and rollback`: 说明风险与回滚方式。
- `Checklist`: 提醒作者检查范围、边界、安全和文档。

### 文件名是否固定

PR 模板有几种 GitHub 支持的写法。

单模板推荐写法：

```text
.github/pull_request_template.md
```

或：

```text
.github/PULL_REQUEST_TEMPLATE.md
```

目录写法：

```text
.github/PULL_REQUEST_TEMPLATE/default.md
```

当前项目使用目录写法。目录名 `PULL_REQUEST_TEMPLATE` 是 GitHub 约定，里面的文件名可以调整。

如果后续需要多个 PR 模板，可以扩展为：

```text
.github/PULL_REQUEST_TEMPLATE/
├── feature.md
├── bugfix.md
└── docs.md
```

多个 PR 模板通常需要通过 URL 参数指定：

```text
?template=feature.md
```

因此如果团队只使用一个 PR 模板，使用 `.github/pull_request_template.md` 会更直接。

## CODEOWNERS

`CODEOWNERS` 用于定义代码负责人。

当前文件：

```text
.github/CODEOWNERS
```

当 Pull Request 修改匹配路径时，GitHub 会自动请求对应用户或团队评审。

当前内容使用了占位符：

```text
@OWNER/maintainers
@OWNER/docs
@OWNER/platform
```

接入真实仓库后，需要把 `OWNER` 和团队名替换成实际 GitHub 组织、用户或团队。

## 贡献指南

`CONTRIBUTING.md` 用于说明贡献流程、PR 要求、评审重点和提交信息建议。

GitHub 会在用户创建 Issue 或 Pull Request 时提示该贡献指南。

本项目提供：

- `CONTRIBUTING.md`: GitHub 识别入口，默认中文。
- `CONTRIBUTING.zh-CN.md`: 中文版本。
- `CONTRIBUTING.en.md`: 英文版本。

## 安全策略

`SECURITY.md` 用于说明安全漏洞报告方式、支持版本和响应流程。

GitHub 会在仓库的 Security 页面展示该策略。

本项目提供：

- `SECURITY.md`: GitHub 识别入口，默认中文。
- `SECURITY.zh-CN.md`: 中文版本。
- `SECURITY.en.md`: 英文版本。

## Dependabot

`dependabot.yml` 用于配置 GitHub Dependabot。

当前只启用了 GitHub Actions 依赖更新：

```text
package-ecosystem: "github-actions"
```

这样可以自动提醒并创建 PR 来升级 workflow 中使用的 action 版本。

具体业务项目接入后，可以继续增加 npm、Maven、NuGet、Cargo、Docker 等生态配置。

## Workflows

GitHub Actions workflow 位于：

```text
.github/workflows/
```

当前包含：

```text
.github/workflows/ci.yml
```

这是一个轻量 CI，只检查仓库入口 `README.md` 是否存在。它不会构建业务代码，也不会安装依赖。

接入具体项目后，可以替换或扩展为真实的测试、构建、发布流程。

## 如何生效

这些模板只需要提交到仓库默认分支即可生效，通常是 `main` 或 `master`。

不需要额外安装插件，也不依赖 GitHub Actions。

生效位置：

- `Issues` -> `New issue`: 展示 Issue 模板。
- `Pull requests` -> `New pull request`: 预填 PR 描述模板。
- `Pull requests`: 根据 `CODEOWNERS` 自动请求负责人评审。
- `Actions`: 根据 `.github/workflows/*.yml` 运行自动化流程。
- `Security`: 展示 `SECURITY.md` 中的安全策略。
- `Dependabot`: 根据 `dependabot.yml` 创建依赖更新 PR。

## 多语言策略

GitHub 对多数 `.github` 文件没有自动语言切换机制。

本项目采用：

- 标准文件名保留为 GitHub 识别入口，例如 `README.md`、`CONTRIBUTING.md`、`SECURITY.md`。
- 语言版本使用后缀区分，例如 `.zh-CN.md` 和 `.en.md`。
- 主入口文件提供语言切换链接。
- 机器读取配置不做多语言拆分，例如 `CODEOWNERS`、`dependabot.yml`、`workflows/*.yml`。

## 维护规则

- 模板内容应保持简洁，避免让提交者填写过多无关信息。
- 新增模板前先确认是否真的对应不同工作流。
- 标签名需要和 GitHub 仓库中的 labels 保持一致。
- `CODEOWNERS` 中的用户和团队需要真实存在。
- `dependabot.yml` 中只保留项目实际使用的依赖生态。
- workflow 应先保持轻量，再根据项目技术栈扩展。
- 如果模板字段发生变化，应同步更新本说明文档。
- 如果项目不使用 GitHub Issues 或 Pull Requests，可以删除对应模板目录。
