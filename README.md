# xxp-scoop-bucket

个人维护的 Scoop 软件桶（bucket）。

## 安装

```powershell
scoop bucket add xxp-scoop-bucket https://github.com/by520free/xxp-scoop-bucket
scoop install xxp-scoop-bucket/grclean
scoop install xxp-scoop-bucket/pulse
scoop install xxp-scoop-bucket/kiri
scoop install xxp-scoop-bucket/arke
scoop install xxp-scoop-bucket/openbar
```

## 包含的软件

| 名称 | 说明 | 主页 | 授权 |
| --- | --- | --- | --- |
| `grclean` | 轻量、安全、无广告的 Windows 清理与优化工具（仅 Windows x64） | https://github.com/graent/grclean | 自定义（禁止再分发） |
| `pulse` | 为 Windows 打造的现代文件管理器：多标签/多窗格、全盘索引与拼音搜索、空格快速预览（仅 Windows x64） | https://github.com/jimmgreen/pulse | Apache-2.0 |
| `kiri` | 轻量快速的容器运行时（Rust，兼容 Docker CLI/Compose，Windows 走 WSL2），Docker Desktop 替代品 | https://github.com/libracoder/kiri | Apache-2.0 |
| `arke` | 不卡顿的 Windows 文件管理器：Rust + GPUI、GPU 渲染、单文件便携版，带预览与搜索（支持 x64 / ARM64） | https://github.com/Koimsurai/Arke | AGPL-3.0-only |
| `openbar` | 开源免费的 TradingView 桌面替代品：Go + MyGo 原生（无 Electron），加密货币/期货/外汇/股票图表、Pine Script v5/v6、41 种布局、价格提醒与 K 线回放 | https://github.com/margbug01/OpenBar | MIT |

> 注意：grclean 的授权禁止再分发，本 bucket 的 manifest 仅**指向官方 GitHub Releases 链接**，不托管任何二进制文件。建议仅自用或先取得作者许可。pulse、kiri 为 Apache-2.0，arke 为 AGPL-3.0，openbar 为 MIT，均可自由再分发。

> 关于 pulse 的 PulseIndex 服务：Scoop 包以用户级方式静默安装，默认**不注册** PulseIndex 服务（注册 Windows 服务需管理员权限，会在静默安装时失败）。如需全盘索引搜索，可在 Pulse 设置中手动开启，届时按提示提权即可。

> 关于 kiri：需要 WSL2。Scoop 解包 MSI 后，`kiri` 命令和开始菜单快捷方式可用；但 kiri 首次运行会自行安装 WSL2 引擎、创建 `kiri` docker context、把 CLI 加入用户 PATH，并自带更新器。建议在 kiri 设置里关闭自动更新、改用 `scoop update kiri`；彻底卸载时先用 kiri 自带的 `kiri.ps1 -Uninstall -IfSetUp` 清理 WSL/注册表残留，再 `scoop uninstall kiri`。

## 维护说明

- **自动更新**：`.github/workflows/autoupdate.yml` 定时任务每 3 小时运行一次，用各 manifest 的 `checkver` + `autoupdate` 自动探测上游新版、更新 `version`/`hash` 并提交。上游发布新版后通常几小时内本仓库就会跟上，无需手动干预。也可在 GitHub Actions 页面手动触发（workflow_dispatch）。
- **用户端升级**：`scoop update` 拉取本仓库最新 manifest 后，再运行 `scoop update <app>` 即可升级已装软件。
- **更新原理**：每个 manifest 的 `checkver` 负责探测版本号，`autoupdate` 负责按 `$version` 拼接新的下载 URL 并从 Release 资产页（`releases/expanded_assets/vX.Y.Z`）正则提取 sha256。新增软件时务必把这两项和哈希提取规则配齐，否则自动更新会写出错误哈希。
- **手动更新**：如需立即更新，改 `bucket/<app>.json` 的 `version` 与 `hash`（在 Release 资产页找 sha256），提交即可。
- **新增软件**：在 `bucket/` 目录下新建 `<app-name>.json`（参考官方 [BucketTemplate](https://github.com/ScoopInstaller/BucketTemplate)），照现有 manifest 配好 `checkver`/`autoupdate`。
