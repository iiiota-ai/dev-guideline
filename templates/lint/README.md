# Lint 配置模板

本目录提供可复制的 lint 和格式化配置模板。

## 结构

```text
templates/lint/
├── common/
│   ├── markdownlint/
│   └── prettier/
├── csharp/
├── node/
└── python/
```

## 使用方式

1. 先选择 `common/` 下的通用配置。
2. 再按项目技术栈选择 `node/`、`python/` 或 `csharp/`。
3. 将对应文件复制到目标项目根目录。
4. 根据项目框架、运行时版本和团队规则调整。

## 通用层

- `common/prettier/`: 适用于 Markdown、JSON、YAML、前端文件等格式化。
- `common/markdownlint/`: 适用于 Markdown 文档检查。

## 技术栈层

- `node/`: JavaScript / TypeScript 项目。
- `python/`: Python 项目。
- `csharp/`: C# / .NET 项目。

## 维护原则

- 通用层只放跨项目稳定规则。
- 技术栈层只放基础推荐配置，不绑定具体业务框架。
- 复制到具体项目后，应根据项目工具链调整。
