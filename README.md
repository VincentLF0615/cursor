# Cursor

这是一个可直接安装到 Magpie 的 Windows 插件（插件名就叫 **Cursor**，v0.0.10，自有版本）。它把 Magpie 的模型目录和本地 Agent 网关接入 Cursor / Grok Build（安装目录可能仍叫 Cursor），同时保留 Grok Build 自己的登录、官方模型和 Tab 补全路径。

- **不登录 Cursor 也能用**：只使用 Magpie 模型时，不需要 Cursor 账号或订阅；客户端拉取官方目录失败会回退到本地目录，不会把模型菜单变成空白。
- **登录后显示 Cursor 模型**：默认合并官方目录与 Magpie 目录，Cursor 官方模型和 Auto 保留在菜单里，Magpie 模型追加在后。
- **Windows 专用**：只发布 win32-x64 引擎（ARM64 通过 x64 模拟运行），安装器拒绝其他平台；原生引擎 0.2.56-bridge.2 随插件包分发，安装不依赖联网下载。上下文档位与上游 `0.2.56` 对齐，默认 Context 跟随模型声明窗口。

## 实现链路

- Magpie 只写入本地 `connection.json`，不会复制供应商密钥。
- 控制服务负责初始化原生引擎、生成/信任本机 CA、启动后台监视器和控制台。
- 原生引擎在 `127.0.0.1` 上提供固定回环代理，把 Grok Build 的 Agent 协议翻译成 Magpie OpenAI 兼容请求。
- 断开连接、停止服务或卸载时，代理设置按 journal 恢复，并保留用户在连接期间修改的无关字段。
- 模型目录从 Magpie `/v1/models` 热同步，支持流式文本、思考片段、工具调用、`data_binary` 与传统 BidiAppend 编码；模型最近使用的 Effort 在热更新和引擎重启后保留。

## 安装

在 Magpie 的 Plugins 页面添加 GitHub 仓库地址，或从本地目录加载本项目。安装后控制服务会自动执行一次初始化。首次信任证书会弹出一次管理员授权（UAC），选择“是”。

- GitHub 仓库：`https://github.com/VincentLF0615/cursor`
- 命令行：`magpie plugin add github:VincentLF0615/cursor`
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
2. 在 Agents 页面启用 **Cursor**，选择模型。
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
- 当前引擎已验证 Cursor / Grok Build `3.28.x–3.36.4`（3.36.4 的模型预设与重启保留采用上游同版本真机验证结果）。更高版本不会被强制阻止，控制台会显示“未验证”，建议先做一次短对话和工具调用自检。
- Cursor 私有协议变化或需要更新内置引擎时，当前随包引擎源码基线仍为 fork 标签 `VincentLF0615/cursor-byok-enhanced` 的 `engine-0.2.56-bridge.1`（基于上游 `engine-0.2.56`，提交 `22b484c`），对应修复补丁归档在 `engine-patches/0.2.56-bridge.2.patch`。面向当前上游 `engine-0.2.73`（提交 `d0671908c5`）的多 reasoning 签名补丁归档在 `engine-patches/0.2.73-bridge.1.patch`：结构化回放 envelope 优先于后续 `cursor_opaque` 签名，多个 `cursor_opaque` 保留第一个，多个结构化 envelope 也保留第一个。交叉编译 `cargo build --release --target x86_64-pc-windows-gnu -p cursor-server --bin cursor-magpie-bridge` 后替换 `bin/win32-x64/cursor-magpie-bridge.exe`，并更新 `integrity.json` 的 `engineVersion` 与 SHA-256。

## 本地验证

```powershell
cmd /c npm test
node --check agent.js
node --check bridge.js
npm pack --dry-run
```

测试覆盖配置校验、模型同步、固定回环端口、SSE/二进制协议、代理恢复、证书校验、安装回滚、Windows 启动入口、控制台 API 与数据库清理。

## 安全模型与注意事项

### 官方模型流量与本地代理

桥接会在 Cursor/Grok Build 的 `http.proxy` 里写入 `127.0.0.1`，并让客户端信任一个本机 CA。这是**有意的本地 MITM**：客户端只认固定的 Cursor 端点，桥接必须在本地终止 TLS，才能把 Magpie 模型目录注入菜单，并把 Magpie 模型的 Agent 请求路由到本机 Magpie 网关。

因此，只要桥接处于连接状态，经过代理的 Cursor API 流量（包括官方模型请求）都会在本机引擎里被解密，引擎可以读取请求头、提示词和工具结果。官方模型的请求仍由引擎转发到 Cursor 的真实上游，不会发给 Magpie 或第三方；只有 Magpie 模型的请求才会发到 `127.0.0.1:3425` 的 Magpie 网关。

保留 Cursor 官方模型**不是**被代理的原因；即使关闭「显示官方模型」，只要桥接连接着，Agent 流量仍会经过本地代理。如果只用官方模型、不需要 Magpie，直接断开/停止桥接即可：Cursor 会恢复直连（代理按 journal 还原），此时不存在本地解密。官方目录合并会使用当前 Cursor 登录凭证向上游请求目录；401 时回退本地目录，凭证不会发给 Magpie。

### 需要守住的东西

- **本机 CA 私钥**：位于 `%APPDATA%\magpie-cursor-bridge\data\ca`。Windows 上私钥用当前用户的 DPAPI 加密，目录只留给当前用户；拷到另一台电脑或另一个账户不能直接用。同一账户里的程序仍然能用它。证书装进**当前用户**的受信任根，不再进本机根存储；如果旧版本已经装过本机根证书，升级时会用一次 UAC 把它删掉，删不掉就停止安装。**卸载会保留证书和数据**，不再使用时请从当前用户的受信任根证书颁发机构中删除这条 CA。
- **代理边界**：引擎只监听 `127.0.0.1`；Remote-SSH 隧道也只绑定远端 `127.0.0.1:18672`。不要在防火墙/路由器上把 64620 或 18672 暴露出去；多用户远程主机上，同机其他用户理论上可以访问 18672。
- **日志与数据库**：调用记录只留模型、时间、token 和状态，不再保存请求正文和响应片段。`bridge.db` 的会话表仍然保存 Magpie 代理对话；`engine.log` 不写提示词，但诊断包里仍可能有工作区路径。不要随手分享诊断包。日志脱敏只覆盖网关 Key 和 Authorization。
- **Remote-SSH 痕迹**：启用主机会把 CA 写入远端 `~/.magpie-cursor-bridge/ca.crt`，并在远端登录 profile 里维护代理块；停用/卸载会清理。远端是共享机器时注意其他用户和 profile 的生效范围。
- **自动更新**：Magpie 的 autoupdate 会在后台拉取插件更新并执行安装逻辑；请给 GitHub 账号开启 2FA、保护主分支，发版前检查 diff。不放心可以关闭：`magpie plugin autoupdate github:OWNER/cursor off`。引擎二进制固定 SHA-256，安装时和每次启动前都会核对；对不上就不起进程。一次同时更换二进制和 `integrity.json` 的更新仍会被接受，仓库本身是信任根。
- **杀软/EDR/受管设备**：MITM 代理和根证书安装很容易触发安全软件告警；公司或学校管理的设备上先确认政策，不要在禁止的环境安装。
- **账号与条款**：官方模型仍使用你的 Cursor 账号和计费；桥接不是 Cursor 官方功能，Cursor 可能随时改变私有协议或限制此类接入，使用前请确认符合你的账号/组织政策。
- **控制台**：只监听 `127.0.0.1:35801`，带每次启动的随机口令和 Host/Origin 校验；不要把 35801 映射到公网。
- **Magpie 网关**：插件只允许回环 HTTP 地址，拒绝远程地址、带用户名密码的 URL 和带查询参数的网关；`connection.json` 里的网关 Key 只留在本机配置目录。

### 引擎来源与校验

原生引擎来自 [kingchen95272025/cursor-byok-enhanced](https://github.com/kingchen95272025/cursor-byok-enhanced)（MIT，上游 [leookun/cursor-byok](https://github.com/leookun/cursor-byok)）。内置的 0.2.56-bridge.2 以 fork 标签 `engine-0.2.56-bridge.1` 为基线，叠加模型 Effort 偏好保留修复（完整差异见 [engine-patches/0.2.56-bridge.2.patch](https://github.com/VincentLF0615/cursor/blob/master/engine-patches/0.2.56-bridge.2.patch)：多 reasoning 签名优先保留结构化 envelope、不再落盘对话正文、CA 私钥 DPAPI、模型默认变体跨目录重建与重启保留）。当前上游 0.2.73 的对应签名补丁见 [engine-patches/0.2.73-bridge.1.patch](https://github.com/VincentLF0615/cursor/blob/master/engine-patches/0.2.73-bridge.1.patch)。二进制的 SHA-256 固定在 `integrity.json`，安装时和每次启动前校验；也可以按补丁从源码重新构建。引擎实现的是 Cursor 私有协议，开源不等于官方支持；不信任这个二进制时，请不要在连接桥接的情况下使用官方模型。

## 更新

- 发布新版本时，在 GitHub 创建与 `package.json` 版本一致的 Release / tag（例如 `v0.0.10`）。
- 从 GitHub 安装的插件可以在桥接控制台点“检查更新 → 立即升级并重启”，或者运行 `magpie plugin update`。
- 从本地目录安装的插件不会自动检查更新；需要重新从 GitHub 安装或手动覆盖本地目录。

## 来源与许可

本项目是 **VincentLF0615** 维护的 Windows 专用分支（fork），基于以下 MIT 项目整理，保留原许可证和第三方声明：

- [932633145/magpie-agent-cursor-bridge](https://github.com/932633145/magpie-agent-cursor-bridge)
- [kingchen95272025/magpie-agent-cursor-bridge-enhanced](https://github.com/kingchen95272025/magpie-agent-cursor-bridge-enhanced)
- 原生引擎：[kingchen95272025/cursor-byok-enhanced](https://github.com/kingchen95272025/cursor-byok-enhanced) `engine-0.2.56` + fork 修复补丁 `0.2.56-bridge.2`；当前上游 `engine-0.2.73` 的多 reasoning 签名补丁为 `0.2.73-bridge.1`

相对上游的主要改动：仅支持 Windows、内置 Windows 引擎与离线安装、默认保留官方模型并支持免登录使用 Magpie 模型、Remote-SSH 远端 profile 同时导出大小写代理（含 `no_proxy`）、多 reasoning 签名时优先保留结构化回放 envelope、不再把对话正文写入数据库、CA 私钥 DPAPI 保护、模型 Effort 偏好跨热更新与引擎重启保留。

本项目与 Cursor / Anysphere、Magpie 官方均无隶属关系；Grok Build / Cursor 的私有协议可能随时变化，升级前请先看 `CHANGELOG.md`。详见 `LICENSE` 与 `THIRD_PARTY_NOTICES.md`。
