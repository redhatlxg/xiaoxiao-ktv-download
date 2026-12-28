# 晓晓呀 KTV 下载中心

这是 **晓晓呀 KTV** 的公开下载仓库，仅用于分发已经构建、签名并验证的安装包与版本信息。

- 源代码仓库保持私有。
- 正式 APK 通过 GitHub Releases 发布。
- 应用内更新程序读取本仓库根目录的 `latest.json`。
- 每个正式版本同时提供 APK 与 SHA-256 校验文件。

## 当前状态

最新正式版本（**最终版**）：**v1.9.53（versionCode 134）**，发布页：<https://github.com/redhatlxg/xiaoxiao-ktv-download/releases/tag/v1.9.53>。

- 安装包：`xiaoxiao-ktv-release.apk`（247,737,523 字节，约 236 MB）
- SHA-256：`8f2481404e356b305ab506d31b207e7f48e38d1248d3ad60cbca2fc9598beaa6`（同时见 `SHA256SUMS.txt` 与 `latest.json`）
- 应用内「检查更新」会读取根目录 `latest.json`，自动并发使用直连、jsDelivr 与加速镜像检查并多连接下载。

国内用户快速下载（镜像加速）：
- <https://gh-proxy.com/https://github.com/redhatlxg/xiaoxiao-ktv-download/releases/download/v1.9.53/xiaoxiao-ktv-release.apk>
- <https://ghproxy.net/https://github.com/redhatlxg/xiaoxiao-ktv-download/releases/download/v1.9.53/xiaoxiao-ktv-release.apk>
- 直连：<https://github.com/redhatlxg/xiaoxiao-ktv-download/releases/download/v1.9.53/xiaoxiao-ktv-release.apk>

v1.9.53 主要更新：内置曲库 70 万首 MV（700,452 首）；默认遮挡 MV 四角平台台标/电视台标/广告与版权水印；歌星头像与排序重建；7 个榜单封面；酷狗/咪咕/网易云/B 站多源 MV 与 HLS 下载；源接口自动检测换源与防封限速。

- 下载 `xiaoxiao-ktv-release.apk`，安装前请核对 SHA-256（见 `SHA256SUMS.txt` 与 `latest.json`）。
- 本仓库仅分发电视端安装包，**不包含**源代码、注册机及授权工具、构建脚本或签名密钥。完整源代码与文档保存在维护者的私有仓库（仅维护者可见）。
- 旧版本发布与标签已清理，仅保留当前最终正式版。

## 安装与安全

安装前请确认版本说明与 SHA-256 校验值。与 v1.9.30 / v1.9.31 / v1.9.33 / v1.9.35 / v1.9.39 / v1.9.44 / v1.9.45 / v1.9.46 / v1.9.47 使用相同签名证书，可直接覆盖升级；v1.9.29 及更早版本证书不同，需先卸载旧版再安装。软件许可不自动包含歌曲、MV、伴奏、歌词或曲库内容的版权授权。
