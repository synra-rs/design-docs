# P3b 从 Wasm 组件到 GPUI 窗口

2026-12-18 · Windows x86_64 MSVC · [插件协议](./p3-plugin-protocol.md) · [本地树校验](./p3b-view-verification.md) · [验收表](./verification.md)

已安装的 `@acme/roundtrip` 组件在自己的 Wasm 实例里维护计数，GPUI 使用宿主提供的按钮、文字和状态组件显示页面。真实窗口通过键盘完成打开、点击、更新、关闭和重开。`--demo` 的本地计数器仍可独立使用。

本文记录 P3b 的首个真实页面。后续开发使用[视图协议 1 和当前依赖](./p3b-protocol-verification.md)。当时 Starter、Hotkey、Touchpad 的业务界面尚未切换。此次没有验证移动端、经过认证的跨机通讯或第三方插件上线条件。

## 开发者如何接入

1. 使用下表中的同一 Core 修订构建 CLI 和 SDK。已有二进制缺少 `views` 导出，需要重新构建。当前未发布，WIT 包名和版本保持 `synra:plugin@1.0.0`。安装前会检查实际导出及签名。
2. 清单中保留 `runtime.headless`，增加 `runtime.view`。例如 `{"protocol":1,"entry":"counter","bindings":["increment"]}`。本地绑定名使用清单动作的字面量规则，允许 0 至 64 个不同名字。无需把按钮操作注册为外部可调用的 action。禁止同时声明旧 Web UI 或页面。
3. 实现 `synra_plugin_sdk::views::Guest`，用 `synra_plugin_sdk::export!(Guest, views)` 导出。组件内的状态需要跨调用保留时声明 `stateful: true`。后台插件仅用 `export!(Guest)`，SDK 提供返回 `unavailable` 的视图入口和空的关闭操作。
4. 在 `open` 核对入口，按宿主提供的公开 ID 初始化状态。在 `read` 返回树。使用 `ViewNode::column/text/status/button` 构造节点。按钮绑定在当前入口声明过的名字。参考 [Rust 示例](https://github.com/synra-rs/synra/blob/572b835173e8a6c32025fb875558220df939b68c/fixtures/roundtrip/src/view.rs)。
5. 在 `interact` 核对 ID、节点与事件，决定更新内容、返回 `refresh` 或 `unchanged`。关闭时释放本地状态。停用和撤权可能直接回收实例，不能依赖 `close` 一定执行。

## 调用链

| 层次 | 已实现行为 |
| --- | --- |
| 桌面 | 仅为安装、已运行且声明入口的插件提供“打开插件”。页面嵌入详情区域，宿主保留插件身份、刷新和返回控件。Esc 离开，Tab 移动焦点 |
| `synra-host` | 页面请求与管理操作进入同一有界队列。每个插件只允许一个打开的会话，整个宿主上限为 16 个。首次读取失败回收预留。UI 异步等待结果 |
| Core | `Work::View` 复用当前插件实例、执行上下文、跟踪 ID、燃料、时限及内存配额。只有 `interact` 可请求具有外部效果的宿主调用，仍要通过能力门控 |
| Wasmtime | 按 WIT 类型调用。视图返回值先以 `WasmList` 读取长度，限量复制后调用 `post_return`。嵌套内容被拒绝时也完成清理 |
| 视图验证 | `synra-plugin-api::view` 定义共享输入类型和预算。`synra-plugin-ui` 检查结构、控件和本地事件。工作线程与渲染侧共享不可变的 `Arc<View>` |

一次点击先冻结当前控件。工作线程复查插件修订、运行许可、会话对象、树修订和节点，从自己的快照解析事件名。当前每次发布只接收一次激活，树修订同时用作请求号。即使组件返回 `unchanged`，下一次交互也要用新修订。失败后只能重读，不能自动重试动作。

离开页面时立即使前台凭据失效，并通知工作线程清理。队列繁忙时在下一条命令前清理。撤权直接废止页面并回收实例。已返回但尚未展示的结果仍需通过当前读取凭据。普通刷新失败保留只读的旧画面，撤权不再展示内容。

## 协议 1 补测

2026-12-18 · [Core 测试](https://github.com/synra-rs/synra-core/commit/58a9779f1b8ea91a330033ee1f07590b8c667644) · [宿主撤权用例](https://github.com/synra-rs/synra/commit/18a59bf8d0655df98df793b825d5d2a72b1596a4) · [角色声明](./p3b-protocol-verification.md)

本轮新增两个直接经过生产 WIT 和 Wasmtime 的返回值用例。测试程序只修改隔离组件的 `views.read`，用于覆盖 Rust SDK 无法直接生成的返回值。它们只检验由 Wasm 返回值生成受限 Rust 数据的过程，后面仍有树结构和角色校验。

| 输入 | 预期与实测 |
| --- | --- |
| 控件标签 8 与 255 | 两次均拒绝，未返回部分控件。每次拒绝后用同一底层实例读取正常文字成功，覆盖嵌套提升失败后的 `post_return` |
| 16 个控件重复引用同一段 4 KiB 文本 | 总量 64 KiB，完整读取成功 |
| 17 个控件引用同一段文本 | 在复制第 17 段前拒绝。回到 16 段仍能读取 |
| 已入队的计数按钮，撤权后才接收回应 | 不能发布或重放。重新授权后计数为零，新按钮能点击，旧窗口析构不影响新实例 |

最后一项明确区分了排队与发布。已在撤权前执行的操作可能产生效果。宿主丢弃滞后结果，不承诺撤回已经完成的外部操作。

- Core 的 8 项定向测试覆盖上述两项底层用例、实际 SDK 组件、只读阶段对系统操作的拒绝和命令作用域。另 4 项后台调用测试覆盖执行时限、指令预算、缺失导出及实例预算复位。CLI 真实组件测试 4 项通过。
- 宿主撤权用例通过，已加入 `scripts/windows-plugin-tests.ps1` 的必过列表。前一轮窗口检查中的重装、旧读取与关窗测试沿用原用例。
- 用 `cargo test --frozen -p synra-plugin-host --features wasm-runtime --lib wasmtime_backend::tests::views` 单独复测两项底层边界。SDK 用例从 Core 根目录复测，插件 CLI 验证使用同一份测试字节。

```powershell
cargo build --locked --manifest-path crates/synra-plugin-sdk/tests/guest/Cargo.toml --target wasm32-unknown-unknown --release --target-dir target/sdk-guest
if ($LASTEXITCODE) { throw 'SDK 测试组件构建失败' }
$previousGuest = $env:SYNRA_RUST_GUEST
try {
    $env:SYNRA_RUST_GUEST = (Resolve-Path target/sdk-guest/wasm32-unknown-unknown/release/synra_sdk_fixture.wasm).Path
    cargo test --locked -p synra-plugin-host --features rust-guest-tests --lib rust_guest
    if ($LASTEXITCODE) { throw '运行时验证失败' }
    cargo test --locked -p synra-plugin-cli --features rust-guest-tests --test rust_guest
    if ($LASTEXITCODE) { throw 'CLI 验证失败' }
} finally {
    $env:SYNRA_RUST_GUEST = $previousGuest
}
```

## 边界和回归结果

| 验证 | 结果 |
| --- | --- |
| CLI 验包 | 缺少 `views` 或 `read` 参数类型错误均被拒绝 |
| 组件返回值 | 513 个节点、单段 4,097 字节、状态 129 字节、65 字节绑定、重复消耗超过总预算的文本、超额边、非法 UTF-8 被拒绝。4,096 字节单段通过 |
| 分配顺序 | 节点表分配前限制 512 条，列复制前分别检查 64 个子项及整树剩余边数。各文本先检查长度和剩余 64 KiB 总量，再借用字节进行 UTF-8 解码和复制 |
| 真实 SDK guest | 打开、读取、关闭时对测试平台接口的调用被拒绝。获准交互只调用一次测试接口。返回内容超限后，在底层实例上可再次读取。生产调度器另有故障计数及实例淘汰策略 |
| 原生工作线程 | 未声明绑定的首屏连续两次拒绝且释放会话。重复打开、重复点击、晚到刷新、关闭重开和撤权后返回旧结果均有回归 |
| 实窗 | `--smoke-pair` 打开插件并激活按钮，读取“已点击 1 次”。Esc 关闭后重新打开，读到“已点击 0 次”。同时回归配对、附件确认、插件同步和安装授权 |
| 生命周期 | 50 轮，第 10、30、50 轮进程句柄、USER、GDI 计数均为 524、17、39。Explorer 托盘访问被拒绝，真实托盘跳过，快捷键及无托盘回退通过 |

## 首轮版本与复测

| 仓库 | 提交 | 结果 |
| --- | --- | --- |
| Core | [684d08e](https://github.com/synra-rs/synra-core/commit/684d08e4eb20b254c867634dd766920e6db32228) | 工作区 3,570 通过、5 忽略。架构检查 12 项，构建矩阵 7 项通过、4 项跳过。另测 Wasmtime 宿主 401 项、真实 SDK guest 1 项、CLI 工程 3 项 |
| App | [572b835](https://github.com/synra-rs/synra/commit/572b835173e8a6c32025fb875558220df939b68c) | 全部特性并包含忽略项，桌面 8、宿主 55、组件 3，共 66 项通过 |
| Starter | [5e75ec0](https://github.com/synra-rs/synra-plugin-starter/commit/5e75ec04dd867d4d3a291253fd4050cf39f89271) | Rust 6 项通过 |
| Hotkey | [4a17a18](https://github.com/synra-rs/synra-plugin-hotkey/commit/4a17a18198d9e5a0b689084ae28259d4648c029a) | Rust 4 项通过 |
| Touchpad | [685ed8b](https://github.com/synra-rs/synra-plugin-touchpad/commit/685ed8b9baa5e2f51e686ffe8951e2eece592ca7) | Rust 25 项通过 |

三插件均通过原生及 Wasm 检查、Rust 1.88 检查、旧页面 lint、类型检查、测试、构建和 CLI 验包。四个测试包均用临时密钥签名并验签。三个独立插件仍带 `ui.zip`，均在原生安装前被拒绝。签名的 `roundtrip` 可安装、授权、启用、读取设备、打开页面、点击和撤权。测试密钥已清理，未发布包。

`roundtrip` 组件有 8 个实际导入，103,736 字节，SHA-256 为 `965773221a4c03b736d67f1e0c96d768ef174540b661fef8121f77468811db1d`。Windows Release 可执行文件 38,544,896 字节，SHA-256 为 `81d6b2022754be5267a33612d695d5bb8f6b630fc019336d61166155afbfe3ad`。立即重复构建复用产物，耗时 1.10 秒。

在原生 App 仓库执行。仅使用仓库测试组件。图形测试会在隔离资料中自动授予该组件声明的权限。

```powershell
.\scripts\roundtrip.ps1 -GuestOnly
$previousGuest = $env:SYNRA_ROUNDTRIP_WASM
$previousOutput = $env:SYNRA_SMOKE_DIR
try {
    $env:SYNRA_ROUNDTRIP_WASM = (Resolve-Path fixtures/roundtrip/dist/plugin.wasm).Path
    $env:SYNRA_SMOKE_DIR = Join-Path (Get-Location) 'target/render-pair'
    cargo test --locked -p synra-host --all-features roundtrip::views -- --include-ignored --test-threads=1
    if ($LASTEXITCODE) { throw '页面回归失败' }
    cargo run --locked -p synra-desktop --features smoke -- --smoke-pair
    if ($LASTEXITCODE) { throw '实窗回归失败' }
} finally {
    $env:SYNRA_ROUNDTRIP_WASM = $previousGuest
    $env:SYNRA_SMOKE_DIR = $previousOutput
}
```

## 仍需验证

- 后续[文件确认与异常退出验证](./p3b-file-verification.md)已覆盖视图超时、燃料耗尽、陷阱与重开。非法变体与单次交互入队后的撤权见上文。同版本重装已在[页面生命周期](./p4-page-lifetime.md)覆盖。极端输入下的分配峰值和连续排队时的撤权延迟仍需单独测量。
- 后续验证已覆盖[后台事件自动刷新](./p3b-refresh-verification.md)和[同步确认](./p3b-sync-verification.md)。设备选择与[文本输入](./p4-text-entry-verification.md)已有实窗回归。仍需覆盖读屏与系统无障碍。
- [CLI 原生模板](./p4-template-verification.md)已完成本机签名安装、文档站清单校验和静态注册表离线检查。[Starter 验证记录](./p4-starter-verification.md)列出已运行的诊断和系统能力拒绝路径，仍需逐项验收平台效果。
