# Python lint 模板

本目录提供 Python 项目的基础 lint 配置。

## 文件

- `ruff.toml`: Ruff lint 和 format 基础配置。

## 使用方式

复制到目标项目根目录后，根据项目依赖管理方式安装 Ruff：

```text
pip install ruff
```

或加入项目依赖管理工具，例如 Poetry、uv、PDM。

## 注意

`target-version` 当前为 `py311`，接入具体项目时应根据实际 Python 版本调整。
