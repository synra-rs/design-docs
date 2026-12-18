# R09–R10 · 插件撤权与输入框生命周期

[回归清单](./gpui-regression.md) · [原生渲染器](./desktop-plugin-renderer.md) · [输入协议](./p4-text-entry-verification.md)

## R09 怎样让撤权先于刷新生效

页面的生命周期由宿主控制。每次打开页面都会新建通知通道。普通刷新提示只保留一条，授权失效直接关闭通道，不依赖提示入队。桌面和移动端不再等待过期页面的后台读取。取消的是等待，已经交给宿主的调用仍由宿主负责收尾。

- [宿主](https://github.com/synra-rs/synra/blob/5757fb8ca4a3e0fb4478c095ba5cb098403fc1bb/crates/host/src/live/plugins/views/signals.rs)使用通道关闭信号中断等待，保留下次刷新的普通提示。读取和关闭同时就绪时，关闭优先。
- [GPUI](https://github.com/synra-rs/synra/blob/5757fb8ca4a3e0fb4478c095ba5cb098403fc1bb/crates/desktop/src/workspace/plugins/observe.rs)等待 100 毫秒合并提示和等待读取结果时都响应关闭。发起读取、发布结果和清理页面前均核对通道归属。重开同一插件也不会沿用旧通道。
- [移动绑定](https://github.com/synra-rs/synra/blob/5757fb8ca4a3e0fb4478c095ba5cb098403fc1bb/crates/mobile-ffi/src/panel.rs)等待被中断时返回已有的 `Stale` 错误。无需改变 UniFFI 接口。

### 断序与恢复边界

当前插件通道传递刷新提示，读取返回完整树。提示不携带顺序号和授权增量，合并十条提示也只需重读一次。刷新时继续显示的旧内容始终受会话授权约束。通道关闭时清除草稿和待确认操作，不能凭相同树修订恢复旧权限。若引入带序号的授权增量，发现缺口时先遮蔽、再核实的验收仍需单独执行。

### 验证

在原生应用仓库使用 `scripts/roundtrip.ps1 -GuestOnly` 准备测试组件，然后运行以下命令。

```powershell
$env:SYNRA_ROUNDTRIP_WASM=(Resolve-Path fixtures/roundtrip/dist/plugin.wasm).Path
cargo test --locked -p synra-host --all-features --lib -- views::signals::tests roundtrip::views roundtrip::notifications::views --include-ignored --test-threads=1
```

2026-12-18 共通过 14 项。信号测试冻结读取、填满提示队列，再关闭会话，确认读取消且已就绪结果不能胜出。[真实 Wasm 用例](https://github.com/synra-rs/synra/blob/5757fb8ca4a3e0fb4478c095ba5cb098403fc1bb/crates/host/src/live/tests/plugins/roundtrip/views.rs)暂存两份相同修订的结果。撤权后第一份无法重新发布。重新授权并打开页面后，旧关闭通知、第二份结果和旧点击均无效。新计数器从 0 开始，当前按钮点击一次后为 1。

移动端 Rust 测试含外部插件共 19 项通过。发布者验证使用 `scripts/android-fixture.ps1` 生成的签名 Hotkey 包。普通开发包没有发布者记录。[Android 15 模拟器](./p5-plugins-verification.md)另跑 18 个应用用例。物理设备仍需单独验收。

## R10 输入框如何跟随页面更新

[交互入口](https://github.com/synra-rs/synra/blob/86c46a7c463d398e2221decbdc8b051fde5a32c6/crates/desktop/src/workspace/plugins/surface.rs)在访问输入框之前检查点击是否来自当前发布的页面。旧事件不能读取新字段、清理现有草稿或改变错误提示。宿主派发动作时再次核对，并且只允许消费一次。用户主动执行当前业务动作、隐藏或关闭页面时仍清除草稿。

| [GPUI 测试窗口](https://github.com/synra-rs/synra/blob/86c46a7c463d398e2221decbdc8b051fde5a32c6/crates/desktop/src/renderer/editors/tests.rs) | 验收结果 |
| --- | --- |
| 滚出视口 | 140 像素高的滚动区移到底部，第一项离屏。刷新同一组字段后仍保留草稿，滚回顶部可见 |
| 换绑 | 保留节点 ID，将绑定从 `send` 换成 `save`。原输入框释放，新字段为空，旧事件无效 |
| 超限 | 提交含 9 个输入框的树，得到 `EditorBudget`。保留原 8 个输入框，拒绝旧操作，不创建第 9 个字段或部分替换 |
| 移除与关窗 | 每轮打开测试窗口，连续绘制 5 组全新 ID，每组 8 个字段。上一组弱引用失效，关窗后无残留窗口和新增实体。每次测试执行 50 轮 |

[Starter 双宿主流程](https://github.com/synra-rs/synra/blob/86c46a7c463d398e2221decbdc8b051fde5a32c6/crates/desktop/src/smoke/plugins/starter/input.rs)在刷新前保存「更换电脑」与提交动作。刷新后回放旧点击，草稿仍在，对端事件数不变。通过当前按钮明确提交后只新增一条事件并清空草稿。沿用[单行输入验证](./p4-text-entry-verification.md)的运行环境。

```powershell
$env:ITERATIONS='20'
cargo test --locked -p synra-desktop --features smoke,gpui/leak-detection -- gpui_regression renderer::editors live::updates::tests --include-ignored --test-threads=1
```

2026-12-18 在 Windows 运行以上命令，6 个场景均通过，包含显式保留对象以验证检测有效的对照测试。系统输入法候选、独立插件原生窗口与操作系统资源峰值仍需分别测量。
