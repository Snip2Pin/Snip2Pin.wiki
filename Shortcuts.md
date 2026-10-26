# 快捷键 / Shortcuts

[简体中文](#简体中文) · [English](#english) · [首页 / Home](Home)

## 简体中文

### 全局快捷键

| 操作 | macOS | Windows / Linux X11 |
| --- | --- | --- |
| 截图，默认值可修改 | `Command+Shift+2` | `Ctrl+Shift+2` |
| 解锁全部贴图 | `Command+Option+Shift+L` | `Ctrl+Alt+Shift+L` |

纯 Wayland 下全局快捷键不能保证可用，菜单保留截图和解锁入口。

修改截图快捷键时，点击主页的快捷键控件，再按下完整组合。录入过程实时显示按键；只按修饰键不会提交或报错。重新录入当前组合也视为成功。取消或失败保留旧快捷键，解锁组合键不能被截图操作占用。

### 贴图获得焦点后

在主页列表中点选图片，或直接点击贴图，即可获得焦点。以下操作要求贴图未锁定，且没有正在编辑文字或打开菜单。

| 按键 | 效果 |
| --- | --- |
| 方向键 | 轻按微调；长按按系统重复节拍移动，步长逐渐增加 |
| `Shift`＋方向键 | 固定大步快速移动 |
| `+` 或 `=` | 等比放大 |
| `-` | 等比缩小 |
| `Shift`＋`=` / `-` | 更大幅度缩放 |
| `0` | 恢复原始显示尺寸 |
| `Esc` | 关闭当前贴图 |

`Esc` 在截图模式下用于取消截图。它不会关闭未获得焦点或已锁定的贴图。系统缩放和坐标单位会影响每次微调的实际视觉距离。

## English

### Global shortcuts

| Action | macOS | Windows / Linux X11 |
| --- | --- | --- |
| Capture, customizable default | `Command+Shift+2` | `Ctrl+Shift+2` |
| Unlock all pins | `Command+Option+Shift+L` | `Ctrl+Alt+Shift+L` |

Global shortcuts are not guaranteed on pure Wayland. Capture and Unlock all remain available from the menu.

To change Capture, click the shortcut control on Home and press the full combination. Keys appear as you press them; modifiers alone do not submit or report an error. Entering the current combination also succeeds. Cancellation or failure keeps the previous binding. The recovery combination is reserved.

### With a pin focused

Click its Home row or the pin itself to focus it. The actions below require an unlocked pin, with no text editing or open menu.

| Key | Action |
| --- | --- |
| Arrows | Fine movement on a tap; held keys use OS repeat with increasing steps |
| `Shift` + arrows | Fixed large movement steps |
| `+` or `=` | Proportional enlargement |
| `-` | Proportional reduction |
| `Shift` + `=` / `-` | Larger zoom changes |
| `0` | Restore original display size |
| `Esc` | Close the focused pin |

During capture, `Esc` cancels the capture instead. It does not close an unfocused or locked pin. Display scaling and native coordinate units affect the visible distance of a fine movement step.
