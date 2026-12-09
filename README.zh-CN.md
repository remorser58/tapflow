# tapflow — 概览与入门

[English](https://github.com/remorser58/tapflow/blob/main/README.en.md) · [日本語](https://github.com/remorser58/tapflow/blob/main/README.ja.md) · [한국어](https://github.com/remorser58/tapflow/blob/main/README.ko.md) · [简体中文](https://github.com/remorser58/tapflow/blob/main/README.zh-CN.md)

tapflow 是自托管的移动 QA 工具，让团队通过浏览器访问自有 Mac 上运行的 iOS 模拟器与 Android 模拟器。

这是此分支的简要指南，并非原 README 的完整翻译。

本仓库是以下项目的公开分支: [jo-duchan/tapflow](https://github.com/jo-duchan/tapflow).

## 主要功能

- 通过浏览器面板共享正在运行的模拟器。
- 中继可部署在 Linux 或 macOS，设备代理运行在 macOS。
- 主要工作流是手动测试；流程运行器和 MCP 自动化被文档标为实验性功能。

## 开始使用

可用下面的命令安装上游发行包。在运行代理的 Mac 上按主 README 完成环境设置，启动本地模式，再通过 http://localhost:4000 创建首个管理员。

```sh
npm install -g tapflow
```

## 运行条件与范围

需要 Node.js 22+。iOS 代理需要 macOS、Xcode 和 iOS Simulator 运行时；Android 代理需要 macOS、Java、Android SDK 和 AVD。浏览器用户无需安装主机上的开发工具。这里共享的是模拟器，不是实体设备农场。

## 常见问题

### 中继和设备代理可以运行在同一主机上吗？

可以。文档中的 tapflow start 会在同一台 Mac 上启动中继和代理。分离部署使用 relay start 与 agent start。

### Docker 镜像会运行模拟器吗？

不会。文档中的镜像只包含中继。设备代理及模拟器环境仍运行在 Mac 上。

## 原始文档

- [README.md](https://github.com/remorser58/tapflow/blob/main/README.md)
- [docs/get-started/quick-start.md](https://github.com/remorser58/tapflow/blob/main/docs/get-started/quick-start.md)
- [docs/ko/get-started/quick-start.md](https://github.com/remorser58/tapflow/blob/main/docs/ko/get-started/quick-start.md)
- [docs/reference/security.md](https://github.com/remorser58/tapflow/blob/main/docs/reference/security.md)
- [LICENSE](https://github.com/remorser58/tapflow/blob/main/LICENSE)

参考源码版本: [67df6640f96b](https://github.com/remorser58/tapflow/commit/67df6640f96b7c0473b709a247ae4b105da75335).
