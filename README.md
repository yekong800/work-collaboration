# 工作协作 · 安装与更新

此仓库提供 Paseo 工作协作插件的版本安装包、更新记录及 SHA-256 校验值。

## 下载

- [最新版本](https://github.com/yekong800/work-collaboration/releases/latest)
- [历史版本](https://github.com/yekong800/work-collaboration/releases)
- [v0.11.0 动态授权与稳定 Hosts 视图](https://github.com/yekong800/work-collaboration/releases/tag/v0.11.0)
- [v0.10.2 自动续期与重连修复](https://github.com/yekong800/work-collaboration/releases/tag/v0.10.2)
- [v0.10.1 官方客户端文件树修复](https://github.com/yekong800/work-collaboration/releases/tag/v0.10.1)
- [v0.10.0 官方客户端插件](https://github.com/yekong800/work-collaboration/releases/tag/v0.10.0)
- [v0.9.0 Windows 定制宿主及插件](https://github.com/yekong800/work-collaboration/releases/tag/v0.9.0)
- [v0.8.1 安装包](releases/v0.8.1/work-collaboration-0.8.1.zip)
- [v0.8.0 安装包](releases/v0.8.0/work-collaboration-0.8.0.zip)
- [v0.7.2 安装包](releases/v0.7.2/work-collaboration-0.7.2.zip)
- [v0.7.1 安装包](releases/v0.7.1/work-collaboration-0.7.1.zip)
- [v0.7.0 安装包](releases/v0.7.0/work-collaboration-0.7.0.zip)
- [v0.6.1 安装包](releases/v0.6.1/work-collaboration-0.6.1.zip)
- [v0.6.0 安装包](releases/v0.6.0/work-collaboration-0.6.0.zip)
- [v0.5.0 安装包](releases/v0.5.0/work-collaboration-0.5.0.zip)
- [v0.4.0 安装包](releases/v0.4.0/work-collaboration-0.4.0.zip)
- [v0.3.2 安装包](releases/v0.3.2/work-collaboration-0.3.2.zip)
- [v0.3.1 安装包](releases/v0.3.1/work-collaboration-0.3.1.zip)
- [v0.3.0 安装包](releases/v0.3.0/work-collaboration-0.3.0.zip)
- [v0.2.1 安装包](releases/v0.2.1/work-collaboration-0.2.1.zip)
- [v0.2.0 安装包](releases/v0.2.0/work-collaboration-0.2.0.zip)
- [v0.1.0 安装包](releases/v0.1.0/work-collaboration-0.1.0.zip)

## 安装

1. Windows 用户安装官方 Paseo 0.22.1 或兼容版本，在设置中启用插件。v0.10.0 使用官方 Hosts；历史 v0.9.0 曾使用定制宿主。
2. 将 ZIP 解压到固定目录，如 `D:\Plugins\work-collaboration`，确保该目录直接包含 `paseo-plugin.json`。
3. 在该 daemon 所在机器执行：

```powershell
paseo plugin install 'D:\Plugins\work-collaboration'
paseo plugin ls
```

打开侧边栏「工作协作」，使用管理员分配的账号连接 `https://paseo.zzzsky.top`。

## 更新

插件 v0.3.0 起，顶部右上角状态栏显示当前版本号并自动检查更新：打开插件时检查一次，之后每小时刷新；发现新版本时高亮显示 `当前版本 → 最新版本`，点击可进入「设置 → 系统设置」。

插件 v0.2.0 起可在「设置 → 版本更新」中检查并安装更新：它会读取最新 GitHub Release，校验安装包的 SHA-256，替换本机插件目录并尝试执行 `paseo plugin reload work-collaboration`。v0.3.1 起登录会话保存在本机并按操作系统用户保护，插件重载或更新后会自动恢复登录；退出登录、会话过期或设备撤销后需要重新登录。从 v0.3.0 及更早版本首次升级到 v0.3.1 时仍需重新登录一次。

也可以手动从 Releases 下载新版本，解压覆盖已安装的目录后执行 `paseo plugin reload work-collaboration`，再通过 `paseo plugin ls` 检查运行状态。可比对发布页的 SHA-256 校验值确认下载完整性。

## 发布约定

每个版本保存在 `releases/vX.Y.Z/`，包含 `work-collaboration-X.Y.Z.zip`、`SHA256SUMS.txt` 和 `CHANGELOG.md`。维护者提交对应文件并推送 `vX.Y.Z` 标签后，GitHub Actions 自动创建 Release 并附加安装包及校验值。
