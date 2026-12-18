# P4 · Windows 快捷键逐次确认

[验收矩阵](./verification.md) · [Hotkey 迁移计划](./p4-hotkey.md) · [首次回环验证](./p4-hotkey-verification.md)

2026-12-19，Windows x86_64 开发构建。使用 [Core 90a4a41](https://github.com/synra-rs/synra-core/commit/90a4a414da21424c596be6245da974a1d6aa4d7d)、[Hotkey e326f1f](https://github.com/synra-rs/synra-plugin-hotkey/commit/e326f1fa377e4b4390e0554bc31480722192db0e) 和 [Synra 90d8f7b](https://github.com/synra-rs/synra/commit/90d8f7b9786eaf16c2c8f8d68cdc9ad767a6d6b5)。沿用原 WIT 和 SDK。

**桌面回环和 GPUI 测试窗口通过。** Windows 适配器编译通过。自动化只运行按键序列构造和记录器，未向真实窗口发送按键。真实输入、目标应用响应和 Android 实体机仍需验收。

## 操作流程

1. 仅在可信网络上使用。当前连接未加密，设备 ID 无法证明对方身份。通过其他渠道核对请求。两端启用 Hotkey，授权插件通讯和事件订阅。控制端需要设备列表，接收端单独授予 `platform:simulate-keys`。
2. 电脑保持目标窗口和输入控件在前台，从控制端选定电脑后点击快捷键。Synra 自己位于前台、无法获取原窗口、没有焦点、窗口标题不可用等情况会拒绝此次请求。
3. 控制端出现「请在电脑首页确认」后，接收人打开 Synra 首页。核对设备、插件、原窗口标题、程序完整路径和组合键。拒绝不明请求。剪切可能修改文档，粘贴可能执行命令，保存可能覆盖文件。
4. 松开按键，选择「切回并发送一次」，期间避免切换焦点。系统可能拒绝切回，激活延迟也可能导致本次失败。请先检查原程序，避免重复操作。

## 职责与时序

| 层次 | 约束 |
| --- | --- |
| Hotkey 控制端 | 每个按键独立占用一个位置。首条回执限 5 秒，收到 `review` 后使用发送时预排的第二个期限，总等待 40 至 45 秒。重复回执不能续期。关页、换目标或离线后清除反馈，已发请求仍可能在接收端执行。 |
| Hotkey 接收端 | 只接受固定动作 ID。按设备和业务请求号保留 60 秒，最多 256 条，重复请求复用当前结果。批准编号留在本机，私有完成事件要求相同设备、编号和能力，且没有发送插件字段。 |
| Core | 同插件直接入站、配对、实例、订阅和独立按键授权均需有效。每次请求只有一次决定，30 秒超时。批准前复核，撤权或取消配对可能使回执也无法投递。 |
| 原生宿主 | 与剪贴板、链接、应用启动共享一个待确认位置。限定 Ctrl 加 C、X、V、Z、Y、A、S、F 或 Meta 加 E。原窗口、焦点控件、进程和创建时间绑定于本次操作，窗口标题与程序路径只在本机核对。 |
| GPUI | 只在首页展示，先查看再确认。远程指针会话期间禁止批准，失焦或离开首页清除已查看内容。活动记录不包含窗口名、路径或组合键。 |

发送接口返回的批准编号只能触发 `review`。收到宿主私有结果后，控制端显示按键已发送、已拒绝、确认超时或执行失败。即时记录器沿用 Core 的空成功值 `null`，对应回环用例中的 `ok`。任何超时都不会自动重发。

Windows 在用户点击确认后调用 [SetForegroundWindow](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setforegroundwindow)，再检查窗口、标题、焦点与按键状态。通过后一次调用 [SendInput](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput)，按下修饰键和主键，再逆序释放。只有系统报告插入四个事件才返回 `sent`。系统输入流没有绑定目标窗口，最后一次核对与发送之间仍可能切换焦点。部分写入不会重试，应用内是否生效需接收人确认。

## 针对性验证

本地未签名开发包 `dist/hotkey.synra` 的 SHA-256 为 `70dd551b39a9dfff46b834ac45a98e6d5467adc94d6778a97187ec7c3d3e2487`。组件 133187 字节，10 项实际导入均通过清单校验。

- Core 事件模块 14 项，含按键权限与应用、剪贴板和链接权限的隔离。
- Hotkey 13 项，含审批编号绑定、最终状态缓存、回执重放和九个按键的刷新期限。初次联测发现空成功返回值被误判，已按 Core 的编码更正并回归。
- 原生宿主审批模块 8 项，检查固定键位、释放顺序、扩展键标记、非法组合与回环隔离。
- 两个独立宿主加载同一 Wasm 的 9 项联测，覆盖逐次审批、篡改、重复批准、拒绝、适配器失败、撤权、取消配对及既有即时回环。
- GPUI 测试窗口 1 项，验证未查看无法批准、离开后需重新核对、错误编号无效和重复点击只执行一次。
- Starter 剪贴板、链接与应用启动各复测 1 项。移动 FFI 的 Hotkey 和 Touchpad 面板各 1 项，未跑吞吐或延迟基准。
- 初次测试移动控制端发现 Windows 编译目标与回环实例的实际权限不同。现在包审核预览、安装列表、用户授权和运行时调用都核对实例的实际能力。修正后复测了手机控制端、记录接收端、桌面逐次审批和撤权路径。

在 Synra 根目录使用已构建的开发包复测关键路径。

```powershell
$env:SYNRA_HOTKEY_PACKAGE = (Resolve-Path ../synra-plugin-hotkey/dist/hotkey.synra).Path
cargo test --locked -p synra-host --lib -- live::approval::
cargo test --locked -p synra-host --lib -- live::tests::hotkey:: --ignored --test-threads=1
cargo test --locked -p synra-desktop --features smoke -- live::surface_tests::shortcut_review --ignored --test-threads=1
```

## 待做的实机验收

- 在隔离测试电脑用未保存的空白编辑器输入样例，依次试全选、复制、查找。核对每次只有原窗口收到一次操作，按键全部释放。
- 在核对期间关闭原窗口、改标题、换控件、切换用户，或由系统阻止切回。核实不会改投其他窗口。覆盖窗口切换与按键同时发生的情况，记录拒绝率和失败现象。
- 测试实体手机断网、后台、配对移除和回执丢失。排查重复执行时仅记录请求编号、步骤和次数，不保留窗口标题或剪贴板内容。
