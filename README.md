# XScreen

在 Mac、iPhone、iPad、Android 或 Apple Vision Pro 上查看和控制自己的 Mac，可切换整个桌面和单个应用窗口。

## 最新下载（2026-12-29）

| 平台 | 下载与分发 | 系统要求 |
| --- | --- | --- |
| Mac | [Apple 芯片 / Intel 通用签名包](https://github.com/friendlove/xscreen/releases/download/v0.1.1-20261229/XScreen-Mac-0.1.1-20261229-universal-signed.zip) | macOS 13 及以上 |
| Android | [Release APK](https://github.com/friendlove/xscreen/releases/download/v0.1.1-20261229/XScreen-Android-0.1.1-20261229-arm64-release.apk) | Android 8.0 及以上，ARM64 |
| iPhone / iPad | [加入 TestFlight 测试](https://testflight.apple.com/join/RmXm9XqS) | iOS / iPadOS 18 及以上 |
| Apple Vision Pro | TestFlight 内部测试，见下方说明 | visionOS 2 及以上 |

[本次发布说明](https://github.com/friendlove/xscreen/releases/tag/v0.1.1-20261229) · [SHA-256 校验文件](https://github.com/friendlove/xscreen/releases/download/v0.1.1-20261229/SHA256SUMS.txt) · [查看所有版本](https://github.com/friendlove/xscreen/releases)

Mac 和 Android 为 2026-12-29 从当前源码构建的安装包；iOS 和 visionOS 使用各自现有的 TestFlight 分发版本。

## Apple 平台测试

- **iPhone / iPad**：先安装 [TestFlight](https://apps.apple.com/app/testflight/id899247664)，再打开上方邀请链接，在 TestFlight 中查看并安装 XScreen。
- **Apple Vision Pro**：当前通过“XScreen 内部测试”组分发。已受邀的账户可在 Vision Pro 的 TestFlight 中查看 XScreen；此处暂未提供公开加入链接。

## Mac 安装

解压下载的 ZIP，将 XScreenMac.app 放入“应用程序”文件夹。当前 Mac 测试包使用 Apple Development 签名，尚未完成 Developer ID 签名及 Apple 公证，部分 Mac 首次打开可能受到系统安全检查限制。

## 首次连接

1. 在 Mac 上打开 XScreen，按提示授予屏幕录制和辅助功能权限。
2. 将控制设备与 Mac 接入同一局域网，扫描 Mac 上的配对二维码。
3. 在 Mac 上核对设备名称并确认配对，然后选择桌面或应用窗口。

本仓库仅发布安装包和使用说明，暂不公开源代码。
