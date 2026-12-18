# P3b 从插件页面请求跨设备同步

[总览](./README.md) · [插件协议](./p3-plugin-protocol.md#对端检查与同步确认) · [宿主管理入口](./p3a-peer-verification.md) · [自动刷新](./p3b-refresh-verification.md)

2026-12-18，Windows x86_64，两个独立资料通过回环网络配对。发送端运行 `@acme/roundtrip`。接收端没有这个插件。当前范围只涉及向一台设备发送已安装的同一个插件包。

管理页和插件窗口已共用[发送前核对界面](./p3b-file-verification.md#发送前核对)，确认区域的未加密提醒和操作按钮保持可见。

## 桌面端何时取消确认

[桌面端复核](https://github.com/synra-rs/synra/blob/b6c8f9cb53f153d834d50a62e4a5df565fb966d4/crates/desktop/src/workspace/plugins/review.rs)同时服务管理页和[独立插件窗](./g4-plugin-windows.md)。管理页按当前选中插件和目标设备生成计划，插件窗只允许当前页面提交已经指定目标的计划。两处都检查运行状态、插件 ID、授权修订、包版本、目标 ID、设备名称和当前可达性。管理页等待查询结果期间也跟踪所选设备。

发现不再匹配时丢弃计划、确认编号与计时器。待返回的管理页查询不能再打开确认，插件窗会重读页面。即便设备重新上线、插件重新启用，也需要重新检查后再确认。桌面投影只能处理它观察到的变化。实际发送前和传输中仍由宿主检查地址、配对时间、权限和期限。

[实窗故障注入](https://github.com/synra-rs/synra/blob/b6c8f9cb53f153d834d50a62e4a5df565fb966d4/crates/desktop/src/smoke/plugins/changes.rs)沿用 [G4 复现命令](./g4-plugin-windows.md#在原生应用仓库复现)，仅需往返组件。对端保持在线，分别在管理页模拟源插件停用、插件窗模拟收件设备离线。恢复原投影并重放旧确认，不启动任务。重新查询后合法确认仍能交付，接收端保持未安装。真实断网与地址切换需另验。

## 一次同步的决定权

| 步骤 | 谁做决定 | 如何验证 |
| --- | --- | --- |
| 选择设备并检查 | 用户点击插件提供的“检查对端插件” | 测试组件按本次展示顺序保存目标。宿主从当前调用取插件身份，检查配对、授权和地址 |
| 显示同步入口 | 插件核对其私有回调中的设备和请求 ID | 只有明确的 `missing` 才显示“同步插件…”。事件触发重读，无需手动刷新。超时和网络错误不得当作缺包 |
| 请求确认 | 用户再点一次，插件返回 `ViewEffect::request_sync(ticket)` | 宿主只接受原页面普通按钮交互中发起的查询，核对送达记录。插件不能附带目标、路径或包 |
| 发送 | 宿主展示插件 ID、版本、设备名、设备 ID 与未加密警告，由用户确认 | 默认焦点按 Enter 不发送。Esc 返回原插件页面并保留计数。重试需要重新查询 |
| 收包 | 接收端用户单独同意 | 接收前任务为 `Pending`，接收字节数为 0。接收后为 `Received`，安装列表中仍没有该插件 |

## 协议和生命周期

- `view-effect` 从枚举变为变体，新增 `request-sync(list<u8>)`。Wasmtime 在复制前检查长度为 36，再校验 UTF-8、UUID 及其规范拼写。成功调用即便解析失败也执行 `post-return`。旧组件需要使用同一版 SDK 和 CLI 重建。
- 宿主只在同步执行当前 `interact` 的线程上捕获查询编号，后台网络线程只负责结果。只有无附件的普通按钮成功返回 `refresh` 或 `unchanged` 才保存本次查询。携带查询和请求确认的同一次调用不能打开确认。无页面动作的回执也不能在页面复用。
- 第二次交互消耗本页的查询编号。宿主校验当前插件修订、可见期间、最新缺包回执和目标，再读取组件树。只有新页面成功发布才展示确认。页面只持有自己的状态，确认计划以弱引用检查来源，不延长页面寿命。
- 从回执交付起最多 120 秒，打开确认不会重置期限。刷新确认所属页面、挂起再恢复或关闭后，旧计划不能发送。确认期间的后台重读延后处理。挂起丢弃待确认计划，恢复时重新读取页面。
- 归档、拨号和发送在后台进行。确认后仍会核对本地包、目标和对端缺包状态。发送期间沿用计划的截止时间，周期性检查页面、授权和配对。已经送达的包不能通过关窗撤回。

## 复测

在 `synra-native` 仓库执行。测试使用临时资料，普通文件用例以受控文件代替系统选框结果。

```powershell
$oldGuest = $env:SYNRA_ROUNDTRIP_WASM
$oldOutput = $env:SYNRA_SMOKE_DIR
try {
    .\scripts\roundtrip.ps1 -GuestOnly
    $env:SYNRA_ROUNDTRIP_WASM = (Resolve-Path fixtures/roundtrip/dist/plugin.wasm).Path
    cargo test --locked --workspace --all-features -- --include-ignored --test-threads=1
    if ($LASTEXITCODE) { throw 'tests' }
    $env:SYNRA_SMOKE_DIR = Join-Path (Get-Location) 'target/render-pair'
    cargo run --locked -p synra-desktop --features smoke -- --smoke-pair
    if ($LASTEXITCODE) { throw 'pair smoke' }
} finally {
    $env:SYNRA_ROUNDTRIP_WASM = $oldGuest
    $env:SYNRA_SMOKE_DIR = $oldOutput
}
```

查看 `view-missing.png` 和 `view-sync.png`。前者显示缺包与同步入口。后者由宿主替换整个插件内容区，只有取消和确认发送两个操作。宿主回归用例位于 `crates/host/src/live/tests/plugins/roundtrip/status/sync/views.rs`，实窗用例位于 `crates/desktop/src/smoke/plugins/surface/sync.rs`。

## 验证记录

| 范围 | 结果 |
| --- | --- |
| [Core e598589](https://github.com/synra-rs/synra-core/commit/e59858961d221b0bb60b8217f1abdf8bc4d5b48a) | 工作区 3,571 项通过、5 项忽略。WIT 生成检查、Clippy、12 项架构检查通过。构建矩阵通过 7 项、跳过 4 项。真实 Rust 客体和 Wasmtime 覆盖合法、超长及格式错误的查询编号 |
| [App 272af62](https://github.com/synra-rs/synra/commit/272af62630f08babdb31478f7d142868f0d9e755) | 格式和 Clippy 通过。含依赖真实组件的用例，桌面 8、宿主 67、UI 3，共 78 项通过。覆盖新旧查询隔离、动作回执拒绝、暂停后拒绝旧查询、已发布确认被刷新或关闭撤销 |
| GPUI 实窗 | 10,000 条记录演示和双宿主回环通过。连续两次查询，第一次取消，第二次发送。送达后原组件计数保持为 1。解除配对后移除设备操作 |
| Windows 生命周期 | 50 轮。第 10、30、50 轮进程句柄、USER、GDI 均为 526、18、39。快捷键、唤醒和无托盘退出通过。Explorer 返回系统错误 5，跳过真实托盘验证 |

首次执行 Core 工作区测试时，设备发现用例 `the_callback_is_given_a_device_that_only_announced_itself` 在首次读取时没有观察到本机 UDP 消息。单独运行同组 3 项通过，用两个测试线程重跑全量通过。未修改发现逻辑，原因未确定。

[Starter 454cbf1](https://github.com/synra-rs/synra-plugin-starter/commit/454cbf1ab7f96a8bd2c1542d978b633638e98db8)、[Hotkey 9f3147e](https://github.com/synra-rs/synra-plugin-hotkey/commit/9f3147e40460d40a0f7ba747ae4f531b1afbc6f0)、[Touchpad 0289887](https://github.com/synra-rs/synra-plugin-touchpad/commit/0289887272ef62fd07087703efa0fc0f388f4c2b) 已同步 SDK、锁文件和 CI 使用的 CLI。Rust 测试分别通过 6、4、25 项。Rust 1.88、Wasm、旧页面检查和测试、构建、验包通过。连同测试组件共四包使用一次性密钥签名、验签和打包，未发布。三个独立插件仍含 `ui.zip`，尚不能在原生宿主安装。

- `roundtrip` 为 111,160 字节，8 个实际导入，SHA-256 为 `1d3a34938130427be51c0faa734ddc765b0df767b77f212bf8b485ab07dbb628`。
- Windows Release 为 38,674,432 字节，SHA-256 为 `061a7cd54d5167b36e82538964d9979b27f74fb232a096b9f91a51aea3027ce6`。构建元数据指向上述 Core 提交，工作树标志为干净。重复构建复用 Core 和桌面产物，用时 0.98 秒。

## 同一设备重新确认

[App 934ed50](https://github.com/synra-rs/synra/commit/934ed50578bddbceb1c7a2fb1e5b46af14ce1615) 把[文件发送](./p3b-file-verification.md)和同步的确认编号、有效期任务放进同一个 GPUI 类型。管理页先取消，再选中相同目标，回放上次确认后仍停在新确认页。双宿主实窗验证对端此时没有插件传输，明确确认后才收到包。设备快照决定能否显示和执行发送操作，实际发送前仍由宿主校验配对和目标。

## 发送结果

2026-12-19，[宿主判定](https://github.com/synra-rs/synra/blob/cf9f09c0f8b2b4849a3dac169ec28b85071485fb/crates/host/src/live/sync/failure.rs)供桌面和 Android 共用。结果只说明本次插件包的传输状态。安装、授权与启用仍需接收方分别决定。

| 发送端提示 | 条件 | 下一步 |
| --- | --- | --- |
| 未发送 | 确认已失效，或打包、复查安装状态、连接失败 | 检查插件状态和目标，重新确认 |
| 传输中止 | 发出完成消息前中断，或对方明确报告校验或保存失败等错误 | 检查设备和插件状态后再试 |
| 对方拒收或取消 | 收到匹配本次传输的拒绝或取消通知 | 尊重接收决定，不自动重发 |
| 未确认送达 | 完成消息已发出，随后丢失最终回执、取消等待、超时或回执无法通过校验 | 先核对接收记录，避免重复发送 |
| 已送达 | 收到匹配本次传输和摘要的最终回执 | 对方可从接收记录中审核安装 |

[双宿主回环](https://github.com/synra-rs/synra/blob/cf9f09c0f8b2b4849a3dac169ec28b85071485fb/crates/host/src/live/tests/plugins/roundtrip/status/sync/interruption.rs)在接收方等待确认期间分别停用并移除源插件、注入离线、改动发现端口。发送中止，临时包已清理，接收方收到 0 字节，旧请求无法批准或送审。已验证正常送达、明确拒收、旧授权、文件篡改和移动绑定的处理。

后续与普通附件共用 [Core 回执判定](./p3a-file-verification.md#发送端如何处理回执丢失)。已用实际 Starter 包、两份隔离资料和 [TCP 中继](https://github.com/synra-rs/synra/blob/ec5fe38d1853dbb4a21973397044f079853caae5/crates/host/src/live/tests/starter/files/receipts.rs)验证下面两项。

- 对端已收到数据，中继暂扣第一个非零进度。通过回环重新发现不同端口，保持原套接字打开，发送方仍能中止。关闭连接后接收方没有可送审的文件。
- 对端已保存插件包，中继截获最终回执后断开。发送方提示未确认送达。接收端仅有一份插件包，未自动安装。点击审核可读取正确的插件标识。

真实设备切换网络、系统后台限制和断网恢复仍需复核。

## 待验证

当前确认面板只面向单设备，不支持版本升级或批量分发。跨窗口撤权、真实托盘、物理设备间互通和移动端接收仍需验证。连接尚未加密，限可信环境测试。同步确认不代表 P3 已整体签收。
