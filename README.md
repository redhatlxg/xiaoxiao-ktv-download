# 晓晓呀 KTV 下载中心

这是 **晓晓呀 KTV** 的公开下载仓库，仅用于分发已经构建、签名并验证的安装包与版本信息。

- 源代码仓库保持私有。
- 正式 APK 将通过 GitHub Releases 发布。
- 应用内更新程序读取本仓库根目录的 `latest.json`。
- 每个正式版本应同时提供 APK 与 SHA-256 校验文件。

## 当前状态

最新正式版本：**v1.9.33（versionCode 113）**，发布页：<https://github.com/redhatlxg/xiaoxiao-ktv-download/releases/tag/v1.9.33>。

- 下载 `xiaoxiao-ktv-release.apk`，SHA-256 见 `SHA256SUMS.txt` 与 `latest.json`。
- 应用内更新会读取根目录 `latest.json` 自动检查新版本。
- 本仓库仅分发电视端安装包，不包含源代码及授权工具。请勿从其他来源下载冒充本项目的安装包。

## 安装与安全

安装前请确认版本说明与 SHA-256 校验值。软件许可不自动包含歌曲、MV、伴奏、歌词或曲库内容的版权授权。
