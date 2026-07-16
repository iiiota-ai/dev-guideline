# Node lint 模板

本目录提供 JavaScript / TypeScript 项目的基础 lint 配置。

## 文件

- `eslint.config.js`: ESLint flat config 基础模板。

## 使用方式

复制到目标项目根目录后，根据项目类型安装依赖：

```text
npm install --save-dev eslint
```

如果是 TypeScript、React、Vue、Next.js 等项目，应继续补充对应 parser、plugin 和 framework config。

## 注意

该模板只覆盖基础 JavaScript 规则，不预设具体框架。
