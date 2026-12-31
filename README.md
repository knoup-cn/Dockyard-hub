# Dockyard Hub

Dockyard 的社区应用目录源。该目录与其他第三方来源平等，可以同时添加和使用。

## 使用

在 Dockyard 的“发现 → 应用来源 → 添加来源”中输入：

```text
https://github.com/knoup-cn/Dockyard-hub
```

Dockyard 会自动识别根目录的 `dockyard-source.json`，展示应用。选择“获取”后，安装包从应用作者仓库的 GitHub Releases 下载；确认应用信息和权限后才安装。

## 应用

| 应用 | 仓库 | Release |
| --- | --- | --- |
| Hello | [knoup-cn/hello](https://github.com/knoup-cn/hello) | [v0.1.0](https://github.com/knoup-cn/hello/releases/tag/v0.1.0) |
| SSH 连接 | [knoup-cn/dy-ssh](https://github.com/knoup-cn/dy-ssh) | [v0.1.0](https://github.com/knoup-cn/dy-ssh/releases/tag/v0.1.0) |
| 数据库 | [knoup-cn/dy-db](https://github.com/knoup-cn/dy-db) | [v0.1.0](https://github.com/knoup-cn/dy-db/releases/tag/v0.1.0) |

数据库提供 Linux amd64 安装包，驱动随插件打包。支持 SQLite、MySQL、PostgreSQL 和 Redis；SQLite 已完成实际读写验证，远程数据库连接及 TLS 尚需验证，详见应用仓库 README。

Hello 提供 Linux、Windows、macOS 的 amd64 / arm64 包；在 WSL 中运行 Dockyard 时使用 Linux 包。Windows/macOS 包未在实机验证。

目录只保存应用信息与仓库链接，不托管应用运行时，也不授予应用特殊权限。移除目录源不会卸载已安装应用。

## 插件发布规范

每个插件作者仓库都必须提供 GitHub Actions CI：推送主分支或提交 PR 时运行构建与相关检查，推送 `v*` 标签时自动生成所支持平台的安装 ZIP，并发布到对应的稳定 GitHub Release。标签版本应与 `plugin.json` 一致，安装包文件名以 `-<goos>-<arch>.zip` 结尾。

插件 README 必须说明标签发布命令、CI 产物和 Release 下载位置。推送插件后同步核对本目录；新增应用或发布新版本时，等待稳定 Release 与安装包可用，再更新 `dockyard-source.json` 和本 README 的应用列表。目录中的 id、repository 和 tag 必须指向实际发布内容。

SSH 连接提供连接管理、搜索、分组、收藏和 WSL2 识别，使用系统终端运行 OpenSSH；提供 Linux、Windows、macOS 的 amd64 / arm64 包。WSL 内使用 Linux 包。Windows/macOS 包为交叉编译产物，仍需实机验证。
