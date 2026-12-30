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

| 数据库 | [knoup-cn/dy-db](https://github.com/knoup-cn/dy-db) | [v0.1.0](https://github.com/knoup-cn/dy-db/releases/tag/v0.1.0) |

数据库提供 Linux amd64 安装包，驱动随插件打包。支持 SQLite、MySQL、PostgreSQL 和 Redis；SQLite 已完成实际读写验证，远程数据库连接及 TLS 尚需验证，详见应用仓库 README。

Hello 提供 Linux、Windows、macOS 的 amd64 / arm64 包；在 WSL 中运行 Dockyard 时使用 Linux 包。Windows/macOS 包未在实机验证。

目录只保存应用信息与仓库链接，不托管应用运行时，也不授予应用特殊权限。移除目录源不会卸载已安装应用。
