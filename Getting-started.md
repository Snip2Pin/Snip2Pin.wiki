# 快速开始 / Getting started

[简体中文](#简体中文) · [English](#english) · [首页 / Home](Home)

## 简体中文

### 安装

首个公开版本尚未发布。以下为准备中的发行格式，安装包上线后会出现在 [GitHub Releases](https://github.com/Snip2Pin/Snip2Pin/releases)。现在可先试用[网页演示](https://snip2pin.github.io/Snip2Pin/)，或按[贡献指南](https://github.com/Snip2Pin/Snip2Pin/blob/main/CONTRIBUTING.md#local-builds)从源码构建。

| 系统 | 选择安装包 | 安装方式 |
| --- | --- | --- |
| macOS 13+，Apple silicon | `aarch64-apple-darwin` DMG | 打开后将 Snip2Pin 拖入 Applications |
| macOS 13+，Intel | `x86_64-apple-darwin` DMG | 同上 |
| Windows 10/11，x64 | `x86_64-pc-windows-msvc` Setup.exe 或 ZIP | 运行安装程序，或完整解压 ZIP 后运行 `snip2pin.exe` |
| Linux，x64 | `x86_64-unknown-linux-gnu` tar.gz 或 .deb | 解压后运行 `./snip2pin`；Ubuntu 24.04 可安装 .deb |

Linux 包基于 Ubuntu 24.04 / glibc 2.39，不保证旧发行版兼容。Arch Linux 的 AUR 配方尚未发布。

文件名中的 `-unverified` 表示 macOS 包未经 Apple 公证、Windows 包未签名。系统可能拦截打开，请按系统提供的方式确认，参阅[平台说明](Platforms-and-troubleshooting#简体中文)。

### 第一次截图

1. 打开 Snip2Pin，点击「截图并置顶」，或使用默认截图快捷键：macOS `Command+Shift+2`，Windows/Linux X11 `Ctrl+Shift+2`。
2. macOS 首次截图时，按应用提示授予屏幕录制权限。
3. 悬停到目标窗口后单击，或直接拖动框选区域。未识别到窗口时默认选中整屏。按 `Esc` 取消。
4. 完成后图片自动复制到剪贴板，并在截图位置置顶。拖动图片移动，拖动边缘缩放。

初始贴图保留原始显示尺寸；超过可用屏幕范围时才等比缩小。缩放只影响显示，复制始终使用原始截图。

### 离开与退出

关闭主页后，贴图和菜单栏／托盘入口仍保留。需要结束应用时，从菜单选择退出；有锁定贴图时会先询问。没有可用托盘后端时，关闭主页会进入退出流程。

贴图仅保存在当前会话中，退出后不会恢复。更多操作见[贴图指南](Capture-and-pins#简体中文)。

## English

### Install

The first public release is not available yet. Planned packages will appear on [GitHub Releases](https://github.com/Snip2Pin/Snip2Pin/releases). For now, try the [web demo](https://snip2pin.github.io/Snip2Pin/) or follow [Contributing](https://github.com/Snip2Pin/Snip2Pin/blob/main/CONTRIBUTING.md#local-builds) to build from source.

| System | Package | Installation |
| --- | --- | --- |
| macOS 13+, Apple silicon | `aarch64-apple-darwin` DMG | Drag Snip2Pin into Applications |
| macOS 13+, Intel | `x86_64-apple-darwin` DMG | Same as above |
| Windows 10/11, x64 | `x86_64-pc-windows-msvc` Setup.exe or ZIP | Run the installer, or extract the entire ZIP and run `snip2pin.exe` |
| Linux, x64 | `x86_64-unknown-linux-gnu` tar.gz or .deb | Extract and run `./snip2pin`; use .deb on Ubuntu 24.04 |

Linux packages target Ubuntu 24.04 / glibc 2.39; older distributions are not guaranteed. No AUR package has been published yet.

Packages marked `-unverified` are not Apple-notarized on macOS or signed on Windows. The OS may block opening them; see [platform help](Platforms-and-troubleshooting#english).

### First capture

1. Open Snip2Pin and click **Capture & pin**, or use the default shortcut: `Command+Shift+2` on macOS, `Ctrl+Shift+2` on Windows/Linux X11.
2. On macOS, follow the screen-recording permission prompts on your first capture.
3. Hover over a window and click, or drag to select a region. If no window is detected, the whole display is selected. Press `Esc` to cancel.
4. The result is copied to the clipboard and pinned in place. Drag the image to move it and its edges to resize it.

Pins start at their original display size, with proportional reduction only when needed to fit the available screen area. Resizing affects the display, while copying always uses the original pixels.

### Hide or quit

Closing Home keeps pins and the menu bar/tray available. Choose Quit from the menu to end the session; locked pins require confirmation. Without a usable tray backend, closing Home enters the quit flow.

Pins last only for the current session and are not restored after quitting. Continue with [Capture and pins](Capture-and-pins#english).
