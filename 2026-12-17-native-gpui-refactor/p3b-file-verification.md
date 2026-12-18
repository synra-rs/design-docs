# P3b 由宿主确认插件发起的文件发送

[重构总览](./README.md) · [插件协议](./p3-plugin-protocol.md) · [传输服务](./p3a-file-verification.md) · [首次实窗验证](./p3b-wasm-verification.md)

2026-12-18，在 Windows 上运行真实 Wasm 组件和两个隔离资料的 Synra 宿主。通过 GPUI 操作插件页面，接收端批准后保存文件，再从插件页面读取已确认字节数。网络限本机回环，当前明文连接不能证明远端身份。仅可在可信环境用测试文件复测。

## 发送前核对

2026-12-19 · [App 0990e1c](https://github.com/synra-rs/synra/commit/0990e1c971b85fb2e9bc4b7cc5e26b995a0ad181)。桌面附件和插件包采用[同一套宿主确认界面](https://github.com/synra-rs/synra/blob/0990e1c971b85fb2e9bc4b7cc5e26b995a0ad181/crates/desktop/src/screen/plugins/outgoing.rs)。展示设备名和完整 ID，普通附件还展示请求插件、文件名和大小，插件包展示插件 ID 和版本。详情可以滚动，未加密提醒与决定按钮留在可见区域。设备不可用时隐藏发送按钮。确认内容由宿主填写，插件不能修改。

- 在主窗口插件管理页和独立插件窗口中，用 Page Down、Page Up、Home、End 阅读详情。每次确认单独保存滚动位置，翻页不触发发送。先取消，再从插件页重新发起，确认详情从头显示。
- [350 × 330 的 GPUI 布局测试](https://github.com/synra-rs/synra/blob/0990e1c971b85fb2e9bc4b7cc5e26b995a0ad181/crates/desktop/src/screen/plugins/outgoing/tests.rs)用英文和长详情复核可见范围。与旧确认重放和安装审核回归合计 3 项通过。该尺寸用于组件，不代表应用窗口最小尺寸。
- 运行 [G4 双宿主场景](./g4-plugin-windows.md#在原生应用仓库复现)。真实 Wasm 插件使用临时文件。翻页后直接按 Enter 没有发送，取消、目标变更和旧按钮重放未产生新任务。重新确认后接收端同意，附件逐字节一致，插件包接收后未自动安装。本轮未重复系统选框操作。
- [Android 复测](./p5-sync-release-verification.md#移动端发送确认)另列。两端仍通过明文连接传输，限可信网络与非敏感内容。

## 独立窗口补测

[独立插件窗](./g4-plugin-windows.md)和[同步确认](./p3b-sync-verification.md#桌面端何时取消确认)共用收件方复核。设备离线、改名、配对或屏蔽状态变化导致原目标不再匹配时，窗口丢弃文件选择并重读页面。测试仅修改窗口收到的设备名称，恢复原名再点击旧确认不能发送。重新选取后收件端明确同意，逐字节比对通过。上述改名回归注入临时路径。真实 Windows 选框另测如下。

## Windows 系统选框

2026-12-18 在 Windows 图形会话运行[选框脚本](https://github.com/synra-rs/synra/blob/642288d4dfd80d19c66db8ed19d7a659e1485497/scripts/windows-picker.ps1)。在原生 App 根目录使用 PowerShell 7.4 或更新版，先运行 `.\scripts\roundtrip.ps1 -GuestOnly`，再运行 `.\scripts\windows-picker.ps1`。第二步构建测试宿主，打开四次 Windows 选框。UI 自动化限定本次启动的进程、对话框类型、确认按钮文字和控件类型。无需人工操作。

| 场景 | 验证结果 |
| --- | --- |
| 取消 | 点击 Windows 取消按钮，未出现文件确认，旧点击失效，刷新后可重新选择。 |
| 到期 | 测试将单次选框等待缩至 4 秒，不操作选框，宿主结束等待，Windows 关闭选框。正常构建使用授权剩余时间，选框和确认合计最多 120 秒。 |
| 选择并发送 | 选择测试目录内的「旅行清单.txt」。原生面板先核对目标和文件，按 Enter 不会直接发送。接收方批准前接收量为零。通过后内容一致，插件页面自动回读本次任务的送达状态。 |
| 关闭与重开 | 观察到 Windows 选框后调用插件窗的关闭路径。旧选框退出后重开插件，新页面从初始状态开始。解除配对后目标消失。 |

主窗、插件窗均为隐藏的真实 GPUI 窗口。测试补发激活通知并驱动键盘操作，系统选框使用 Windows 本身的可见窗口。GPUI 取消等待与系统实际销毁选框之间存在时间差，测试在下一步操作前等待系统窗口消失。日志和截图保存在本次运行的 `target/picker-<GUID>`。另跑 10 项真实 Wasm 文件用例，覆盖单次授权、任务回读、取消、撤权与插件隔离。

## 宿主和插件各负责什么

1. 插件读取已配对设备，选择希望展示的目标。示例最多展示八台在线设备。每个文件按钮只携带设备 ID 和绑定 `attach`。宿主决定控件样式与“选择文件…”文案。
2. Core 在 Wasmtime 读取目标前检查长度，要求 36 字节规范 UUID。组件树还须通过节点、层级、文字、事件名和清单绑定校验。普通按钮无法直接触发文件交互。
3. 前台消费本次点击，冻结旧按钮。在后台检查当前插件修订、`device:list`、`file:transfer:send`、目标设备发送权限及有效配对，记录配对时间和在线地址。选择、确认和实际提交共用 120 秒期限。
4. 仅系统选框能提供路径。宿主在后台打开普通文件，保留文件描述符及大小、修改时间。确认页暂时取代组件树，显示请求插件 ID、配对记录中的设备名称与 ID、文件名和大小。此时文件还没有登记到组件可用的句柄表。
5. Esc 取消并重读页面。切换插件或离开页面会取消请求，释放未提交的选择。超时释放文件并提示重新选择。失效的页面、旧响应、不同按钮或已变更的配对不能消费本次选择。
6. 确认后，插件工作线程再次核对页面、节点、接收方与授权。仅本次 `interact` 收到 `attachment`，插件调用 `transfer_send` 换取任务 ID。回调结束即回收剩余句柄。文件内容、绝对路径和网络地址均留在宿主。
7. 宿主管理已经提交的传输。接收端批准后才发送文件内容。插件可凭 `file:transfer:read` 查询进度，示例在手动刷新时显示最近一次发送的回执。关闭页面后示例不保留任务 ID。

## 验证结果

| 范围 | 观察 |
| --- | --- |
| Core | [ea73364](https://github.com/synra-rs/synra-core/commit/ea73364308c060f7f5e89fdad76b2e2c6e7e5e8b)，工作区 3,570 项通过、5 项忽略。12 项架构检查通过。构建矩阵 7 项通过、4 项跳过。另测 Wasmtime 401 项、SDK 实例 2 项、CLI 3 项 |
| App | [5773594](https://github.com/synra-rs/synra/commit/5773594808ece4ebc8918afdac79bc517ace9228)，全特性含忽略项，桌面 8、宿主 59、组件 3，合计 70 项通过。格式和 Clippy 通过 |
| 异常退出 | 分别用全新 Wasmtime 实例触发指令预算耗尽、墙钟超时和陷阱。应用测试触发交互陷阱后旧页面立即失效，新页面拒绝旧按钮。故障实例丢弃后不向替代实例补发关闭事件 |
| 文件与撤权 | 取消、刷新、关闭重开、撤销插件授权、选完文件后解除配对均阻断旧选择。双宿主比较多块文件全部内容并读取完成状态 |
| GPUI 实窗 | 10,000 条设备演示与双宿主实窗通过。键盘点击文件按钮，未聚焦确认时回车不会发出请求。Esc 取消后重选、确认、接收并逐字节比较。刷新显示“已送达 · 27 / 27 字节”。刷新前焦点回到页面，Esc 可返回详情 |
| 窗口生命周期 | 50 轮，第 10、30、50 轮进程句柄、USER、GDI 均为 544、18、39。真实 Explorer 托盘受限，系统错误 5。快捷键、无托盘回退及隐藏窗口唤醒通过 |

三个独立插件同步 SDK、锁文件与 CI 使用的 CLI。Rust 测试通过 [Starter 6 项](https://github.com/synra-rs/synra-plugin-starter/commit/a83935327297743ef84475867d22a40796b9ca94)、[Hotkey 4 项](https://github.com/synra-rs/synra-plugin-hotkey/commit/37e5260114b3a557db847ffa63d79547639b2efa)、[Touchpad 25 项](https://github.com/synra-rs/synra-plugin-touchpad/commit/04be1a16e73c400126c57080f863abdfc7238c36)。Rust 1.88、Wasm、旧页面检查、测试、构建和验包均通过。三个包仍含 `ui.zip`，无法作为原生插件安装。连同测试组件共四包已用临时密钥签名、验签和打包，未发布。

| 产物 | 字节 | SHA-256 |
| --- | --- | --- |
| `roundtrip/plugin.wasm`，8 个实际导入 | 107,574 | `6fc3a5a20d43e23fd07b63689d2d39053c07cccfa9dd8894de4933756b3813c3` |
| `synra-desktop.exe`，Windows Release | 38,623,744 | `f9aba83b27598c4a9f7bdbc15c355c5fdfcc6f7bd25db229e06c398c036cf798` |

## 同一目标重新选择

[App 934ed50](https://github.com/synra-rs/synra/commit/934ed50578bddbceb1c7a2fb1e5b46af14ce1615) 的双宿主实窗回归在取消后再次选择同一文件和设备，主动调用上次的发送和取消处理函数。两次旧操作都保留新确认，直到用户确认本次选择才在对端收到文件，并逐字节核对。每次确认有独立编号，超时任务随确认释放，迟到的超时回调同样要核对编号。设备读取失败、对端离线、解除配对或被屏蔽时不提供发送操作。

## 复测步骤

在原生 App 仓库新开的 PowerShell 会话中执行。Core 使用上表版本。自动化只对仓库测试组件授权，系统选框返回值由测试目录中的临时文件代替。

```powershell
.\scripts\roundtrip.ps1 -GuestOnly
$env:SYNRA_ROUNDTRIP_WASM = (Resolve-Path fixtures/roundtrip/dist/plugin.wasm).Path
$env:SYNRA_SMOKE_DIR = Join-Path (Get-Location) 'target/render-pair'
cargo test --locked -p synra-host --all-features views:: -- --include-ignored --test-threads=1
if ($LASTEXITCODE) { throw '视图测试失败' }
cargo run --locked -p synra-desktop --features smoke -- --smoke-pair
if ($LASTEXITCODE) { throw '实窗测试失败' }
```

查看输出目录的 `view-file.png` 和 `view-receipt.png`。自动化断言同时核对接收端保存的内容和发送端组件的回执。

## 仍需实测

- Windows 选择长文件名、对话框打开时关闭整个主窗、确认页停留超过实际的 120 秒，以及屏幕阅读器对接收方和文件名的播报。
- 跨机传输与移动端系统选择器。按 ADR-025，当前明文链路不验证对端身份。
- [后续验证](./p3b-refresh-verification.md)已覆盖后台事件合并刷新与文件回执自动显示。P3b 仍需由插件页面申请同步确认、统一输入组件和原生插件脚手架。P4 再按实际业务迁移独立插件。
