# Vela for macOS — 官方发布与更新通道

本仓库为 **Vela for macOS** 的官方公开分发与自动更新通道，提供经 Apple Developer ID 签名与 Apple 公证（Notarized）的正式版安装包（`.dmg`）以及 Sparkle 自动更新索引（`appcast.xml`）。

## 关于 Vela

Vela 是一款面向 Apple 生态的原生规则型网络代理与流量诊断客户端，基于 Apple 原生 `NetworkExtension` 框架与 [mihomo](https://github.com/metacubex/mihomo) 内核构建，提供应用级精细分流、可视化规则编排、实时连接观测与 Velaer 智能规则助手。

- **仅提供客户端软件**：Vela 不内置、不提供、不推荐任何代理节点或订阅服务，用户需自行配置合规的网络服务。
- **平台支持**：macOS（Apple Silicon，M 系列芯片）。

## 下载与安装

1. 前往本仓库右侧 [**Releases**](https://github.com/yeyebang/Vela-Updates/releases) 页面，下载最新版本的 `Vela-x.x.x-xx.dmg`。
2. 双击打开 `.dmg`，将 **Vela** 拖入「应用程序（Applications）」文件夹。
3. 首次启动并开启隧道时，按系统提示前往 **系统设置 → 通用 → 登录项与扩展 → 网络扩展** 允许 **Vela Tunnel** 启用。

## 自动更新与完整性校验

- **Sparkle 自动更新**：安装后的 Vela 会通过本仓库的 `appcast.xml` 自动检查新版本，你也可以随时在应用菜单栏或「设置」中手动检查更新。
- **更新源地址**：`https://raw.githubusercontent.com/yeyebang/Vela-Updates/main/appcast.xml`
- **双重安全校验**：所有正式版 `.dmg` 均经过 Apple 官方公证并订书（Stapled），同时附带 Sparkle EdDSA 数字签名，客户端在安装更新前会自动校验文件完整性。

## 历史版本与问题反馈

- **版本回退**：[Releases](https://github.com/yeyebang/Vela-Updates/releases) 页面保留历代正式版本，如需回退可下载对应版本的 `.dmg` 覆盖安装。
- **反馈与建议**：使用过程中如遇到安装、更新或功能问题，欢迎在本仓库提交 [Issue](https://github.com/yeyebang/Vela-Updates/issues)，并尽量附上 macOS 版本号与 Vela 版本号（可在「关于 Vela」查看）。

## 开源许可与致谢

Vela 采用 **GNU General Public License v3.0（GPL-3.0）** 许可协议。感谢以下开源项目：

- [mihomo](https://github.com/metacubex/mihomo)（GPL-3.0）
- [Sparkle](https://github.com/sparkle-project/Sparkle)（MIT）
- [Lottie](https://github.com/airbnb/lottie-ios)（Apache-2.0）
