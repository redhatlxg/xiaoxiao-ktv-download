# 晓晓呀 KTV 下载中心

这是 **晓晓呀 KTV** 的公开下载仓库，仅用于分发已经构建、签名并验证的电视端安装包与版本信息。

- 源代码仓库保持私有。
- 正式 APK 通过 GitHub Releases 发布。
- 应用内更新程序读取本仓库根目录的 `latest.json`。
- 每个正式版本同时提供 APK 与 SHA-256 校验文件。

## 当前状态

最新正式版本（**最终版**）：**v1.9.70（versionCode 151）**，发布页：<https://github.com/redhatlxg/xiaoxiao-ktv-download/releases/tag/v1.9.70>。

- 安装包：`xiaoxiao-ktv-release.apk`（90,959,027 字节，约 87 MB）
- SHA-256：`ee859c4ec91759b92b29661955bb35ed0d47aaeb8a59cb2651799c4aaea00cf7`（同时见 `SHA256SUMS.txt` 与 `latest.json`）
- 应用内「检查更新」会读取根目录 `latest.json`，自动并发使用直连、jsDelivr 与加速镜像检查并多连接下载。

国内用户快速下载（镜像加速）：
- <https://gh-proxy.com/https://github.com/redhatlxg/xiaoxiao-ktv-download/releases/download/v1.9.70/xiaoxiao-ktv-release.apk>
- <https://ghproxy.net/https://github.com/redhatlxg/xiaoxiao-ktv-download/releases/download/v1.9.70/xiaoxiao-ktv-release.apk>
- 直连：<https://github.com/redhatlxg/xiaoxiao-ktv-download/releases/download/v1.9.70/xiaoxiao-ktv-release.apk>

v1.9.70 主要更新：完整移除局域网 NAS/网盘功能；智能消音伴奏（全曲库本机合成消音 WAV，整首生成完成后原子发布，主视频仅在伴奏就绪后静音，生成/加载失败或超时自动切回原唱，不再静音；响度对齐原曲、消除杂音）；专业调音台（原唱/伴唱、音调 -5..+5、人声/重低音预设）；KTV 大字歌词与在线歌词（5 行 KTV 滚动、KTV版 MV 自动避让）；智能画面自适应（只裁对称黑框、不拉伸、不裁底部字幕歌词）；手机旋转自动全屏与全屏返回保持；内置精选 MV 曲库 83,932 首，支持每 15 天自动更新。

- 下载 `xiaoxiao-ktv-release.apk`，安装前请核对 SHA-256（见 `SHA256SUMS.txt` 与 `latest.json`）。
- 本仓库仅分发电视端安装包，**不包含**源代码、注册机及授权工具、构建脚本或签名密钥；注册机不向用户提供。完整源代码与文档保存在维护者的私有仓库（仅维护者可见）。
- 旧版本发布与标签已清理，仅保留当前最终正式版。

## 安装与安全

安装前请确认版本说明与 SHA-256 校验值。与 v1.9.30 / v1.9.31 / v1.9.33 / v1.9.35 / v1.9.39 / v1.9.44 / v1.9.45 / v1.9.46 / v1.9.47 / v1.9.53 / v1.9.62 / v1.9.63 使用相同签名证书，可直接覆盖升级；v1.9.29 及更早版本证书不同，需先卸载旧版再安装。软件许可不自动包含歌曲、MV、伴奏、歌词或曲库内容的版权授权。
