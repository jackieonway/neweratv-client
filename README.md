# NewEraTV 客户端

NewEraTV 支持影视点播、电视直播、收藏和跨设备续看。请准备自己的站点地址和账号。

[下载最新正式版](https://github.com/jackieonway/neweratv-client/releases/latest) · [历史版本](https://github.com/jackieonway/neweratv-client/releases) · [更新日志](https://github.com/jackieonway/neweratv-client-src/blob/main/RELEASE_NOTES.md) · [源码与使用说明](https://github.com/jackieonway/neweratv-client-src)

## 客户端 v1.1.0 与站点版本

| 服务端 | 网页或原生客户端 | 播放进度、观看历史和收藏 |
| --- | --- | --- |
| v1.3.0 | 新版网页或客户端 v1.1.0 | 支持版本校验。两台设备同时改同一条时，先保存的操作生效，过期请求返回 HTTP 409。 |
| v1.3.0 | 未刷新的旧网页或客户端 v1.0.1 及更早版本 | 仍可读取，保存、删除和清空会因缺少版本返回 HTTP 428。本机显示的变化可能尚未同步。 |
| v1.2.4 及更早版本 | 客户端 v1.1.0 | 旧服务端不校验版本，其他设备仍可能覆盖进度或恢复已删除的记录。 |

升级前先让各设备联网，确认重要进度和收藏已在网页端可见。保留本地数据，避免卸载或清除缓存中的待同步记录。站点升级到 v1.3.0 后，刷新所有已打开的网页，将手机、电视和桌面客户端都升级到 v1.1.0。若要让登录设备列表显示原生客户端的平台，升级后需在该设备重新登录。

若提示其他设备已更新，请重新打开影片查看最新进度，再决定是否调整。若持续出现 HTTP 428，请先核对客户端版本，再联系站点管理员检查代理是否保留版本请求头。

## 安装

在所选版本的下载页展开 **Assets**，按文件名末尾的平台和架构选择安装包。Android 手机、平板和电视使用同一套 APK。

| 平台 | 文件名末尾 | 安装方法 |
| --- | --- | --- |
| Android 64 位 ARM | `android-arm64-v8a.apk` | 适用于支持 64 位 ARM 应用的手机、平板和电视。 |
| Android 32 位 ARM | `android-armeabi-v7a.apk` | 适用于只支持 32 位 ARM 应用的设备。 |
| Android x86_64 | `android-x86_64.apk` | 适用于 64 位 x86 Android 设备或模拟器。 |
| Android 通用包 | `android-universal.apk` | 首次安装时不确定上述架构，可选此包。 |
| Windows x64 | `windows-x64.zip` | 完整解压后运行 `neweratv.exe`，保留同目录的 DLL 和 `data`。 |
| Linux x64 | `linux-x64.tar.gz` | 解压后在桌面会话中运行 `./NewEraTV/neweratv`。[运行依赖](https://github.com/jackieonway/neweratv-client-src/blob/main/docs/DEV_SETUP.md#linux-x64) |
| macOS 12 及以上 | `macos.zip` | 解压得到 `NewEraTV.app`。应用未做 Developer ID 公证，安装需满足系统签名与安全要求。 |
| iOS 15 及以上 | `ios-unsigned.ipa` | 站外分发的 IPA 未签名，安装前需用适用于设备的证书和描述文件签名。 |

## 校验与升级

- 下载同一版本的 `SHA256SUMS`，找到与安装包文件名对应的一行。Windows 用 `Get-FileHash -Algorithm SHA256 文件名`，Linux 用 `sha256sum 文件名`，macOS 用 `shasum -a 256 文件名`。摘要不一致时停止安装。
- Android 包名为 `com.github.jackieonway.neweratv`。升级请沿用原架构、包类型和签名。通用包与分架构包的版本码不同，换包可能无法覆盖升级。调试版与正式版签名不同，换装前请备份需要保留的数据。
- Windows 和 Linux 请先退出程序，将新版完整解压到新目录，避免混用不同版本的运行库。

## 首次使用

在「我的」输入站点根地址，例如 `https://tv.example.com`，连接后登录。电视端可选择「手机扫码登录」，用同一可信局域网内的手机扫码填写站点地址和账号信息。

进入「设置 → 关于 NewEraTV」查看已安装的客户端版本。每个版本的变化见对应下载页的更新说明。

[维护者发布说明](PUBLISHING.md)
