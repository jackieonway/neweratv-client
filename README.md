# NewEraTV 客户端

NewEraTV 支持影视点播、电视直播、收藏和跨设备续看。使用前请准备自己的站点地址和账号。

[下载版本](https://github.com/jackieonway/neweratv-client/releases) · [源码](https://github.com/jackieonway/neweratv-client-src) · [更新日志](https://github.com/jackieonway/neweratv-client-src/blob/main/RELEASE_NOTES.md)

## 安装

| 平台 | 安装说明 |
| --- | --- |
| Android 手机、平板和电视 | 64 位 ARM 选 arm64-v8a，32 位 ARM 选 armeabi-v7a，64 位 x86 选 x86_64。不确定时选 universal。升级请沿用同一架构。 |
| Windows x64 | 解压完整 ZIP，运行 `neweratv.exe`。保留同目录的 DLL 与 data。 |
| Linux x64 | 解压 tar.gz 后运行 `./NewEraTV/neweratv`，依赖见[开发与构建](https://github.com/jackieonway/neweratv-client-src/blob/main/docs/DEV_SETUP.md)。 |
| macOS | 解压 ZIP 获取 NewEraTV.app，未做 Developer ID 公证，安装需满足系统签名与安全要求。 |
| iOS | 站外分发的 IPA 未签名，需要使用适用于设备的证书和描述文件重新签名后安装。 |

Android 包名为 `com.github.jackieonway.neweratv`。内部调试版与正式版签名不同，换装前请先备份本地数据。每个版本附带 `SHA256SUMS`，请核对下载文件的 SHA-256 摘要。

在「我的」填写站点根地址和账号。电视端可在同一可信局域网中选择「手机扫码登录」。

[维护者发布说明](PUBLISHING.md)
