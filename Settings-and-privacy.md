# 设置与隐私 / Settings and privacy

[简体中文](#简体中文) · [English](#english) · [首页 / Home](Home)

## 简体中文

### 基础设置

主页直接提供语言、主题、图标、截图快捷键和开机自启，不需要进入单独的设置页面。

| 设置 | 默认行为 | 可选项 |
| --- | --- | --- |
| 语言 | 启动时按系统首选语言匹配，无匹配时使用英文 | 跟随系统、简体中文、English |
| 主题 | 跟随系统 | 跟随系统、浅色、深色 |
| 图标 | 跟随主题 | 跟随主题、极简线条、深色金属 |
| 开机自启 | 关闭 | 按需开启，登录后后台启动 |

手动选择语言立即生效。图标跟随主题时，浅色使用极简线条，深色使用深色金属。macOS 的 Dock 图标可在运行时更新；Finder／启动台使用应用包图标，本地更新安装会应用保存的图标选择。

自启只注册当前用户的入口，不会在登录时自动截图或弹出主页。关闭自启时只移除本应用入口。

### 截图如何保存

截图只在用户发起时发生。图片和贴图名称保存在内存中，不上传、不写入截图历史。关闭图片或退出应用后释放相应数据。系统剪贴板由系统管理，关闭贴图不会清除其中的图片。

部分 Linux 截图后端会生成临时文件，应用读取后清理。网页演示只在模拟桌面内运行，不读取真实屏幕，也不注册系统快捷键或真实登录项。

### 偏好设置位置

| 系统 | 文件 |
| --- | --- |
| macOS | `~/Library/Application Support/Snip2Pin/preferences.toml` |
| Windows | `%APPDATA%\Snip2Pin\preferences.toml` |
| Linux | `$XDG_CONFIG_HOME/Snip2Pin/preferences.toml`，默认 `~/.config/Snip2Pin/preferences.toml` |

这些文件用于偏好设置，不包含贴图原图、名称或列表顺序。遇到问题时，可先在主页调整设置；反馈问题无需上传整个配置目录。

## English

### Preferences

Home provides language, theme, icon, capture shortcut and login startup directly.

| Setting | Default | Choices |
| --- | --- | --- |
| Language | Match the system's preferred languages at launch; fall back to English | System, Simplified Chinese, English |
| Theme | Follow the system | System, Light, Dark |
| Icon | Follow the theme | Theme, Line, Metal |
| Login startup | Off | Opt in to background startup after login |

Manual language changes apply immediately. Theme-following icons use Line for light mode and Metal for dark mode. On macOS, the Dock icon can update at runtime; Finder/Launchpad use the bundle icon, with local update installs applying the saved choice.

Startup registration is per user. It does not capture the screen or open Home at login. Disabling it removes only the app's entry.

### Image data

Capture happens only on request. Images and pin names stay in memory, without uploads or capture history. Closing a pin or quitting releases the corresponding data. The OS manages the clipboard; closing a pin does not clear its copied image.

Some Linux capture backends create temporary files, removed after reading. The web demo only uses its simulated desktop and does not read your screen, register global shortcuts or create login entries.

### Preferences file

| System | File |
| --- | --- |
| macOS | `~/Library/Application Support/Snip2Pin/preferences.toml` |
| Windows | `%APPDATA%\Snip2Pin\preferences.toml` |
| Linux | `$XDG_CONFIG_HOME/Snip2Pin/preferences.toml`, defaulting to `~/.config/Snip2Pin/preferences.toml` |

Preferences do not contain pin images, names or list order. Adjust settings on Home first; reporting a problem does not require uploading the entire configuration directory.
