# 发布仓维护

正式版本由[客户端源码仓](https://github.com/jackieonway/neweratv-client-src)的 GitHub Actions 发布。源码仓从已验证的 `main` 创建并推送 `vX.Y.Z` 标签后，自动构建所有平台、签名、校验并上传到本仓。合并代码和手动构建候选包均不会发版。

本仓保留安装说明、同名版本标签和 GitHub Release。首版发布前须先建立本仓的 `main`。每个正式版本应有 4 个 Android APK、Windows ZIP、Linux tar.gz、macOS ZIP、iOS 未签名 IPA 及 `SHA256SUMS`。完整配置见[发布流程](https://github.com/jackieonway/neweratv-client-src/blob/main/docs/RELEASING.md)。
