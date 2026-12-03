# HNC FeedTune（华中数控几何进给优化程序）官方发布页

本仓库仅用于发布客户端便携安装包，客户可直接免登录下载使用。

## 快速下载最新版

- 👉 **[点击前往最新版下载页 (Releases/latest)](https://github.com/pengyi-code/HNC.FeedTune-Release/releases/latest)**
- 📦 **v1.1.0 免安装便携版直链**：[HNC.FeedTune_v1.1.0_win-x64.zip](https://github.com/pengyi-code/HNC.FeedTune-Release/releases/download/v1.1.0/HNC.FeedTune_v1.1.0_win-x64.zip)

## 运行环境要求

- **操作系统**：Windows 10 / Windows 11（64 位 `win-x64`，已兼容未完整支持 CET 的旧版 Windows 10）
- **运行库**：已自包含打包 `.NET 10` 运行时，**无需额外安装任何运行环境**
- **CAM 集成**：读取 NX `.prt` 刀路与执行 NX 后处理需本机安装可用的 Siemens NX（程序自动检测 `run_journal.exe`）

## 安装与使用步骤

1. 下载 `.zip` 压缩包并**完整解压**到任意非系统盘目录（如 `D:\Tools\HNC.FeedTune`）。
2. 双击运行 `HNC.FeedTune.exe` 即可启动使用。
3. 打开含已生成 CAM 刀路的 NX `.prt` 图档，选择型腔铣或平面铣工序，核对自动读取的毛坯与进给上下限后点击 **【计算进给】** 或 **【连续优化全部】**，确认刀路热力图与切削量图表后点击 **【后处理优化】** 输出 NC 程序。

## 版本校验信息（v1.1.0）

- **文件名**：`HNC.FeedTune_v1.1.0_win-x64.zip`
- **文件大小**：60.36 MB（63,290,106 字节）
- **SHA-256**：`4F0070A08A698FCB0109AECA76CAC7FC151ACC37F10009428F331DC9540D6600`