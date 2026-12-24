# 平台与常见问题 / Platforms and troubleshooting

[简体中文](#简体中文) · [English](#english) · [首页 / Home](Home)

## 简体中文

### macOS：权限与系统拦截

首次截图时，按应用提示打开系统的「屏幕与系统音频录制」或「屏幕录制」设置，允许 Snip2Pin。返回应用后使用继续或重新打开入口，具体以应用和系统提示为准。

`-unverified` 包未经 Apple 公证。如果系统阻止打开，参考 [Apple 的操作说明](https://support.apple.com/zh-cn/102445)，使用系统提供的确认方式。不要关闭 Gatekeeper 或清空权限数据库。更新未经公证的包后，可能需要重新授予截屏权限。

贴图移动遵循 macOS 的窗口边界，不能保证拖到菜单栏之外。鼠标拖动和显式缩放也可能遵循不同的系统约束。

### Windows：安装、便携版与启动

便携版需要先完整解压 ZIP，再运行 `snip2pin.exe`，同时保留许可证和第三方声明。安装版可以从系统设置卸载。

`-unverified` 文件没有发布者签名，Windows 或组织策略可能阻止运行。仅使用本项目提供的下载来源，并按系统与组织允许的方式处理，不需要关闭 SmartScreen。

应用需要支持 OpenGL 2.0 或更高版本的驱动。虚拟机的基础显示适配器或部分远程桌面环境可能不满足要求；安装虚拟机厂商的图形驱动，或换到满足要求的图形会话。包安装成功并不代表渲染环境已满足要求。

### Linux：桌面、字体与托盘

| 环境 | 需要注意 |
| --- | --- |
| X11 / XWayland | 有 X11 显示服务时优先使用 X11 窗口后端 |
| 纯 Wayland | 置顶、全局快捷键和绝对定位由合成器限制，不保证原位置顶；需要时使用合成器窗口规则或 X11 会话 |
| 截图 | 取决于桌面的截图服务／Portal 支持 |
| 托盘 | 需要兼容 StatusNotifier 的桌面支持 |
| 发行版 | 包基于 Ubuntu 24.04 / glibc 2.39，不保证旧发行版兼容 |
| 中文显示 | 需要系统 CJK 字体，例如 Noto CJK 或文泉驿微米黑 |

.deb 推荐安装文泉驿微米黑。tar.gz 用户应安装所在发行版对应的字体和运行库。Arch Linux 的 AUR 配方尚未发布。

### 找不到按钮或贴图

窄图会隐藏放不下的按钮，右键菜单和主页列表仍可操作。图片太小时，在主页列表选中，再用 `+` 放大或 `0` 恢复尺寸。锁定图应先解锁；菜单和[全局解锁快捷键](Shortcuts#简体中文)均保留入口。

### 反馈问题

在 [GitHub Issues](https://github.com/Idea2Crate/Snip2Pin/issues) 说明应用版本、系统与桌面环境、复现步骤，以及预期和实际结果。涉及多屏或缩放时，补充显示器相对位置和系统缩放倍率。附图请使用虚构内容，不上传密码、私密聊天、真实截图原图或整个配置目录。

## English

### macOS permissions and blocked opening

On the first capture, follow the app's prompts to enable Snip2Pin in Screen & System Audio Recording or Screen Recording. Return to the app and use its continue/reopen action as prompted.

`-unverified` packages are not Apple-notarized. If opening is blocked, follow [Apple's instructions](https://support.apple.com/en-us/102445) using the OS-provided confirmation. Do not disable Gatekeeper or clear the permission database. Updates may require screen-capture permission again.

macOS controls window movement boundaries, including the menu bar. Native dragging and explicit resizing may follow different system constraints.

### Windows installation, ZIP and startup

Extract the entire portable ZIP before running `snip2pin.exe`, keeping its license and third-party notices. Uninstall the installed edition through Windows Settings.

`-unverified` files have no publisher signature and may be blocked by Windows or organization policy. Use project-provided downloads and follow the system's allowed process without disabling SmartScreen.

A driver supporting OpenGL 2.0 or newer is required. Basic virtual display adapters and some remote desktop sessions may not provide it. Install the virtualization vendor's graphics driver or use a compatible graphics session. Successful installation alone does not verify rendering support.

### Linux desktops, fonts and tray

| Environment | Notes |
| --- | --- |
| X11 / XWayland | The app prefers the X11 window backend when available |
| Pure Wayland | Pinning, global shortcuts and absolute positioning depend on the compositor; use compositor rules or X11 when needed |
| Capture | Requires desktop screenshot/Portal support |
| Tray | Requires a StatusNotifier-compatible desktop host |
| Distribution | Packages target Ubuntu 24.04 / glibc 2.39; older systems are not guaranteed |
| Chinese UI | Needs a system CJK font, such as Noto CJK or WenQuanYi Micro Hei |

The .deb recommends WenQuanYi Micro Hei. For tar.gz, install your distribution's corresponding fonts and runtime libraries. No AUR package has been published yet.

### Missing controls or tiny pins

Narrow pins hide controls that do not fit; use the context menu or Home list. Select a tiny pin in Home and press `+` to enlarge or `0` to restore its size. Unlock locked pins first, using the menu or [global recovery shortcut](Shortcuts#english).

### Report a problem

Use [GitHub Issues](https://github.com/Idea2Crate/Snip2Pin/issues) with the app version, OS/desktop, reproduction steps, and expected versus actual results. For multi-monitor or scaling issues, include monitor arrangement and system scale settings. Use fictional examples; do not attach passwords, private conversations, private screen captures or entire configuration directories.
