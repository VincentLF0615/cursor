# Cursor (Grok Build) Bridge

这是一个可直接安装到 Magpie 的 Windows 插件（v0.0.2，自有版本）。它把 Magpie 的模型目录和本地 Agent 网关接入 Cursor / Grok Build（安装目录可能仍叫 Cursor），同时保留 Grok Build 自己的登录、官方模型和 Tab 补全路径。

- **不登录 Cursor 也能用**：只使用 Magpie 模型时，不需要 Cursor 账号或订阅；客户端拉取官方目录失败会回退到本地目录，不会把模型菜单变成空白。
- **登录后显示 Cursor 模型**：默认合并官方目录与 Magpie 目录，Cursor 官方模型和 Auto 保留在菜单里，Magpie 模型追加在后。
- **Windows 专用**：只发布 win32-x64 引擎（ARM64 通过 x64 模拟运行），安装器拒绝其他平台；原生引擎 0.2.50 随插件包分发，安装不依赖联网下载。

## 实现链路

- Magpie 只写入本地 `connection.json`，不会复制供应商密钥。
- 控制服务负责初始化原生引擎、生成/信任本机 CA、启动后台监视器和控制台。
- 原生引擎在 `127.0.0.1` 上提供固定回环代理，把 Grok Build 的 Agent 协议翻译成 Magpie OpenAI 兼容请求。
- 断开连接、停止服务或卸载时，代理设置按 journal 恢复，并保留用户在连接期间修改的无关字段。
- 模型目录从 Magpie `/v1/models` 热同步，支持流式文本、思考片段、工具调用、`data_binary` 与传统 BidiAppend 编码。

## 安装

在 Magpie 的 Plugins 页面添加 GitHub 仓库地址，或从本地目录加载本项目。安装后控制服务会自动执行一次初始化。首次信任证书会弹出一次管理员授权（UAC），选择“是”。

- GitHub 仓库：`https://github.com/VincentLF0615/cursor-grok-build-bridge`
- 命令行：`magpie plugin add github:VincentLF0615/cursor-grok-build-bridge`
- 也可以直接把本目录拖入 Magpie 的 Plugins 页面

> 想让控制台的“检查更新”能原地升级，请从 GitHub 仓库安装（而不是本地目录），并在发布新版本时创建对应的 GitHub Release / tag。已存在的本地安装不会自动跟随 GitHub。

手动初始化：

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1

# 已安装 Node.js 时也可以
node install.js setup
```

原生引擎已内置在 `bin/win32-x64/cursor-magpie-bridge.exe`，安装时按 `integrity.json` 的 SHA-256 校验；校验失败会拒绝启动。离线环境无需额外下载。

## 使用

1. 在 Magpie 中配置供应商并确认至少有一个可用模型或路由组。
2. 在 Agents 页面启用 **Cursor (Grok Build) Bridge**，选择模型。
3. 首次连接后完全退出并重新打开 Grok Build。后续模型切换会由后台自动同步，模型菜单没有刷新时重新打开模型选择器即可。
4. 在 Agent 行菜单打开 **桥接控制台**，可以查看连接、模型、代理、证书、日志和数据库状态，也可以停止或重启后台。

### 登录与未登录

- 未登录 Cursor：菜单只显示 Magpie 模型，Agent 对话、工具调用和子代理都走本地桥接。上游目录/鉴权接口返回 401 时，引擎按本地目录继续服务。
- 已登录 Cursor：引擎把官方目录与 Magpie 目录合并返回，官方模型、Auto 和 Magpie 模型同时可选。官方模型仍走 Cursor 原有服务与计费，Magpie 模型走本地桥接。
- 如果登录后没有看到官方模型，确认控制台「显示 Grok Build 官方模型」为开启，然后重启一次引擎（控制台「重启」）并完全退出重开 Grok Build。

## 路径与管理命令

桥接状态位于 `%APPDATA%\magpie-cursor-bridge`。其中 `connection.json`、`effective.json`、`status.json`、`settings-journal.json` 和 `data/ca` 都只用于本机回环通信。日志和数据库可能包含会话信息，控制台支持清理。

控制台默认地址：`http://127.0.0.1:35801`（可在 Magpie 插件选项的 `controlPort` 中修改）。

```powershell
node install.js status
node install.js uninstall
```

断开 Agent 会恢复 Grok Build 的原代理设置。卸载不会删除用户的模型密钥，密钥仍由 Magpie 管理。

## 平台与兼容性

- Windows x64（ARM64 以 x64 模拟方式运行）
- 当前引擎已验证 Cursor / Grok Build `3.28.x–3.35.4`。更高版本不会被强制阻止，控制台会显示“未验证”，建议先做一次短对话和工具调用自检。
- Cursor 私有协议变化或需要更新内置引擎时，从 `cursor-byok-enhanced` 的 `engine-0.2.49` 出发，应用本项目补丁（0.2.50：一条 assistant 消息允许多个 reasoning 签名），在 x99-t8d 上交叉编译 Windows x64，替换 `bin/win32-x64/cursor-magpie-bridge.exe` 并更新 `integrity.json` 的摘要。

## 本地验证

```powershell
cmd /c npm test
node --check agent.js
node --check bridge.js
npm pack --dry-run
```

测试覆盖配置校验、模型同步、固定回环端口、SSE/二进制协议、代理恢复、证书校验、安装回滚、Windows 启动入口、控制台 API 与数据库清理。

## 安全边界

插件只允许回环 HTTP Magpie 网关，拒绝远程地址、带用户名密码的 URL 和带查询参数的网关。TLS CA 与私钥只写入本机配置目录。原生引擎和插件载荷在安装时做 SHA-256 校验，代理只在本机 `127.0.0.1` 监听。

## 更新

- 发布新版本时，在 GitHub 创建与 `package.json` 版本一致的 Release / tag（例如 `v0.0.2`）。
- 从 GitHub 安装的插件可以在桥接控制台点“检查更新 → 立即升级并重启”，或者运行 `magpie plugin update`。
- 从本地目录安装的插件不会自动检查更新；需要重新从 GitHub 安装或手动覆盖本地目录。

## 来源与许可

本项目是 **VincentLF0615** 维护的 Windows 专用分支（fork），基于以下 MIT 项目整理，保留原许可证和第三方声明：

- [932633145/magpie-agent-cursor-bridge](https://github.com/932633145/magpie-agent-cursor-bridge)
- [kingchen95272025/magpie-agent-cursor-bridge-enhanced](https://github.com/kingchen95272025/magpie-agent-cursor-bridge-enhanced)
- 原生引擎：[kingchen95272025/cursor-byok-enhanced](https://github.com/kingchen95272025/cursor-byok-enhanced) `engine-0.2.49` + 本项目引擎补丁（0.2.50）

相对上游的主要改动：仅支持 Windows、内置 Windows 引擎与离线安装、默认保留官方模型并支持免登录使用 Magpie 模型、Remote-SSH 远端 profile 同时导出大小写代理、引擎 0.2.50 修复长对话多 reasoning 签名。

本项目与 Cursor / Anysphere、Magpie 官方均无隶属关系；Grok Build / Cursor 的私有协议可能随时变化，升级前请先看 `CHANGELOG.md`。详见 `LICENSE` 与 `THIRD_PARTY_NOTICES.md`。
