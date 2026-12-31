# 工作协作 · 安装与更新

Paseo 工作协作插件（`work-collaboration`）的安装说明、版本安装包、更新记录及 SHA-256 校验值。

- **网页版安装说明**：<https://yekong800.github.io/work-collaboration/>（源文件 [`index.html`](index.html)）
- **最新正式版**：[Releases · latest](https://github.com/yekong800/work-collaboration/releases/latest)
- **历史版本**：[Releases](https://github.com/yekong800/work-collaboration/releases)

## 下载

从 [最新正式版](https://github.com/yekong800/work-collaboration/releases/latest) 下载 `work-collaboration-<版本号>.zip` 和 `SHA256SUMS.txt`。当前最新正式版为 **v0.17.1**（2026-12-31 发布）。

> 只从本仓库的 GitHub Releases 下载安装包，并核对 ZIP 的 SHA-256 与 `SHA256SUMS.txt` 中的值一致后再安装。

## 新电脑快速安装

### 准备

- 一台新电脑（Windows、macOS 13+ 或 Linux），或一台服务器。
- Paseo Daemon 与 App 版本均须 **≥ 0.22.1**（两端分别校验）。
- 管理员分配的团队账号，默认协作中心为 `https://paseo.zzzsky.top`。
- 至少一个已配置模型 Provider 的 Agent CLI（推荐 OpenCode，也可用 Codex、Claude Code 等）。

### 1. 安装 Paseo 和 OpenCode

从 [Paseo 官方下载页](https://paseo.sh/zh-CN/download) 下载对应系统安装包并打开，本地 Daemon 会自动启动（默认端口 6767）。

- **Windows**：运行 `Paseo-Setup-<版本>.exe`（按电脑选择 Intel/x64 或 ARM64）。
- **macOS**：下载 `.dmg`（Apple Silicon 选 arm64，Intel 选 x64），或执行 `brew install --cask paseo`。
- **Linux**：安装 AppImage / `.deb` / `.rpm`；AppImage 需要先 `chmod +x`，报 `libfuse.so.2` 错误时使用 `--appimage-extract-and-run`。
- **服务器 / 命令行**（Node.js ≥ 22.16）：

  ```bash
  npm install -g @getpaseo/cli
  paseo
  ```

- **手机 / 网页端**：iOS App Store、Android Google Play（或 Releases APK）、浏览器打开 <https://app.paseo.sh>；在桌面端该主机的设置 →「配对设备」扫码或粘贴配对链接。插件仍安装在 Daemon 所在电脑。

确认 Paseo 版本：

```bash
paseo --version
paseo daemon status --json
```

如果终端找不到 `paseo`：重开终端，或安装独立 CLI `npm install -g @getpaseo/cli`（Node.js 22.16+）。Windows 桌面端内置 CLI 位于 `C:\Program Files\Paseo\resources\bin\paseo.cmd`，macOS 位于 `/Applications/Paseo.app/Contents/Resources/bin/paseo`。

安装 Agent CLI（以 **OpenCode** 为例）：

```bash
npm install -g @opencode/cli
opencode --version
```

- macOS / Linux 也可以用官方脚本 `curl -fsSL https://opencode.ai/v2/install | bash`，或 Homebrew：`brew install anomalyco/tap/opencode-v2`。
- Paseo 兼容旧包 `opencode-ai`；使用 OpenCode v2 时需要 **2.0.10 或更高版本**。
- 首次在终端运行 `opencode`，按界面提示或在 TUI 输入 `/connect` 连接模型 Provider（使用已有账号、订阅或 API Key），确认能正常对话后退出。
- OpenCode 已内置于 Paseo 并默认启用；新建 Agent 时选择 **OpenCode**（提供 Build / Plan 模式）。可用 `paseo provider diagnostic opencode` 检查 Paseo 是否找到 `opencode`。

### 2. 打开「启用插件」开关

在 Paseo 中进入 **设置 → 选择目标主机 → 插件**，打开 **启用插件** 全局开关（每个 Daemon 一份，默认关闭）。

- 首次打开插件时如弹出「允许在此应用中运行此插件？」，确认来源后选择「允许」。
- 配置文件方式是设置 `$PASEO_HOME/config.json` 根级 `"pluginsEnabled": true`，再执行 `paseo reload --json`。
- 远程 Daemon 需在该 Host 上操作，或使用 `paseo --host <地址> plugin ...`。插件目录路径指 Daemon 所在机器的路径。

> 插件是受信任、无沙箱的代码：后端以 Daemon 用户权限访问本机文件、进程和网络，客户端在 Paseo App 内运行。只安装可信来源的插件。

### 3. 下载工作协作插件

从 [最新正式版](https://github.com/yekong800/work-collaboration/releases/latest) 下载：

- `work-collaboration-0.17.1.zip`（约 670 KB）
- `SHA256SUMS.txt`

安装包已内置运行依赖，无需自行编译或执行 `npm install`。也可在插件内「设置 → 系统设置 → 版本更新」检查更新。

### 4. 解压并安装到 Paseo

把 ZIP 解压到 Daemon 所在电脑的固定目录，目录内必须直接包含 `paseo-plugin.json`。推荐目录：Windows `%USERPROFILE%\PaseoPlugins\work-collaboration`，macOS / Linux `~/PaseoPlugins/work-collaboration`。

**Windows（PowerShell）**

```powershell
$ver = "0.17.1"
$base = "https://github.com/yekong800/work-collaboration/releases/download/v$ver"
$dir = "$env:USERPROFILE\PaseoPlugins\work-collaboration"
$dl = "$env:USERPROFILE\Downloads"

Invoke-WebRequest "$base/work-collaboration-$ver.zip" -OutFile "$dl\work-collaboration-$ver.zip"
Invoke-WebRequest "$base/SHA256SUMS.txt" -OutFile "$dl\SHA256SUMS.txt"

# 核对两处 SHA-256 是否一致
(Get-FileHash "$dl\work-collaboration-$ver.zip" -Algorithm SHA256).Hash
Get-Content "$dl\SHA256SUMS.txt"

# 解压到固定目录并安装（状态应为 running）
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Expand-Archive "$dl\work-collaboration-$ver.zip" -DestinationPath $dir -Force
Test-Path "$dir\paseo-plugin.json"
paseo plugin install $dir
paseo plugin ls
```

**macOS / Linux（Shell）**

```bash
ver="0.17.1"
base="https://github.com/yekong800/work-collaboration/releases/download/v$ver"
dir="$HOME/PaseoPlugins/work-collaboration"
mkdir -p "$HOME/Downloads" "$dir"

curl -fL "$base/work-collaboration-$ver.zip" -o "$HOME/Downloads/work-collaboration-$ver.zip"
curl -fL "$base/SHA256SUMS.txt" -o "$HOME/Downloads/SHA256SUMS.txt"

# 核对两处 SHA-256 是否一致（Linux 可把 shasum 换成 sha256sum）
(cd "$HOME/Downloads" && shasum -a 256 "work-collaboration-$ver.zip")
cat "$HOME/Downloads/SHA256SUMS.txt"

# 解压到固定目录并安装（状态应为 running）
unzip -o "$HOME/Downloads/work-collaboration-$ver.zip" -d "$dir"
test -f "$dir/paseo-plugin.json" && echo "manifest OK"
paseo plugin install "$dir"
paseo plugin ls
```

看到 `work-collaboration running` 即安装成功。也可以在「设置 → 选中目标主机 → 插件 → 插件来源」粘贴解压后的**绝对目录路径**，点击「安装插件」。

### 5. 登录并共享

1. 点击侧边栏 **工作协作**，输入管理员分配的用户名和密码并登录。默认中心地址为 `https://paseo.zzzsky.top`；自建中心在「连接设置 → 服务地址」修改。
   - 用户名 3–40 位，以字母或数字开头，可包含点、下划线和短横线；密码 8–128 位。
2. 打开要共享的 Agent 会话，点击输入框上方的 **共享会话** 胶囊，或在「工作协作 → 团队协作 → 新建共享」中先选择本机项目，再选择整个项目、指定工作区或指定会话。
3. 选择「只浏览」或「可干预」，在「选择人员」中勾选一位或多位成员，点击 **确认分享**。
4. 协作方在「工作协作 → 团队协作」点击 **打开会话 / 打开工作区 / 打开项目**，通过 Paseo 原生 Hosts 进入原会话。

> 只浏览仅可查看会话内容。可干预包含单次工具审批、停止任务及所属项目全部文件的读写和下载权限，即使只共享一个会话也一样。批准工具请求可能在源电脑执行命令；永久允许、计划审批和完整系统访问仍需在源电脑处理。

## 更新与卸载

- **应用内更新**：`工作协作 → 设置 → 系统设置 → 版本更新 → 检查更新 → 下载并安装更新`。仅支持正在运行的本机目录安装；插件目录及父目录需可写，且能找到 `paseo` 命令（PATH 或 `PASEO_CLI`）。自定义 Daemon home 可用 `WORK_COLLABORATION_PLUGIN_DIR` 指定插件目录。更新会校验 SHA-256，失败自动回滚旧版；重载完成后登录会话自动恢复。
- **手动更新**：从 Releases 下载新 ZIP 并核对 SHA-256，备份旧目录后在同一路径清空并解压新内容，然后执行：

  ```bash
  paseo plugin reload work-collaboration
  paseo plugin ls
  ```

- **卸载**：

  ```bash
  paseo plugin remove work-collaboration
  ```

  卸载会删除该 Daemon 中的插件配置与设置，磁盘上的插件文件夹会保留。彻底停用一台机器时，请先退出登录，再按需备份/清理 `$PASEO_HOME/work-collaboration/` 下的 `session.json`（0600）、中继身份 `relay-identities/`、`outbox/`、`notes/` 等本地状态，并删除插件目录。

## 常见问题

先在终端运行三条诊断命令：

```bash
paseo --version
paseo plugin ls work-collaboration
paseo plugin logs work-collaboration
```

| 现象 | 处理 |
| --- | --- |
| 终端找不到 `paseo` | 重开终端；或使用桌面端内置 CLI；或执行 `npm install -g @getpaseo/cli`（Node.js 22.16+） |
| 提示版本不兼容 | Daemon 与 App 分别要求 ≥ 0.22.1，更新桌面端 / CLI / 手机 App 后执行 `paseo plugin reload work-collaboration` |
| 插件状态 `disabled` | 打开「设置 → 目标主机 → 插件 → 启用插件」，或执行 `paseo plugin enable work-collaboration` |
| 插件状态 `failed` | 查看 `paseo plugin logs work-collaboration`；常见原因是 ZIP 多解压一层、文件不完整或 Paseo 版本过低 |
| 状态 `running` 但侧边栏没有「工作协作」 | 确认连接的是安装插件的 Host、全局开关已开、当前设备允许运行插件代码、App 版本 ≥ 0.22.1，然后重载插件 |
| 安装 OpenCode 后 Paseo 找不到 | 确认 `opencode --version` 可用（v2 需 ≥ 2.0.10），执行 `paseo provider diagnostic opencode`；把 npm 全局命令目录加入 Paseo 的 PATH 后重启 Paseo，或参考 [Paseo OpenCode 文档](https://paseo.sh/zh-CN/docs/supported-providers/opencode) 配置命令覆盖 |
| 打开共享会话提示「Hosts 尚未连接」 | 确认源设备在线、双方插件为 `running` 且版本兼容、双方登录同一兼容中心；中心需支持 `/v1/native/ws` 的 TLS/WSS 转发 |
| 不能编辑/下载文件或保存冲突 | 检查分享权限与目录范围；单文件上限 2 MiB；原生编辑支持 Windows 本地固定磁盘和登记的 Linux 隔离工作区；文件被改动时会拒绝覆盖 |
| 登录失败 | 检查用户名/密码规则、服务地址与账号是否被停用；账号由管理员创建，联系管理员处理 |

更完整的网页版说明见 <https://yekong800.github.io/work-collaboration/>（源文件 [`index.html`](index.html)），包含可复制的分平台命令、折叠排障和插件结构说明。

## 发布约定

每个版本保存在 `releases/vX.Y.Z/`，包含 `work-collaboration-X.Y.Z.zip`、`SHA256SUMS.txt` 和 `CHANGELOG.md`。维护者提交对应文件并推送 `vX.Y.Z` 标签后，GitHub Actions 自动创建 Release 并附加安装包及校验值。

- 插件源码与中心服务源码托管在 Codeup；本仓库仅用于分发安装包、校验文件和安装/更新说明。
- 插件内更新器读取 GitHub Releases API，并按 `SHA256SUMS.txt` 校验安装包。
- 当前工程源码与最新正式版均为 v0.17.1；要求 Paseo Daemon 与 App 均 ≥ 0.22.1。
