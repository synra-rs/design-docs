# P3b 原生视图树和本地会话

2026-12-18 · Windows x86_64 MSVC · [插件协议](./p3-plugin-protocol.md#32-wit-与可验证的树) · [组件设计](./desktop-components.md) · [验收表](./verification.md)

本轮验证从 Rust 组件树到 GPUI 预览的路径。组件树由本地计数器提供。设备通讯、插件包同步和普通附件仍使用 P3a 的真实无界面 Wasm 组件复测。后续已接入[真实 WIT 与宿主实窗](./p3b-wasm-verification.md)，下文保留首轮测试对应的版本。

## 代码归属

| 位置 | 责任 |
| --- | --- |
| Core · `crates/synra-plugin-ui/src/view/mod.rs` | 限制可表达的组件类型。输入是扁平的 `Tree`，经过校验才产生内部字段私有的 `View` |
| Core · `view/validate.rs` | 检查文本、本地事件名、全树预算及拓扑 |
| App · `crates/host/src/session.rs` | 决定哪次读取能发布、哪次点击能执行，负责冻结与撤销 |
| App · `crates/desktop/src/renderer.rs` | 穷举映射到 `synra-ui` 的列、文本、状态和按钮。只接收宿主会话和回调 |
| App · `crates/desktop/src/preview.rs` | 演示插件角色。声明 `increment` 并自行管理计数 |

原生 App 已删除 `crates/plugin-view` 和对应锁文件条目，桌面经 `synra-host` 取得共享模型。Core 没有引入 GPUI。`synra-plugin-ui` 中旧包归档和 Web 令牌的调用方仍需清理。

## 校验过程

1. 核对记录总数再建立索引。节点 ID 仅在一棵树内有效，根 ID 和列中的有序子 ID 决定展示顺序。
2. 字段由枚举限定。文本按 UTF-8 字节计量，拒绝空白、控制字符和双向文本控制符。按钮必须声明本地绑定并在宿主提供的当前入口列表中出现，禁用按钮也要检查。名字沿用清单中动作标识符的词法规则，不授予系统能力。
3. 从指定的根开始迭代遍历，子项加入待处理列表前检查存在性并标记。重复访问即拒绝，最后核对可达总数。环、重复边、多个父节点及游离分支都无法进入渲染器。
4. 通过后按 ID 索引只读节点。文字和标签由 `Arc<str>` 持有，可直接交给 GPUI 的共享字符串。渲染时按列顺序展开，最大递归深度受已验树高约束。

| 独立预算 | 上限前 | 等于上限 | 拒绝 |
| --- | --- | --- | --- |
| 总节点，含根和布局 | 511 | 512 | 513 |
| 根到叶，根计 1 层 | 23 | 24 | 25、512 |
| 单列直接子项 | 63 | 64 | 65 |
| 单段文本字节 | 4,095 | 4,096 | 4,097 |
| 状态或按钮标签字节 | 127 | 128 | 129 |
| 全部可见文本字节 | 65,535 | 65,536 | 65,537 |

这些上限作用于已经构造的 Rust 输入。它们不能限制 WIT 生成绑定在读取不受信任的组件结果时发生的分配。引入真实插件视图前，需要单独验证超大列表、字符串、未知变体和恶意资源引用。

## 刷新和交互

每次 `begin_read` 产生新的读取凭据，同时冻结旧按钮。`publish` 只接受当前读取的返回。成功时替换快照，首次失败时没有可展示内容，刷新失败时保留旧快照但禁止交互。晚到的成功或失败均不能影响更新的结果。

渲染器提交当前发布实例与节点 ID。`take_activation` 核对两者，从已验证节点解析事件名并冻结本次发布。首次点击后必须重读才能再次点击。重复回调无效。`revoke` 丢弃快照并废止读取和交互凭据，即使随即用同一组节点 ID 重开也不会串用。

本地凭据使用进程内对象身份。真实插件仍需绑定插件修订、授权、窗口和调用上下文，处理请求 ID 去重、无刷新结果和重启后的生命周期。

## 复测

在 Core 仓库运行以下命令。

```powershell
cargo test --locked -p synra-plugin-ui view::tests
cargo clippy --locked -p synra-plugin-ui --all-targets -- -D warnings
```

在原生 App 仓库运行以下命令。最后一步需要 Windows 图形会话。

```powershell
cargo tree --locked -p synra-host -e normal
cargo test --locked -p synra-host session::tests
cargo test --locked -p synra-desktop preview::tests
$previous = $env:SYNRA_SMOKE_DIR
try {
    $env:SYNRA_SMOKE_DIR = Join-Path (Get-Location) 'target/render-check'
    cargo run --locked -p synra-desktop --features smoke -- --demo 10000
} finally {
    $env:SYNRA_SMOKE_DIR = $previous
}
```

## 本次实测

| 修订 | 结果 |
| --- | --- |
| [Core deaeb11](https://github.com/synra-rs/synra-core/commit/deaeb11c761cd41279a7f3e3ba810ec8fa2131d8) | `synra-plugin-ui` 通过 122 项，含新增的 9 项校验测试。整个工作区通过 3,568 项，忽略 5 项。架构检查 12 项通过，构建矩阵 7 项通过、4 项跳过 |
| [App 2c09c29](https://github.com/synra-rs/synra/commit/2c09c29639f4532d515168c7efe5a6dcb5cb59da) | 启用全部特性并包含忽略项，桌面 8 项、宿主 53 项、组件库 3 项，共 64 项通过。宿主中有 4 项本地会话测试 |

两仓库均已通过变动源码的格式检查与工作区 Clippy。本轮不涉及 SDK、CLI 或 WIT 接口变化，三个插件继续使用 [P3a 文件传输版本](./p3a-file-verification.md#对应版本及构建)。

万条设备演示通过搜索、页面切换、键盘触发计数和撤销。两个隔离宿主通过配对、附件确认、插件同步和安装审核回归。第 10、30、50 轮窗口生命周期检查的进程句柄、USER 和 GDI 计数均为 524、17、39。Windows 拒绝访问 Explorer 托盘，托盘用例跳过。快捷键和无托盘回退通过。

本地 Release 构建记录的 Core 修订为 `deaeb11`，工作区标记为干净。`synra-desktop.exe` 为 38,370,304 字节，SHA-256 为 `4f0c46aafaa86be83c7c3bc5c3ccb8a79ec0ea55bd3e25918325ce1e7f793f75`。立即重复构建复用已有产物，耗时 1.17 秒。

## 下一步

- 为真实组件提供有界的视图入口和交互协议，配套升级 SDK、CLI 和 Starter。检查读取阶段的只读限制与资源预算。
- 对实际插件执行打开、刷新、重读失败、交互后撤权、关闭、重开及同版本重装。验证迟到的插件响应无法恢复已撤销页面。
- 前台选择器和同步确认必须核对当前用户动作、目标设备和有效窗口。复用 [P3a 已验证的文件传输](./p3a-file-verification.md)及[同步确认](./p3a-peer-verification.md)。
