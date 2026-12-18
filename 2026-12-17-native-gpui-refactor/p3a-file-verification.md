# P3a 一次性文件句柄与插件附件传输

2026-12-18 · Windows x86_64 MSVC · [插件协议](./p3-plugin-protocol.md#一次性附件句柄) · [对端检查及插件包同步](./p3a-peer-verification.md) · [验收](./verification.md)

## 宿主与插件的责任

插件决定何时发起业务、选择哪个目标、如何展示进度以及是否请求取消。宿主掌握前台交互、文件选择、目标核对、授权、配对、文件描述符、传输队列和接收确认。接收方在首页决定是否保存文件。收到普通附件不会触发安装或打开文件。

当前测试在两份隔离资料之间使用真实 WIT 组件和回环连接。测试用指定的临时文件代替系统对话框。本页记录宿主服务。插件视图和系统选框见 [P3b Windows 复测](./p3b-file-verification.md)。当前链路为明文，不能把设备 ID 当作经过认证的网络身份。

## 一次发送

1. 可信调用方核对插件当前修订、设备及用户操作，取得用户选择的普通文件。后台调用 `Host::approve_attachment(key, peer, path)`。禁止对插件提供的路径调用这个接口。
2. 宿主查验 `file:transfer:send` 和目标对应的 `device:send` 授权，检查配对、屏蔽及近期地址。打开文件，保存大小、修改时间、设备、地址和配对时间。拒绝目录、符号链接、欺骗性文件名及超出传输限制的文件。
3. 前台持有 `ApprovedFile`，只向原插件传递 `handle()`。关闭未提交的选择会释放打开的文件。句柄最多可用 120 秒。插件不能指定替换路径、文件内容或另一接收者。
4. 组件在当前激活实例调用 `transfer-send(handle)`。宿主复查授权版本、配对和地址，准入后消费句柄，立刻返回本地任务 ID。摘要、拨号和收发由后台工作线程承担。
5. 对端收到带 `waitForApproval` 的提议。只有用户同意且成功创建接收任务后，才返回与追踪 ID、传输 ID 及块数匹配的空进度位图。在此之前发起端可以撤回，接收端会移除待确认提示。等待期间不会写文件或占用传输记录锁。
6. 传输完成后由接收端核验完整摘要，发起端收到匹配收据才记录 `completed`。已确认的终态不可用后续取消请求改写。接收方拒绝或传输中止会清理未完成的接收目录。

## 组件契约

新 SDK 直接替换旧的 `transfer-send(kind, target, meta-json)`。宿主只接受规范的 UUID 字符串，并在进入具体能力实现前转为类型明确的选择 ID 或传输 ID。提交与取消属于有副作用的调用，在纯匹配阶段拒绝。

| WIT | 清单能力 | 返回 |
| --- | --- | --- |
| `transfer-send` | `file:transfer:send`，选择时还要求目标发送权限 | 隔离的任务 ID |
| `transfer-status` | `file:transfer:read` | `state`、`acknowledged`、`total`，后两项是字节数 |
| `transfer-cancel` | `file:transfer:send` | 接受取消请求，需另查终态 |

`queued` 包括摘要准备和拨号。`transferring` 包括等待对端决定、发送和校验。`cancelling` 表示已请求取消。终态为 `completed`、`failed`、`cancelled` 或 `unconfirmed`。零字节文件仍要等待同意及完整收据。任务读取不暴露路径、设备地址、远端任务 ID 或原始错误字符串。

别的插件即使获得同样的能力并猜中 ID，也不能消费该选择、查看状态或取消任务。重新启用后旧修订的任务同样不可访问。任务在宿主进程内保留，重开视图需提供原 ID。跨进程重启及断点续传不在此次验证范围内。

## 发送端如何处理回执丢失

2026-12-19，[Core 发送状态](https://github.com/synra-rs/synra-core/blob/bc20092d8627b81c0e032743899ddcc605e9c9db/crates/synra-core/src/session/send/prepared.rs)以完成消息是否已经发出划分结果。普通文件和插件同步共用该判断。传输进度仍然只反映对方已确认的分块。

| 触发时机 | 发送端结果 |
| --- | --- |
| 最后一块已经确认，完成消息尚未发出，本机用户取消 | `cancelled`。接收方尚不能提交文件 |
| 完成消息已发出，对方明确中止 | 按匹配的中止原因报告取消或失败，保存失败仍为 `failed` |
| 完成消息已发出，本机取消等待、丢失回复、超时、摘要或任务编号不匹配 | `unconfirmed`。先核对对方收件箱，避免重复发送 |
| 最终回执中的任务编号和摘要均匹配 | `completed` |

[宿主发送任务](https://github.com/synra-rs/synra/blob/ec5fe38d1853dbb4a21973397044f079853caae5/crates/host/src/live/attachments/worker.rs)在摘要准备、等待同意、发送和等待回执期间定期核对绑定设备的发现地址、配对和插件修订。地址过期或改变时不重拨，不继承旧授权。若完成消息已经发出，按表中规则处理。不会向插件暴露路径或网络错误详情。

[Starter 0.2.10](https://github.com/synra-rs/synra-plugin-starter/commit/e2793bad456ae6fad9131eedb61262acae74c291)把 `unconfirmed` 作为终态，在文件发送记录提示核对收件箱。已用[双宿主与 TCP 中继](https://github.com/synra-rs/synra/blob/ec5fe38d1853dbb4a21973397044f079853caae5/crates/host/src/live/tests/starter/files/receipts.rs)分别验证以下情形，未使用真实网卡切换。

- 空文件已保存，中继暂扣最终回执，保持发送方连接打开。此时点取消，再打开插件页面仍显示「未确认送达」，接收方只有一份文件。
- 两块文件的首个非零进度被暂扣。重新发现对端的不同监听端口后，原发送任务失败。断开中继后对端无可用文件，旧接收请求无法再次批准。

## 保存和回执顺序

2026-12-19，修正了原生接收端在文件移入收件箱之前就回复成功的问题。接收顺序调整沿用原协议消息。上文的新增发送终态需要插件更新展示。

1. 接收方同意后，宿主在收件箱内分配私有临时目录。收件箱已有同名普通文件或符号链接时停止，不沿链接写入。没有批准就不创建临时文件。
2. [Core 接收流程](https://github.com/synra-rs/synra-core/blob/ce008a2aa733902973651676240e208eea9322a7/crates/synra-core/src/listener/attachment.rs)验证分块和整体摘要。最后同步一次文件数据，捕获延迟写入错误。关闭文件句柄后才交给宿主处理。分块进度达到 100% 时仍可能失败。
3. [宿主保存](https://github.com/synra-rs/synra/blob/1b83e81a7fe215ecf738013de5f4634f48c9bdda/crates/host/src/live/transfers/receive.rs)将普通附件所在目录改名为 `received-<请求编号>`。插件包单独保留，仍需用户审核。保存成功后，Core 才发送最终摘要回执。发送方仅在收到并核对回执后报告送达。
4. 保存失败时清理本次临时目录。对端只能收到通用 I/O 中止或连接失败。本机记录区分空间不足、写入被拒和其他保存失败，不包含原始错误字符串。保存成功后若回执丢失，本机保留文件，发送方先联系对方核实再重试。
5. 此处验证到操作系统接受文件同步和目录改名。突然断电后的目录持久性、真实限额卷和受限账户仍需独立验证。

| 定向复测 | 已见结果 |
| --- | --- |
| [Core 内存连接](https://github.com/synra-rs/synra-core/blob/ce008a2aa733902973651676240e208eea9322a7/crates/synra-core/src/listener/attachment/publication.rs) | 保存回调内尚无成功回执。注入空间不足和写入被拒只收到 I/O 中止。Windows 只读文件实测写入被拒，内容保留。对方在保存后断开，文件仍在。 |
| [双宿主](https://github.com/synra-rs/synra/blob/1b83e81a7fe215ecf738013de5f4634f48c9bdda/crates/host/src/live/tests/transfers/storage.rs) | 预占最终目录，真实改名失败。旧内容保留，未产生收件提醒、可打开文件或成功回执。新请求重试后逐字节一致。 |
| [移动绑定](https://github.com/synra-rs/synra/blob/1b83e81a7fe215ecf738013de5f4634f48c9bdda/crates/mobile-ffi/src/tests/attachments.rs) | 收件箱被同名文件占用，移动端报告保存失败。复测普通附件重启后另存、拒收、撤权与插件同步。 |

## 资源与性能

- 每份资料最多保留 16 个待提交的选择。同时发送上限为 4，单个插件另受当前引擎配额 `max_open_transfers` 约束。准入和消费在同一次加锁中完成。最多保留 68 条活动及历史任务，优先淘汰最早的终态。
- 每个数据块至多 256 KiB，最多 65,536 块。按当前块大小计算，所选文件上限为 16 GiB。这里记录协议和实现上限，尚未在该尺寸做实测。
- 传输持有原始文件描述符。选定的附件分块扫描，保留整体 SHA-256 和每块 32 字节摘要，块摘要最多约 2 MiB。后续读取及重传重新核对该块。这个取舍增加了哈希计算，避免按路径反复打开文件、创建完整临时副本或把文件内容传给 Wasm。
- 原生宿主复用 Core 的 `TransferLifecycle`、发送窗口、重传与收据检查。取消在准备和发送阶段均可观察。复查配对和授权的周期为 100 毫秒，单次拨号超时上限为 2 秒。进入传输后空闲期限为 120 秒，总期限为 30 分钟。

## 复测

```powershell
# Core
cargo test --locked -p synra-core --lib transfer::
cargo test --locked -p synra-plugin-host --features wasm-runtime
cargo test --locked -p synra-plugin-sdk -p synra-wit-codegen

# 原生 App
.\scripts\roundtrip.ps1
```

核心用例覆盖路径替换后仍读取原文件、原地改写后拒绝发送变动块、长度不符及扫描取消。组件用例位于 `crates/host/src/live/tests/plugins/roundtrip/files.rs`。测试使用 `sendFile`、`fileStatus`、`cancelFile` 三个普通插件动作，不依赖宿主识别测试插件名。

### 双端验证结果

| 场景 | 实测结果 |
| --- | --- |
| 两个插件持有相同的能力 | 另一插件不能用原插件的句柄发送、查进度或取消。合法插件仍可提交一次，同一 ID 二次提交失败 |
| 提交大于一个发送窗口的中文文件 | 等待同意时已确认字节为零。接收内容一致，终态字节数等于源文件长度，迟到的取消不改写结果 |
| 插件主动取消 | 对端提示消失，旧的接受按钮失效，没有收件箱残留 |
| 目录、原始路径、释放句柄、未知设备、解除配对 | 发送前拒绝，对端没有收到请求 |
| 发送中撤权后重新启用 | 对端关闭待确认任务，新修订不能查询旧任务或消费旧选择 |
| 仅获其他设备的发送权限 | 无法签发该目标的选择 ID |
| 零字节文件 | 拒收后未创建文件。再次发送并同意后，双方才显示完成 |

原生工作区启用全部特性并包含忽略项，共 63 项通过，其中 6 项是新增的真实附件场景。万条设备预览、双端 GPUI 配对和插件包同步回归通过。窗口生命周期跑满 50 轮。当前环境无法操作 Explorer 托盘，回退路径通过，托盘用例仍跳过。

Core 工作区通过 3,559 项，5 项忽略。Wasmtime 宿主通过 401 项，WIT 生成物一致。12 项架构检查通过，构建矩阵通过 7 项，另 4 项未提供的组合按项目设置跳过。真实 `roundtrip` 组件共 8 个导入，97,079 字节，Wasm SHA-256 为 `cfc4cacf51e614f0930ca1e30257c7ffdb2dd5a53307b4e4803f4f11920dc2b9`。

### 对应版本及构建

| 仓库 | 提交 | 验证范围 |
| --- | --- | --- |
| Core | [6e7cdf7](https://github.com/synra-rs/synra-core/commit/6e7cdf713364562f80884df0e8220215d34065d3) | 文件句柄、WIT 和分块传输 |
| 原生 App | [a56fb70](https://github.com/synra-rs/synra/commit/a56fb702885ae5dcb73a61b0fba09a0522075500) | 选择、授权、进度、取消及双端测试 |
| Starter | [aa3fc8f](https://github.com/synra-rs/synra-plugin-starter/commit/aa3fc8f9cf0f993ba4604332d49fb0cdbe8fc19e) | Rust 6 项通过 |
| Hotkey | [13aacb5](https://github.com/synra-rs/synra-plugin-hotkey/commit/13aacb503dfe097ef35cc5b81e84f8ff3207ec7d) | Rust 4 项通过 |
| Touchpad | [0795c3b](https://github.com/synra-rs/synra-plugin-touchpad/commit/0795c3ba81c65a15236cbe424259286deb08625f) | Rust 25 项通过 |

三个独立插件均将 SDK、锁文件及 CI 安装的 CLI 对齐到同一 Core 修订。通过本机和 Wasm 的 Clippy 与 Rust 1.88 检查、前端 lint、类型检查、测试、构建和 CLI 校验。Core 另通过 1 项真实 SDK 组件测试和 3 项 CLI 工程测试。

本次使用一次性测试密钥为四个包签名并验签。纯 Wasm 的 `roundtrip` 可在原生宿主内安装、激活、读取列表和撤权。另三个包仍含 `ui.zip`，均在安装前被拒绝。测试密钥已清理，未发布测试包。

Windows Release 构建的 `synra-desktop.exe` 为 38,403,584 字节，SHA-256 为 `cb3b1771a77e0fdf8c5f0bb215523ea5873375170309e22fdc5f5da94c2b745f`。立即重复构建复用了 Core 和桌面产物，耗时 1.63 秒。

## 后续验收

- P3b 使用 GPUI 的系统对话框绑定当前用户动作和视图会话。覆盖取消、选择过程中改变目标、关窗、重开及过期响应。
- P5 在手机端验证文件访问授权、后台限制和中断。单独测量慢盘、大文件、弱网、重传、取消耗时与内存峰值。
- 在完成设备认证和加密前保持测试范围，普通文件、插件包及控制事件的安全验收分别记录。
