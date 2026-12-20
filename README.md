# 工作协作 · 安装与更新

此仓库提供 Paseo 工作协作插件的版本安装包、更新记录及 SHA-256 校验值。

## 下载

- [最新版本](https://github.com/yekong800/work-collaboration/releases/latest)
- [历史版本](https://github.com/yekong800/work-collaboration/releases)
- [v0.1.0 安装包](releases/v0.1.0/work-collaboration-0.1.0.zip)

## 安装

1. 安装 Paseo 0.21.6 或更高版本，在设置中启用插件。
2. 将 ZIP 解压到固定目录，如 `D:\Plugins\work-collaboration`，确保该目录直接包含 `paseo-plugin.json`。
3. 在该 daemon 所在机器执行：

```powershell
paseo plugin install 'D:\Plugins\work-collaboration'
paseo plugin ls
```

打开侧边栏「工作协作」，使用管理员分配的账号连接 `https://paseo.zzzsky.top`。

## 更新

从 Releases 下载新版本，解压覆盖已安装的目录后执行 `paseo plugin reload work-collaboration`，再通过 `paseo plugin ls` 检查运行状态。可比对发布页的 SHA-256 校验值确认下载完整性。

## 发布约定

每个版本保存在 `releases/vX.Y.Z/`，包含 `work-collaboration-X.Y.Z.zip`、`SHA256SUMS.txt` 和 `CHANGELOG.md`。维护者提交对应文件并推送 `vX.Y.Z` 标签后，GitHub Actions 自动创建 Release 并附加安装包及校验值。
