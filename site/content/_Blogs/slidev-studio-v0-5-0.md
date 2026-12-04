---
title: "Slidev Studio 0.5.0 加上 Qoder CN 原生插件"
collection: Blogs
type: "Project sync"
permalink: /Blogs/slidev-studio-v0-5-0/
date: 2026-12-04
order: 11
status: "Published"
---

Slidev Studio 在 12 月 2 日发了 [v0.5.0](https://github.com/GabrielMu2006/slidev-studio/releases/tag/v0.5.0)。网站上的介绍还停在 v0.4.0。这一版把 Qoder CN 加进原生插件路线，八套风格预设仍全部保留。

## Qoder CN

插件清单是 `plugins/slidev-studio/.qoder-plugin/plugin.json`，版本与仓库 `VERSION` 同为 `0.5.0`，登记的两项 skill 仍是 `slidev` 和 `slidev-template-import`。

[v0.5.0 Release](https://github.com/GabrielMu2006/slidev-studio/releases/tag/v0.5.0) 多了一份专用包 [slidev-studio-qodercn-0.5.0.zip](https://github.com/GabrielMu2006/slidev-studio/releases/download/v0.5.0/slidev-studio-qodercn-0.5.0.zip)。ZIP 根目录有 `.qoder-plugin/plugin.json` 和 `skills/`。桌面端从「扩展 → 插件 → 添加插件 → 导入插件」导入整份 ZIP；IDE 从「设置 → 插件 → 自定义 → 导入」。

CLI 可以走 GitHub 市场。市场里还没有 `slidev-local` 时先添加仓库，再安装插件：

```sh
qodercn plugin marketplace add GabrielMu2006/slidev-studio
qodercn plugin install slidev-studio@slidev-local --scope local --json
```

`local` 只对当前项目的当前用户生效，要跨项目就改用 `user`。已经从市场装过的，先 `qodercn plugin marketplace update slidev-local`，再在原来的作用域里 `qodercn plugin update slidev-studio@slidev-local`。本地 ZIP 安装则重新导入新包。市场命令受宿主功能开关控制；市场不可用、而 `qodercn plugin install --help` 支持 HTTPS ZIP 时，可以直接安装 Release 地址。

`docs/COMPATIBILITY.md` 记下的范围是：严格校验器通过，隔离环境里用 Qoder CLI CN 1.1.78 完成安装，macOS 上两项 skill 都能被发现，来源是这个插件。桌面和 IDE 的导入步骤按官方文档。

## Windows

Windows 10/11 x64 可以在 Qoder CN 里导入这份 Release ZIP。PowerShell 就能跑本地工具，不需要 WSL。Qoder CLI CN 的官方安装说明目前把 Windows ARM64 列为不支持。

Windows CI 会解开发行包，跑 `verify_install.py`，再用青蓝课堂生成一份 Slidev 演示，检查 HTML 构建和 PDF 导出。步骤在 `.github/workflows/ci.yml`，发行包结构的测试在 `tests/test_distribution.py`。`scripts/release.py` 负责打出 Qoder CN ZIP，`scripts/verify_install.py` 认这份清单。

## 版本

版本号从 0.4.0 升到 0.5.0。`VERSION`、`package.json`、各宿主清单和市场条目一起改，main 上是两个提交，一共 22 个文件。发布说明本身只有对比链接：[v0.4.0...v0.5.0](https://github.com/GabrielMu2006/slidev-studio/compare/v0.4.0...v0.5.0)。

GitHub 仓库描述和主页目前是空的，也没有单独的展示站，所以 /Links/ 没有新条目。八套封面图沿用原来的。

介绍页：/Repositories/slidev-studio/

**仓库。** [GabrielMu2006/slidev-studio](https://github.com/GabrielMu2006/slidev-studio)
