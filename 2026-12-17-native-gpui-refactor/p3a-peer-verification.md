# P3a 对端状态与单设备插件同步

2026-12-18 · Windows x86_64 MSVC · [插件协议](./p3-plugin-protocol.md#对端检查与同步确认) · [验收矩阵](./verification.md)

本轮把设备选择延伸到对端配置检查和插件包同步。同步目标是一台已配对、未被屏蔽且有近期地址的设备。宿主负责传输、校验和用户确认。插件只表达业务意图，接收方独立管理权限。

## 用户操作

1. 在插件管理选择一个运行中的插件，点击“同步到设备”。选择一台在线设备，检查对端是否已安装。
2. 如果对端明确表示未安装，核对插件 ID、版本、设备名称与设备 ID。按 Esc、切换页面或放弃确认均不会发出传输请求。
3. 点击“确认发送”。对方首页出现接收请求，此时仅有元数据。对方点击“接收插件包”后才开始发数据块。
4. 发送端显示已送达，接收方可从首页接收记录选择“审核插件包”。安装、审核权限和启用需单独操作。安装完成后再次查询应得到 `awaitingConsent`。

已安装任意版本时停止本次同步。升级、批量分发、跨端复制授权均未开放。当前链路为明文，握手依赖对端声明的身份。配对记录、包摘要和发布者签名无法替代传输层的设备身份校验与加密。当前证据限两份临时资料间的回环连接。

## 组件如何检查配置

- `device-plugin-status(target, capability)` 立即返回请求 ID。Core 从当前执行上下文取得插件身份，要求 `device:list` 与目标设备对应的 `device:send` 授权。可选能力必须是本插件声明的具体能力。检查的是接收端授权，不要求发送端也获准使用被查询的能力。
- 网络等待由短期线程承担，原生宿主全进程最多并发 4 个检查。调用时建立 5 秒期限。拨号、等待对端、投递回调分别复核相关权限与配对。迟到和过期的回调可能被丢弃，组件需有自己的等待期限。
- `_synra.plugin.status.checked` 仅投给发起查询的运行实例。按请求、追踪 ID、设备及插件校验应答。组件收到一个状态或一个错误码。原有宿主间协议中的版本和摘要不进入这个回调，组件不能用它枚举远端插件。
- 每个实例仅保留最近一次查询。成功处理明确缺包的回调后，其请求 ID 最多可用于 120 秒内请求宿主确认。新查询、撤权、重新启用和配对变化会使旧结果失效。

| 组件看到的结果 | 含义 | 可请求同步确认 |
| --- | --- | --- |
| `missing` | 对端明确答复没有安装记录 | 是 |
| `awaitingConsent` | 已安装，尚未允许运行 | 否 |
| `disabled` | 已同意运行，当前停用 | 否 |
| `permissionRequired` | 已启用，缺少所查具体权限 | 否 |
| `enabled` | 已启用，所查权限满足或未指定 | 否 |
| 错误、超时、无结果 | 没有可用的状态结论 | 否 |

`enabled` 只描述配置。执行控制、输入或文件操作前仍要重新检查授权、配对、当前会话与操作范围。

## 两条前台路径

- GPUI 的插件管理页由用户直接选择设备。`Host::plan_sync_to` 在后台检查对端，确认页只读展示已锁定的目标。离开页面时释放等待中的任务和计划。确认后传输任务独立进行。
- 无页面测试组件的 `check` 保存当前设备和请求，`requestSync` 返回先前缺包的请求 ID。可信调用方通过 `Host::plan_plugin_sync` 请求计划，不能另传设备、路径或其他包。这个动作结果仅供夹具演示。[P3b 页面交互](./p3b-sync-verification.md)独立绑定视图会话和用户操作。

同一资料同时只允许一份计划。点击确认消耗该计划。打包前后复查当前修订、配对时间、路由和对端状态。发送时检查停止信号，并以 100 毫秒间隔复核授权，避免每个数据块都读取 SQLite。

## 包与传输边界

1. `plugin::export_authorized` 与组件加载复用校验。以安装记录核对原始清单、组件摘要、发布者与撤销列表。仅导出清单、声明的 Wasm 和对应签名，不遍历插件目录。`source.json`、临时文件、存储与设备配置留在本机。
2. 交互式传输要求接收方先返回匹配当前链路、追踪 ID、传输 ID 与块数的空进度位图。拒绝、超时、错误关联或伪造进度均不会开启发送。包提议须具备同步会话和对应元数据，包大小上限 96 MiB，最多 65,536 个块。
3. 接收端只在同意后创建临时目录。安装包使用固定文件名，远端提供的名称不可作为路径。接收后核对完整摘要。发送方只采信文件收据，不推断安装或启用结果。
4. 审核入口使用本机接收记录 ID。重新检查配对关系、文件长度、摘要，以及清单中的插件 ID 和版本。安装使用审核时保存的实际内容，提交前再次检查原配对。接收完成后替换文件、审核后解除配对和已有安装均有拒绝用例。

## 复测

在相邻的 `synra-core` 和 `synra` 工作区中使用相同的 SDK 与 CLI 修订。测试用临时资料，不操作日常配置。应用仓库中的 `--smoke-pair` 需要可绘制窗口的 Windows 桌面。

```powershell
# Core
cargo run --locked -p synra-wit-codegen -- --check
cargo test --locked -p synra-core --lib session::send
cargo test --locked -p synra-core --test plugin_status_answer --test plugin_status_exchange

# 原生 App
.\scripts\roundtrip.ps1
$env:SYNRA_SMOKE_DIR = Join-Path (Get-Location) 'target/render-pair'
cargo run --locked -p synra-desktop --features smoke -- --smoke-pair
```

## 交付与实测

| 仓库 | 修订 | 检查 |
| --- | --- | --- |
| Core | [d973479](https://github.com/synra-rs/synra-core/commit/d97347904fe578870cab97fa813f3b89cd34151b) | 生成代码一致，工作区 3,554 项通过，5 项忽略。12 项架构检查通过。构建矩阵通过 7 项，4 项未提供的组合跳过 |
| 原生 App | [19b9654](https://github.com/synra-rs/synra/commit/19b9654a827c221305b702a34a51aa48e884b50c) | 启用全部特性并包含忽略项，共 57 项通过。覆盖真实 SDK 回环及带签名插件同步 |
| Starter | [f34f055](https://github.com/synra-rs/synra-plugin-starter/commit/f34f055d659c75a2c9b2f33a72433c6edfedf0f5) | Rust 6 项通过 |
| Hotkey | [ee1d88d](https://github.com/synra-rs/synra-plugin-hotkey/commit/ee1d88d65510140a8889d9d1d90c3e4e92a4ebef) | Rust 4 项通过 |
| Touchpad | [6dddcaa](https://github.com/synra-rs/synra-plugin-touchpad/commit/6dddcaa9937c7a09466fc37bf4acabcf36717501) | Rust 25 项通过 |

额外执行 Core 的真实 SDK 组件测试、CLI 的 3 项真实工程测试及 Wasmtime 下 399 项宿主测试。三个独立仓库均更新 SDK、锁文件、CLI 工作流与开发说明，并通过本机及 Wasm 检查、Rust 1.88 检查、前端 lint、类型检查、测试、构建和 CLI 校验。

使用一次性测试密钥签名、验签并打包。`roundtrip` 组件 93,761 字节，5 个实际导入，Wasm SHA-256 为 `59c19e82c567d53ffea291ef111fd4ffe2be365b7d09633dfe6b325a1baea274`。原生宿主审核通过后可手动安装、激活、读取设备并撤权。Starter、Hotkey、Touchpad 仍携带 `ui.zip`，三者均在安装前被拒绝。工具链已对齐，业务界面尚未迁移。未发布任何测试包。

`--smoke-pair` 从真实窗口用键盘选择设备、取消、确认发送、接收反向请求、从历史记录进入审核并取消安装。`--demo 10000` 验证设备列表与搜索。生命周期测试运行 50 轮，第 10、30、50 轮的进程句柄、USER 和 GDI 计数分别稳定在 526、18、39。当前环境中 Explorer 托盘访问返回系统错误 5，托盘交互跳过，热键和无托盘回退路径通过。

Windows Release 构建通过。`synra-desktop.exe` 为 38,276,096 字节，SHA-256 为 `6b46122d39576e63b53d8de3c1e7ae7281ba92a8a243f917ea4532a0d0382340`。立即重复构建复用已有 Core 和桌面产物。本次仅核验本地构建，未分发可执行文件。

## 未完成

- 正式插件业务页面与跨窗口测试。测试组件已经覆盖页面发起、暂停和关闭。
- 普通附件的前台选择器与窗口生命周期。受控文件句柄及后台传输于[后续增量](./p3a-file-verification.md)单独验收。
- 物理设备间互通、移动端接收、网络切换与丢包、经过认证和加密的链路。
