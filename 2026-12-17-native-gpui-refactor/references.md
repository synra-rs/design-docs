# 依据、源码入口与待决事项

[总览](./README.md) · [架构](./architecture.md) · [验收](./verification.md)

2026-12-17。以下区分现有实现、上游公开接口和拟议决策。首轮查阅 App 基线为 `7b010af`，角色复核时为 `927bb13`，后者已纳入 Android、测试和前端就绪相关改动。`synra-core` 为当前本地指向 `synra-rust-core` 的目录连接。

## 1. 项目源码核对点

| 位置 | 查阅重点 |
| --- | --- |
| [App 启动](https://github.com/synra-rs/synra-app/blob/7b010afad62b2942bf04776d7c3e47058aa90c1c/src-tauri/src/shell/builder.rs)与[关闭处理](https://github.com/synra-rs/synra-app/blob/7b010afad62b2942bf04776d7c3e47058aa90c1c/src-tauri/src/shell/runtime.rs) | 初始化、单例、托盘、隐藏与退出责任 |
| [Rust 事件](https://github.com/synra-rs/synra-app/blob/7b010afad62b2942bf04776d7c3e47058aa90c1c/src-tauri/src/events.rs)与[前端分发](https://github.com/synra-rs/synra-app/blob/7b010afad62b2942bf04776d7c3e47058aa90c1c/src/app/events.ts) | 快照、序列恢复、插件投影、超时维护 |
| [旧插件窗口](https://github.com/synra-rs/synra-app/blob/7b010afad62b2942bf04776d7c3e47058aa90c1c/src-tauri/src/plugin_window.rs)与[权限检查](https://github.com/synra-rs/synra-app/blob/7b010afad62b2942bf04776d7c3e47058aa90c1c/src-tauri/src/commands/plugin_ui/authority.rs) | 失焦释放、会话绑定、撤销与权限修订 |
| [Core WIT](https://github.com/synra-rs/synra-core/tree/96909ce39d010e6323e94e9367d7ec649a12312c/wit/source)与[运行时](https://github.com/synra-rs/synra-core/tree/96909ce39d010e6323e94e9367d7ec649a12312c/crates/synra-plugin-host) | ABI、生成源、能力与实际引擎特性 |
| [Core 输入发送路径](https://github.com/synra-rs/synra-core/blob/96909ce39d010e6323e94e9367d7ec649a12312c/crates/synra-core/src/input/controller/transport.rs) | ACK、心跳、时序、取消和实时策略 |
| [JS 包](https://github.com/synra-rs/synra-js/tree/2a65faf38bc2ae91e6712b68992a2a957d412786/packages)与[Starter](https://github.com/synra-rs/synra-plugin-starter/tree/880118a25eb1685c147246496c2b383664d2d983) | 契约、测试向量、主题和模板迁移 |
| [Hotkey 回执](https://github.com/synra-rs/synra-plugin-hotkey/blob/8f531de9a8da50c38decd7ee54ed1e15069e63b1/ui/src/remote.ts)与[Touchpad 采样](https://github.com/synra-rs/synra-plugin-touchpad/blob/151c4a29eaa934bf47552bb9a4165eef51d7a034/ui/src/surface.ts) | 请求关联、静止补帧、接触变化和抬起 |
| [契约与策略验收](../2026-11-22-contract-and-policy-refactor/IMPLEMENTATION.md)与[产品和性能专题](../2026-12-17-product-and-performance/README.md) | 历史缺陷、回归覆盖与测量局限 |

### 角色复核时确认的差异

| 交叉核对的依据 | 对重构计划的影响 |
| --- | --- |
| [产品分工与已有行为](../2026-12-17-product-and-performance/06-delivery.md)、[双端配置](../2026-12-17-product-and-performance/09-peer-setup.md)、[入口研究](../2026-12-17-product-and-performance/12-entry-study.md) | 固定目标不属于当前首页能力。插件分别管理目标和切换，配置结果与业务执行分开 |
| [旧页面的插件可见设备](https://github.com/synra-rs/synra-core/blob/96909ce39d010e6323e94e9367d7ec649a12312c/crates/synra-ipc/src/event/plugin.rs)与[当前 WIT 设备类型](https://github.com/synra-rs/synra-core/blob/7e06e40ba132dc5e123a7fe1c31a9266c1413ffb/wit/source/types.wit) | 原生契约保留种类，并增加平台和在线状态。详见[设备契约验证](./p3a-device-verification.md) |
| [定向发送](https://github.com/synra-rs/synra-app/blob/927bb132fb2cb3dd15011ca1ec234e4bd8daa690/src-tauri/src/plugin_host/host/network.rs)与[对端查询](https://github.com/synra-rs/synra-app/blob/927bb132fb2cb3dd15011ca1ec234e4bd8daa690/src-tauri/src/commands/plugin_ui/peer_status.rs) | 发送成功仅到排队；对端检查限制插件身份和目标范围 |
| [原页面 RPC](https://github.com/synra-rs/synra-app/blob/927bb132fb2cb3dd15011ca1ec234e4bd8daa690/src-tauri/src/commands/plugin_ui/rpc.rs)与[Wasm 存储和传输实现](https://github.com/synra-rs/synra-app/blob/927bb132fb2cb3dd15011ca1ec234e4bd8daa690/src-tauri/src/plugin_host/host/storage_actions.rs) | 原生迁移要补文件传输，不能凭 WIT 声明推断可用 |
| [Touchpad 目标](https://github.com/synra-rs/synra-plugin-touchpad/blob/151c4a29eaa934bf47552bb9a4165eef51d7a034/ui/src/targets.ts)、[Hotkey 布局](https://github.com/synra-rs/synra-plugin-hotkey/blob/8f531de9a8da50c38decd7ee54ed1e15069e63b1/ui/src/shortcuts.ts)、[Starter 清单](https://github.com/synra-rs/synra-plugin-starter/blob/880118a25eb1685c147246496c2b383664d2d983/manifest.json) | 偏好存储和 Starter 的业务示例需各自验收 |

## 2. 上游资料如何应用

- [GPUI 0.3.0 文档](https://docs.rs/gpui/0.3.0/gpui/)与[官方版本策略](https://gpui.rs/docs/reference/versioning/)用于判断 API 风险。示例与文档可能滚动更新，实际实现以选定版本源码、Cargo.lock 和 CI 为准。
- [GPUI 示例](https://gpui.rs/docs/examples/)、[实体](https://gpui.rs/docs/concepts/entities/)、[视图](https://gpui.rs/docs/concepts/views-elements/)、[异步](https://gpui.rs/docs/concepts/async/)和[测试](https://gpui.rs/docs/concepts/testing/)对应 P0–P2 的状态、所有权、取消和时钟设计。
- [GPUI 发行源码与应用对照](./gpui-source-review.md)固定了 GPUI、Zed、Ropy、GPUIFileManager、Arbor、Locus、rgitui、GPUI Kit、deck 与 gpui-tray 的提交及行号。升级依赖时复核对应行为，按[桌面回归](./gpui-regression.md)记录差异。
- [WIT 规范说明](https://component-model.bytecodealliance.org/design/wit.html)、[Wasmtime 安全模型](https://docs.wasmtime.dev/security.html)和[解释执行](https://docs.wasmtime.dev/examples-pulley.html)指导边界设计。当前引擎版本实际支持的特性需要另查锁文件和目标构建。
- [UniFFI](https://mozilla.github.io/uniffi-rs/latest/)、[Android 应用架构](https://developer.android.com/topic/architecture/recommendations)及 [SwiftUI 状态](https://developer.apple.com/documentation/swiftui/managing-model-data-in-your-app)用于移动端技术验证。[Apple 审核指南](https://developer.apple.com/app-store/review/guidelines/)在确定发行渠道时重新核对。
- [Tauri 原架构](https://v2.tauri.app/concept/architecture/)仅用于盘点旧框架接手的职责。全原生目标不引入 GPUI 桥接插件。

## 3. 待决事项登记

| 编号 | 本轮建议 | 何时以什么证据定案 |
| --- | --- | --- |
| N01 | 已确定纯 GPUI 与自建共享组件 | P0 验证输入法、焦点、可访问性、依赖树和资源 |
| N02 | Windows 与 Android 为首个联调组合 | P0 记录目标机，P5 确认真实 ABI，P7 按平台签收 |
| N03 | 单 world、统一组件、后台默认导出 | P3 用真实 SDK、引擎、CLI 及无界面夹具确认开销 |
| N04 | 完整有限树加稳定 ID，不先做 patch 协议 | P4 比较重复刷新、焦点保留、跨端传输和峰值内存 |
| N05 | Kotlin Compose、SwiftUI 与 UniFFI | P1 后立即试验绑定取消、组件执行、发行条件和输入延迟 |
| N06 | 独立原生插件窗、同插件单活动会话 | P4 验证聚焦、重入、失焦、撤权和多屏后决定是否内嵌 |
| N07 | 控制与采样分离，先保留网络发送节奏 | P6 按采样 ID 测量瓶颈，再判断是否值得新增类型化输入导入 |
| N08 | 从系统打开 .synra 包建议先预览再确认 | P2 核对现有直接安装或更新行为，明确产品选择，P7 逐入口验证 |
| N09 | 复用实例锁，另行接手文件与 URL | P0 先验普通唤醒，P2 按 G5 测试已运行时的载荷交接和超时 |
| N10 | 先复现深色主题，浅色单独验收 | P2 以 G2 的色值、对比度与控件状态对照决定支持范围 |
| N11 | [Core 保留现有 crate，接手临时视图模型](./core-refactor.md) | P3b 确认真实组件与预览共用校验，App 临时包退出，后台插件安装与执行仍通过 |

决策落实后，在对应阶段追加日期、提交、选择依据、放弃项和未解决风险。既有架构说明只在真实实现改变后改写。
