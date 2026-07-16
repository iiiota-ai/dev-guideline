# dev-guideline

`dev-guideline` 是一个可复制到新项目的工程规范模板。它提供工程协作规范、GitHub 协作配置、流程文档模板、lint 配置模板和不同技术栈的 `.gitignore` 模板。

它的目标不是增加流程负担，而是让团队在需求、设计、编码、测试、评审、发布这些关键环节上有一套清晰的默认做法。

## 适用场景

- 新项目初始化。
- 给已有项目补充工程规范。
- 统一团队的 Issue、PR、评审、发布流程。
- 为不同技术栈准备基础配置模板。
- 为 AI 协作提供明确的项目上下文和约束。

## 快速使用

1. 复制本仓库内容到新项目，或只复制需要的目录和文件。
2. 先填写 `templates/process/project-charter.md`，明确项目边界、技术选择和交付标准。
3. 按项目实际情况调整 `docs/` 下的规范，删除不适用的章节。
4. 根据技术栈选择 `templates/gitignore/` 和 `templates/lint/` 下的配置模板。
5. 把 `.github/` 下的 Issue、PR、CI、Dependabot、CODEOWNERS 等配置接入仓库协作流程。
6. 按项目实际需要保留或删除 `src/`、`tests/`、`build/`、`deploy/` 等通用工程目录。
7. 每次新增重要技术决策时，在 `docs/adr/` 下补充 ADR。

## 项目结构

```text
.
├── .github/
├── artifacts/
├── benchmarks/
├── build/
├── config/
├── coverage/
├── deploy/
├── dist/
├── docs/
├── examples/
├── scripts/
├── src/
├── templates/
│   ├── gitignore/
│   ├── lint/
│   └── process/
├── tests/
├── tools/
├── .editorconfig
├── .gitignore
├── LICENSE
└── README.md
```

## 顶层文件

- `README.md`: 当前项目说明入口，解释目录作用、文件用途和使用方式。
- `.editorconfig`: 编辑器基础格式规则，统一缩进、换行、编码、文件末尾换行等行为。
- `.gitignore`: 当前模板仓库自身使用的通用忽略规则。
- `LICENSE`: 当前模板仓库的许可证。

## 通用工程目录

这些目录是常见工程项目的基础骨架。具体项目可以按技术栈和规模保留、删除或继续细分。

- `src/`: 源码目录。具体项目可按模块、领域或技术层继续拆分。
- `tests/`: 测试目录。可继续拆分为 `unit/`、`integration/`、`e2e/` 等。
- `build/`: 构建脚本、构建配置或构建辅助文件目录。
- `config/`: 配置模板和默认配置目录。不要提交真实密钥或个人环境配置。
- `scripts/`: 项目自动化脚本目录，例如本地检查、生成、迁移或发布辅助脚本。
- `tools/`: 开发工具、内部辅助程序或工具配置目录。
- `examples/`: 示例代码、示例配置或使用样例目录。
- `deploy/`: 部署配置、部署脚本或环境发布说明目录。
- `benchmarks/`: 性能基准测试目录。
- `artifacts/`: 临时产物、测试产物或发布中间产物目录。
- `dist/`: 发布产物目录，通常由构建流程生成。
- `coverage/`: 测试覆盖率报告目录，通常由测试流程生成。

说明：

- `build/`、`dist/`、`coverage/`、`artifacts/` 默认在 `.gitignore` 中忽略实际生成内容。
- 为了保留目录结构，这些目录下的 `README.md` 会被允许提交。
- 接入具体项目后，应根据真实构建和测试流程调整忽略规则。

## .github 目录

`.github/` 用于存放 GitHub 能识别的协作配置，以及对应说明文档。

主要内容：

- `.github/ISSUE_TEMPLATE/`: Issue 模板和 Issue 模板选择器配置。
- `.github/PULL_REQUEST_TEMPLATE/`: Pull Request 描述模板。
- `.github/workflows/ci.yml`: 轻量 GitHub Actions CI，只检查根目录 `README.md` 是否存在。
- `.github/CODEOWNERS`: 代码负责人配置，接入真实仓库后需要替换 `OWNER` 占位符。
- `.github/dependabot.yml`: Dependabot 配置，当前只启用 GitHub Actions 依赖更新。
- `.github/CONTRIBUTING.md`: GitHub 识别的贡献指南入口。
- `.github/SECURITY.md`: GitHub 识别的安全策略入口。
- `.github/GITHUB.md`: `.github` 目录说明入口，提供中英文切换。

多语言说明：

- `.github/README.zh-CN.md` / `.github/README.en.md`
- `.github/CONTRIBUTING.zh-CN.md` / `.github/CONTRIBUTING.en.md`
- `.github/SECURITY.zh-CN.md` / `.github/SECURITY.en.md`

使用方式：

1. 保留需要的 GitHub 功能文件。
2. 替换 `CODEOWNERS`、`ISSUE_TEMPLATE/config.yml` 中的 `OWNER/REPOSITORY` 占位符。
3. 根据项目是否使用 Issues、PR、Actions、Dependabot 删除不需要的配置。
4. 阅读 `.github/GITHUB.md` 了解每个文件的 GitHub 生效规则。

## docs 目录

`docs/` 是工程规范正文区，用于说明团队如何做需求、设计、编码、测试、评审、发布、安全和 AI 协作。

文件用途：

- `docs/00-overview.md`: 工程规范总览、Ready/Done 标准和仓库整洁原则。
- `docs/01-requirements.md`: 需求文档结构、验收标准、需求变更和边界场景。
- `docs/02-architecture.md`: 架构设计检查项、ADR 使用场景、接口和数据设计原则。
- `docs/03-coding-standard.md`: 命名、结构、注释、错误处理和配置管理约定。
- `docs/04-testing.md`: 测试分层、必须测试的内容、测试质量和发布验证。
- `docs/05-review.md`: PR 作者和评审者的检查清单、评审意见表达方式。
- `docs/06-release.md`: 版本、发布策略、回滚、发布后观察。
- `docs/07-security.md`: 密钥、输入校验、认证授权、数据保护和依赖安全。
- `docs/08-ai-collaboration.md`: AI 适用任务、使用边界、上下文提供和 AI 代码评审。
- `docs/adr/`: 存放具体架构决策记录。

使用方式：

1. 新项目先阅读 `docs/00-overview.md`，确认基本协作标准。
2. 按项目需要裁剪或调整各章节。
3. 遇到重要架构决策时，复制 `templates/process/adr.md` 到 `docs/adr/` 并填写。

## templates 目录

`templates/` 存放可复制到具体项目中使用的模板。它不直接被 GitHub 特殊识别，主要服务于项目初始化和日常协作。

### templates/process

流程和协作类 Markdown 模板。

- `templates/process/project-charter.md`: 项目章程。新项目启动时填写，用来明确目标、非目标、用户、技术基线、质量标准和风险。
- `templates/process/feature-spec.md`: 功能规格说明。做新功能前填写，用来明确背景、目标、用户流程、验收标准、数据接口、风险和验证方式。
- `templates/process/task-breakdown.md`: 任务拆解。用于把较大需求拆成可执行任务。
- `templates/process/adr.md`: 架构决策记录模板。用于记录重要技术取舍。
- `templates/process/release-checklist.md`: 发布检查清单。发布前确认范围、验证、风险、回滚和发布后观察。

使用方式：

1. 复制需要的模板到目标项目的 `docs/`、`docs/features/`、`docs/adr/` 或任务描述中。
2. 填写其中的 `TODO`。
3. 将完成后的文档随需求、PR 或发布记录一起保存。

### templates/gitignore

不同技术栈的 `.gitignore` 模板。

- `templates/gitignore/csharp.gitignore`: C# / .NET 解决方案。
- `templates/gitignore/python.gitignore`: Python 工程。
- `templates/gitignore/node.gitignore`: Node.js / JavaScript / TypeScript 工程。

使用方式：

1. 按项目技术栈选择对应文件。
2. 复制内容到目标项目根目录 `.gitignore`。
3. 如果已有 `.gitignore`，将内容合并并去掉重复项。

### templates/lint

lint 和格式化配置模板，采用两层结构。

通用层：

- `templates/lint/common/prettier/`: Prettier 基础配置和忽略规则。
- `templates/lint/common/markdownlint/`: Markdownlint 基础配置和忽略规则。

技术栈层：

- `templates/lint/node/`: JavaScript / TypeScript 基础 ESLint 配置。
- `templates/lint/python/`: Python Ruff 基础配置。
- `templates/lint/csharp/`: C# / .NET `.editorconfig` 基础配置。

使用方式：

1. 先复制 `templates/lint/common/` 下的通用配置。
2. 再按项目技术栈复制 `node/`、`python/` 或 `csharp/`。
3. 根据项目框架、运行时版本和团队规则调整。

## 推荐使用路径

新项目初始化：

1. 复制 `.editorconfig`、`.gitignore`、`.github/`、`docs/`、`templates/` 和需要的通用工程目录。
2. 填写 `templates/process/project-charter.md`。
3. 根据技术栈合并 `templates/gitignore/` 和 `templates/lint/`。
4. 替换 `.github/` 中的占位符。
5. 删除不适用的模板、规范和空目录。

新增功能：

1. 复制 `templates/process/feature-spec.md`。
2. 写清楚目标、非目标、验收标准和验证方式。
3. 开发完成后在 PR 中说明变更、验证和风险。

重要技术决策：

1. 先阅读 `docs/02-architecture.md`。
2. 复制 `templates/process/adr.md` 到 `docs/adr/`。
3. 记录背景、备选方案、决策和影响。

发布：

1. 复制 `templates/process/release-checklist.md`。
2. 发布前确认测试、迁移、监控、风险和回滚。
3. 发布后记录观察结果和已知问题。

## 基本原则

- 明确边界优先于堆叠功能。
- 小步交付优先于大批量改动。
- 可验证的行为优先于主观描述。
- 简单一致优先于局部炫技。
- 风险透明优先于事后补救。

## 推荐基线

- 每个项目应有项目章程、运行说明、测试说明和发布清单。
- 每个重要需求应有验收标准。
- 每个跨模块或难以回滚的技术决策应有 ADR。
- 每个 PR 应说明变更范围、验证方式和风险。
- 每次发布应留下版本记录、回滚方式和已知问题。
