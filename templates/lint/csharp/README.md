# C# lint 模板

本目录提供 C# / .NET 项目的基础格式和分析配置。

## 文件

- `.editorconfig`: .NET analyzers 和 C# 格式基础配置。

## 使用方式

复制到目标解决方案根目录。Visual Studio、Rider 和 `dotnet format` 都可以读取其中的部分规则。

常用检查命令：

```text
dotnet format
dotnet build
```

## 注意

如果项目使用 StyleCop、Roslyn analyzers 或自定义 ruleset，可以在此基础上继续扩展。
