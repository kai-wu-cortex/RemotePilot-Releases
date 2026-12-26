# RemotePilot — 用 Apple TV 遥控器或 iPhone 控制 Mac

[![Stable Release](https://img.shields.io/github/v/release/kai-wu-cortex/RemotePilot-Releases?label=Stable%20稳定版)](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/latest)
[![Nightly Preview](https://img.shields.io/badge/Nightly-1.1.8--nightly.5-blue)](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/tag/v1.1.8-nightly.5)
![Platform](https://img.shields.io/badge/platform-macOS-000000?logo=apple)
![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-M1%20to%20M4-111111)
![License](https://img.shields.io/badge/license-Proprietary-red)

**RemotePilot** 把 Apple TV 遥控器 / Siri Remote（A1962、A2540、A2854）变成 Mac 的无线触控板、按键映射控制器和语音输入设备；配套 iPhone 客户端还能提供虚拟遥控器、触控板、Launcher 和游戏键盘。它适用于网页与文档浏览、演示、媒体控制、辅助输入，以及 Codex 等 AI 编程与 Vibe Coding 工作流。

RemotePilot turns an Apple TV Siri Remote or iPhone into a trackpad, customizable shortcut controller, voice-input device, app launcher, and game keyboard for Mac.

> 本仓库是 RemotePilot 的官方 **macOS 二进制发布与 OTA 更新仓库**，提供安装包、版本说明和 Sparkle 更新文件，不包含产品源代码，也不提供 iOS 安装包。

## 下载与版本

| 通道 | 当前版本 | 下载与说明 |
| --- | --- | --- |
| Stable 稳定版 | **1.1.7** | [官网静态下载](https://remotepilot.site/download/RemotePilot-Apple-Silicon-v1.1.7.dmg) · [GitHub DMG](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/latest/download/RemotePilot.dmg) · [更新说明](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/tag/v1.1.7) |
| Nightly 预览版 | **1.1.8-nightly.5** | [下载预览版 RemotePilot.dmg](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/download/v1.1.8-nightly.5/RemotePilot.dmg) · [查看更新内容](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/tag/v1.1.8-nightly.5) |

日常使用建议下载 **Stable**。想试用小米或 Google 遥控器的用户可选择 **Nightly**。预览版可能遇到连接或兼容性问题，安装前请先查看对应的更新说明。

官网列出的支持范围为 **Apple M1 至 M4 芯片、macOS 13 或更高版本**。v1.1.7 安装包声明的最低系统为 macOS 12.0，选购前请核对[芯片与系统说明](https://remotepilot.site/blog/remotepilot-mac-compatibility)。

## 按遥控器型号选版本

- **Apple TV Siri Remote**（A1962、A2540、A2854）可用稳定版。A1962 的 [Pro 实验性陀螺仪空鼠](https://remotepilot.site/features/a1962-air-mouse)需要手动开启并校准。第四代 A3592 尚未验证。
- **小米蓝牙遥控器 2**（RC001）从 [v1.1.8-nightly.1](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/tag/v1.1.8-nightly.1) 起提供按键映射和语音输入预览。仅有部分 macOS 27.0 测试记录。2 Pro（RC003）不在适配范围。
- **Google Chromecast Voice Remote**（G9N9N）从 v1.1.8-nightly.5 起提供实验配置，目前尚无真机测试记录。若已有这款遥控器，可按[测试指南](https://remotepilot.site/devices/chromecast-voice-remote)分别检查按键和麦克风。

Use Stable for Siri Remote A1962, A2540 or A2854. Nightly adds Xiaomi Remote 2 (RC001) preview support and an experimental Google Chromecast Voice Remote (G9N9N) profile. The Google profile has not yet been tested on physical hardware.

[按型号查功能与版本](https://remotepilot.site/tools/mac-remote-compatibility) · [Mac remote compatibility checker](https://remotepilot.site/en/tools/mac-remote-compatibility)

## Mac 端主要功能

- **Siri Remote 触控板**：用遥控器触控面移动 Mac 指针，执行点击、拖动与滚动；支持 A1962、A2540、A2854 的设备差异设置。
- **按键映射与快捷键**：把实体按键映射为键盘组合键、App 专属操作、系统与媒体控制，也可配置长按、双击和按住/松开行为。
- **外圈三模式**　A2540 和 A2854 可通过触控环滚动、切换应用或移动文字光标。菜单栏显示当前模式，也可设置全局切换快捷键。
- **虚拟九宫格键盘**：使用遥控器触控面输入字母、数字和标点，在不拿起实体键盘时完成短文本输入。
- **语音输入与转写**：使用 Mac 或遥控器麦克风语音输入；RemotePilot 识别时显示实时转写胶囊，结束后尝试将结果送回原输入框。
- **Typeless 与第三方输入法工作流**：将遥控器按键用于语音口述、提问、翻译或已安装输入法的快捷操作。实际可用性取决于 macOS 权限和输入法设置。
- **状态与配置**：菜单栏查看遥控器连接、电量和当前模式；按应用保存映射，并可手动导入、导出配置。应用内更新安装前会自动备份当前映射。

## 配套 iPhone 客户端能做什么

iPhone 客户端与 Mac 端 RemotePilot 配对后，可作为另一种输入设备使用；**本仓库的 DMG 仅安装 Mac 端，不包含 iPhone App**。

- **虚拟遥控器与触控板**：从 iPhone 发送遥控按键的按下/松开、指针移动、点击、拖动和连续滚动。
- **iPhone 麦克风语音输入**：按住说话，将音频传给 Mac 识别，并在手机上查看实时状态、音量波形和转写文字。
- **Launcher 与自定义 Deck**：查看从 Mac 同步的应用图标和运行状态，快速打开应用；将应用、常用操作和自定义快捷键编排成个人控制面板。
- **游戏键盘**：横屏使用可编辑的按键、摇杆和滑杆布局，将游戏或创作软件所需的键盘操作发送给 Mac。
- **Mac 控制栏**：从手机触发亮度、音量、媒体播放、Escape、调度中心等系统动作；另可通过兼容版本的客户端使用 Wi-Fi Touch Bar 镜像；实际可用性取决于 Mac 环境与客户端版本。
- **配对与连接**：首次连接需在两端确认配对码；触控与按键通过低延迟蓝牙通道传输，语音可通过加密 Wi-Fi 传输并在网络异常时回退蓝牙。

## 稳定版 1.1.7

2026 年 11 月 26 日发布。正式版汇集了 1.1.5 以来的 Helper 连接恢复与兼容修复、第三方语音输入法快捷键引导及自动映射、A1962 实验性陀螺仪空鼠、外圈一键切换提示、一键唤醒解锁、睡眠保护及连接提示开关，并改进设备识别、按键触发与更新检查。首次启动以动态演示介绍完整升级，也可从应用菜单重新打开。[阅读完整 1.1.7 更新说明](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/tag/v1.1.7)。

iPhone Touch Bar 镜像与语音连接改进需要配套客户端支持；本次只发布 Mac 安装包，iPhone 客户端需单独更新。Touch Bar 实测帧率约 41–48 FPS，不承诺固定 60 FPS；小米 RC001 开发分支未纳入本次正式版。

1.1.7 沿用此前的 Apple Development 签名方式，尚未公证；首次打开时 macOS 可能要求在“系统设置 → 隐私与安全性”中手动允许运行。一键解锁适用于正常锁屏，不适用于 FileVault 开机解锁。

## 预览版 1.1.8-nightly.5

2026 年 12 月 20 日发布。本版新增 Google G9N9N 实验配置，保留小米 RC001 的独立配置，改进 Helper 后台注册、断线恢复和连接诊断。全键盘新增方向键导航、确认和退出操作。与配套 iPhone 客户端的语音和触控连接也有改进。

本次仅提供 Mac 安装包，采用 Apple Development 签名，尚未公证。稳定版下载入口保持不变。[阅读中英文预览版更新说明](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/tag/v1.1.8-nightly.5)

## 快速开始

1. 按需要下载 [Stable 稳定版](https://remotepilot.site/download/RemotePilot-Apple-Silicon-v1.1.7.dmg) 或 [Nightly 预览版](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases/download/v1.1.8-nightly.5/RemotePilot.dmg)。
2. 打开 DMG，将 RemotePilot 拖入“应用程序”文件夹。
3. 按设备指南在 macOS 蓝牙设置中配对遥控器，再到 RemotePilot 中选择对应型号。
4. 按应用指引授予辅助功能、输入监控、蓝牙及所需的麦克风权限，然后配置触控与按键映射。
5. 如使用配套 iPhone 客户端，在两端核对配对码后连接同一台 Mac。

实际功能可能因遥控器硬件、macOS 版本、输入法、音频输出设备和系统权限而异。

## 自动更新与下载安全

RemotePilot 使用 Sparkle 验证签名并安装更新。Stable 通道读取本仓库的 `releases/latest`；在 Mac App 中选择“预览版 Nightly”后，更新器会查找本仓库最新的 Nightly 预发布版本。请只从[官网](https://remotepilot.site)或本仓库下载发行版本。

## 官方链接

- [RemotePilot 官网](https://remotepilot.site)
- [使用指南](https://remotepilot.site/guide)
- [Stable 与 Nightly 版本列表](https://github.com/kai-wu-cortex/RemotePilot-Releases/releases)

## 关注我

关注 **小吴折腾 AI**，获取 Apple TV 遥控器连接教程、RemotePilot 使用技巧和 Vibe Coding 实践。小红书号：`63576874406`。

<p align="center">
  <img src="assets/xiaohongshu-qr.jpg" width="320" alt="小吴折腾 AI 的小红书二维码，分享 RemotePilot、Siri Remote 控制 Mac 和 Vibe Coding 教程">
</p>

关注我的 X ：[@KYLEWUAi](https://x.com/kylewuai?s=11). 
关注Telegram：https://t.me/+jyArFZVO1Rg1ZTU1

## 软件许可

RemotePilot 是**非开源的专有软件（Proprietary Software）**。本仓库公开可见不代表软件以开源方式授权，也不授予复制、修改、反向工程、再分发或商业转售权利。详细条款请阅读 [LICENSE](LICENSE)。

Copyright © 2026 RemotePilot. All rights reserved.
