# Erii 远程 · 路线 A（WebRTC 极速控屏版）

> **彻底抛弃微软 RDP**：单 App 一体化，内置 **EasyTier 加密组网** + **WebRTC 硬件加速桌面串流** + **Win32 低延迟键鼠注入**，Windows + Android 全端无需安装微软远程桌面、无需 Windows 密码、支持 Windows 家庭版！

## 核心特性
- **彻底免微软 RDP**：
  - 被控端通过 Chromium 内置 WebRTC 硬件编码器按需捕获桌面（空闲时 0% CPU 占用）；
  - 控制端（Windows 窗口 & Android App 内）直接 `<video>` 硬件解码渲染，内置网易 UU 远程风格悬浮工具栏（1080p/2K 30/60fps 切换、全屏、一键隐私息屏、断开）。
- **低延迟键鼠透传**：WebRTC DataChannel 直连持久化 Win32 `SendInput` 代理，支持鼠标移动、左右中键点击拖拽、滚轮、全键盘按键（窗口化快捷键不冲突）。
- **安卓一体版 APK**：内置 EasyTier Android JNI 引擎与系统级 `VpnService`，手机端打开即可一键组网 + App 内直接触控操作电脑屏幕（单击左键、长按/右键按钮、拖拽移动、虚拟键盘）。
- **全套远程工具保留**：WOL 远程开机、关机/重启/锁屏/隐私息屏/静音、实时硬件监控、免 SSH 远程终端、TCP 端口映射、文件互传、剪贴板同步。

## 对比路线 B
如果你追求 **4K 120Hz 游戏级串流 + 动态虚拟显示器（SudoVDA）**，请查看姐妹仓库：[EriiRemote-Apollo](https://github.com/aysaka9/EriiRemote-Apollo)。
