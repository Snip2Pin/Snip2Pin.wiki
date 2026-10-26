# Snip2Pin · 截图置顶

**截图，原位置顶。 / Snip a region. Pin it in place.**

把代码定义、数据报表或聊天里的待办留在眼前，继续手头的工作。Snip2Pin 是用 Rust 编写的轻量截图置顶工具，面向 macOS、Windows 和 Linux。

Keep a function definition, a report or a task from a chat in view while you work. Snip2Pin is a small Rust screenshot-pinning app for macOS, Windows and Linux.

[在线体验 / Try the demo](https://snip2pin.github.io/Snip2Pin/) · [源代码 / Source](https://github.com/Snip2Pin/Snip2Pin) · [版本与下载 / Releases](https://github.com/Snip2Pin/Snip2Pin/releases)

![钉住上周指标，对照本周报表 / Last week's metrics pinned beside this week's report](https://github.com/Snip2Pin/Snip2Pin/raw/refs/heads/main/assets/readme/data-comparison.webp)

*Rust/WASM 界面的实际截图，内容为虚构示例。网页演示使用模拟桌面，不读取真实屏幕。 / Actual Rust/WASM UI with fictional data. The demo uses a simulated desktop without reading your screen.*

## 使用指南 / User guide

| 想了解什么 | 简体中文 | English |
| --- | --- | --- |
| 安装与第一次截图 / Installation and first capture | [快速开始](Getting-started#简体中文) | [Getting started](Getting-started#english) |
| 移动、缩放、列表与锁定 / Pins, list and locking | [贴图操作](Capture-and-pins#简体中文) | [Capture and pins](Capture-and-pins#english) |
| 全局快捷键与键盘操作 / Global and focused shortcuts | [快捷键](Shortcuts#简体中文) | [Shortcuts](Shortcuts#english) |
| 语言、主题、自启与数据 / Preferences and data | [设置与隐私](Settings-and-privacy#简体中文) | [Settings and privacy](Settings-and-privacy#english) |
| 权限、小图、Linux 与启动问题 / Platform help | [平台与常见问题](Platforms-and-troubleshooting#简体中文) | [Platforms and troubleshooting](Platforms-and-troubleshooting#english) |
| 构建、贡献与发行 / Build, contribute and distribute | [开发入口](Development#简体中文) | [Development](Development#english) |

## 当前状态 / Project status

首个公开版本尚未发布，Releases 页面暂时没有公开安装包。Windows／Linux x64 的鼠标拖动与边角缩放仍有待完成交互验收；CI 通过不代表这些场景已经验收。本文档介绍当前功能与准备中的安装方式，实际下载以公开 Release 为准。

The first public release is not available yet. Mouse dragging and edge/corner resizing on Windows/Linux x64 still have pending interaction acceptance. Passing CI does not complete that acceptance. This guide covers current features and planned package installation; public Releases remain the source for downloads.

## 许可证 / License

项目采用 [MIT 许可证](https://github.com/Snip2Pin/Snip2Pin/blob/main/LICENSE)。安装包保留项目许可证与第三方声明；依赖、字体等资源沿用各自许可证。

The project is MIT-licensed. Packages include the project license and third-party notices; dependencies and fonts retain their own licenses.
