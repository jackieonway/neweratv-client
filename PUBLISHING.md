# 发布仓维护

[安装说明](README.md) · [正式版本](https://github.com/jackieonway/neweratv-client/releases) · [源码仓发布流程](https://github.com/jackieonway/neweratv-client-src/blob/main/docs/RELEASING.md)

## 发布前

本仓维护面向用户的安装说明、版本标签和 GitHub Release。检查 `main` 中的平台、架构、签名与升级说明是否适用于待发布版本。更新日志由[源码仓](https://github.com/jackieonway/neweratv-client-src/blob/main/RELEASE_NOTES.md)维护，正文由流水线按版本提取。

仅在获得发布授权后，从源码仓已验证的 `main` 提交推送新的 `vX.Y.Z` 标签。源码仓的 GitHub Actions 负责构建、签名和上传。本仓的同名标签由发布流程创建，指向安装说明所在的提交。

## 核对发布结果

1. 确认 Release 标题与标签一致，正文链接到对应的源码标签和安装说明。
2. 核对 9 个上传文件。应有 4 个 Android APK、Windows ZIP、Linux tar.gz、macOS ZIP、iOS 未签名 IPA 和 `SHA256SUMS`。GitHub 自动生成的源码压缩包另计。
3. 通过公开下载链接核对文件名和摘要，按[安装说明](README.md#安装)验证安装、启动和升级。记录未覆盖的平台。
4. 上传失败时先检查同版本草稿与已上传文件，再按源码仓的恢复流程处理。保留既有版本和标签，修改代码后使用新版本号。
