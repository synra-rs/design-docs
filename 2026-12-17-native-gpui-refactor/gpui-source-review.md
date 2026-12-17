# GPUI 发行源码与开源应用对照

[总览](./README.md) · [工程实践](./gpui-practices.md) · [可复现的验收场景](./gpui-regression.md)

2026-12-17 调研。对照官方 GPUI、6 个应用、GPUI Kit、托盘库和一个桌面模板。源码链接固定到调研时的提交，官方说明站会随版本更新。下文区分源码行为和 Synra 拟采用的设计。没有据此认定任何候选库已在目标机跑通。

**优先级最高的是退出、输入、异步结果归属和测试是否真的生效。** 这四项用设备页、假 Host 和托盘即可验证。插件侧优先补会话撤销和控件回收，继续沿用完整树。性能优化以同机测量为准。

## 1. 先核对代码来自哪个版本

| 证据 | 影响 |
| --- | --- |
| [gpui 0.3.0 发布包](https://crates.io/crates/gpui/0.3.0)内 `.cargo_vcs_info.json` 指向 [531fd5d](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/Cargo.toml#L1-L36) | 以下有关退出、焦点、列表和检测器的结论按该提交检查。升级时用新发布包重新定位 |
| [Zed 的 GPUI 来源](https://github.com/zed-industries/zed/blob/729ff577c89b4a54253cd8cde5fa253e7a0c6c88/Cargo.toml#L506-L509)固定到另一个 Git 修订 | 复用交互设计前先对照签名和特性。不要为搬用一个 Picker 拉入整个 Zed 工作区 |
| [Kit 1.0.0 工作区](https://github.com/longbridge/gpui-kit/blob/b5f9294694dc63f7ff0dc4a6bebb69fefa6146b4/Cargo.toml#L53-L85)与[默认特性及后端选择](https://github.com/longbridge/gpui-kit/blob/b5f9294694dc63f7ff0dc4a6bebb69fefa6146b4/crates/kit/Cargo.toml#L18-L35) | 该快照默认打开 `gpui-pre`，官方依赖声明为 `=0.3.0`，另有可选 Fast。名称不能直接说明最终后端。按 Windows 目标检查解析结果、宏展开和测试特性 |
| [官方发行说明](https://gpui.rs/docs/reference/release-notes/)及[上游主线测试](https://github.com/zed-industries/gpui/blob/a56be14bf9e66e598f2f78c1d5f3ba053f69e65f/crates/gpui_platform/tests/lifecycle/shutdown.rs#L33-L97) | 区分已发布内容与 Unreleased。主线上的测试组织方式可借鉴，新增接口和特性默认值在锁定版本验证后再采用 |

[P0](./p0-feasibility.md) 的两组实验共用相同设备数据、操作脚本和编译配置。记录 gpui、平台包、宏及 Kit 的来源、版本、特性、目标三元组和锁文件。若候选组同时换了渲染后端，就另列测量结果，不能把差异全部归于组件库。

## 2. 发行源码里会改变设计的细节

| 核对位置 | 上游事实 | Synra 的决定 |
| --- | --- | --- |
| [QuitMode](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/app.rs#L530-L539)、[最后关窗分支](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/app.rs#L3582-L3591) | 默认行为在 macOS 与其他桌面系统不同 | [G1](./desktop-runtime.md) 在恢复入口确认可用后显式选择常驻。关窗、隐藏、销毁和退出分别计数 |
| [超时常量](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/app.rs#L83-L86)、[退出顺序](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/app.rs#L1371-L1418)、[退出观察者](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/app.rs#L3104-L3112) | 先调用观察者取得 futures，再清理窗口，原生平台合并等待这些 futures，预算 200 毫秒，无法从这里取消退出 | Host 正常停止放在调用 `quit` 之前。系统强退的恢复靠持久记录与接收端租期 |
| [官方焦点说明](https://gpui.rs/docs/concepts/focus/)和[焦点遍历实现](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/window.rs#L3097-L3116) | GPUI 提供前后遍历方法，应用需接入按键。焦点顺序还依赖停靠点 | [G2](./desktop-components.md) 测试两组绑定次数，弹层阻断背景遍历。用[无障碍指南](https://gpui.rs/docs/app/accessibility/)核对读屏动作与名称 |
| [reset](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/elements/list.rs#L365-L375)、[局部替换](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/elements/list.rs#L482-L497)、[逻辑位置](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/elements/list.rs#L535-L544)、[恢复位置](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/elements/list.rs#L649-L665) | 重置后到下一次绘制前滚动事件会被忽略。提供焦点句柄的离屏行可能继续绘制 | 设备等高列表与诊断变高列表分别实现。增量日志只修改受影响范围，不把焦点行的额外绘制一律判为退化 |
| [检测开关](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/build.rs#L7-L17)与[泄漏检查的两种实现](https://github.com/zed-industries/gpui/blob/531fd5df2f7fb9c6f8406f885c5254dfa5755ba9/crates/gpui/src/app.rs#L1334-L1369) | 仅开 `test-support` 时依赖库可能提供同名空断言。真实检查只统计快照后新出现且仍有句柄的实体 | [专项测试](./gpui-regression.md) 先用故意泄漏的对照验证检测器。旧共享模型上新增的观察者、OS 句柄和 Host 任务另外计数 |

## 3. 六个应用各解决了什么问题

### Zed · 跨运行时取消、搜索确认和焦点

- [Tokio 桥](https://github.com/zed-industries/zed/blob/729ff577c89b4a54253cd8cde5fa253e7a0c6c88/crates/gpui_tokio/src/gpui_tokio.rs#L27-L69)可接入已有运行时，给跨运行时任务保存取消路径。结合 [GPUI 异步模型](https://gpui.rs/docs/concepts/async/)，把等待者、计算任务和已提交业务分开。仅可替换的只读计算适合随视图停止，Host 已受理的传输有独立生命周期。
- [确认入口](https://github.com/zed-industries/zed/blob/729ff577c89b4a54253cd8cde5fa253e7a0c6c88/crates/picker/src/picker.rs#L1026-L1040)与[匹配完成回调](https://github.com/zed-industries/zed/blob/729ff577c89b4a54253cd8cde5fa253e7a0c6c88/crates/picker/src/picker.rs#L1233-L1261)处理确认和异步匹配的先后关系。Zed 可延后确认。[G3](./desktop-pages.md) 首版选择等待结果后由用户再次确认，更便于验证目标没有变化。
- [打开弹层](https://github.com/zed-industries/zed/blob/729ff577c89b4a54253cd8cde5fa253e7a0c6c88/crates/workspace/src/modal_layer.rs#L165-L184)保存来源并订阅，[恢复焦点](https://github.com/zed-industries/zed/blob/729ff577c89b4a54253cd8cde5fa253e7a0c6c88/crates/workspace/src/modal_layer.rs#L243-L254)先判断当前焦点归属。Synra 还需重查设备 ID、请求期限和最新顶层，避免旧弹层打断配对。

### Ropy · 常驻窗口与历史记录

剪贴板管理器的[打开路径](https://github.com/StudentWeis/ropy/blob/dbf62b179544f6758409e9e9b980f1cba0947c47/src/gui/window.rs#L209-L246)合并正在创建的窗口。[历史数据窗口](https://github.com/StudentWeis/ropy/blob/dbf62b179544f6758409e9e9b980f1cba0947c47/src/gui/board/history/window.rs#L30-L76)限制预览信息并围绕可见位置组织数据。Synra 重复唤醒时合并显示意图，文件和深链则分别保留请求 ID。诊断页同时限制行数和正文占用。[托盘通道](https://github.com/StudentWeis/ropy/blob/dbf62b179544f6758409e9e9b980f1cba0947c47/src/gui/tray.rs#L139-L161)使用无界队列，Synra 对外部入口继续采用有界队列和独立退出标记。

### GPUIFileManager · 迟到结果和批量更新

[目录加载](https://github.com/XPOL555/GPUIFileManager/blob/52df4eeff90594db5f62dc2b789b493f8889e909/src/app/mod.rs#L659-L716)组合代次和取消，[大小统计](https://github.com/XPOL555/GPUIFileManager/blob/52df4eeff90594db5f62dc2b789b493f8889e909/src/folder_sizes.rs#L146-L182)先等待一条结果再合并多条就绪结果。[G1](./desktop-runtime.md) 把同一批进度折叠后再通知模型。加条数和耗时上限，持续产出时仍要让输入获得处理机会。控制停止与撤权在 Host 立即执行。

### Arbor · 后台工作和界面刷新分开

[终端轮询策略](https://github.com/penso/arbor/blob/b22045aa636862100590606dd3e30921211b06f2/crates/arbor-gui/src/daemon_runtime.rs#L174-L197)按事件驱动状态、活动状态和运行情况决定间隔或停止轮询。Synra 隐藏窗口后停止纯展示定时器，恢复时补快照。发现、会话到期、审批超时及插件后台事件仍由 Host 驱动。

### Locus · 何时值得把计算交给后台

[关系图计算](https://github.com/sao-coding/locus/blob/e920542444cc0742d9ca0ad016dff2b6aa0c49e6/crates/er-diagram/src/view.rs#L1283-L1305)对不同规模的输入选择同步或后台路径，异步回写检查代次。设备过滤先测常用规模与一万行压力数据，分别记录复制摘要、计算、等待和回写耗时。图布局阈值不能直接用作搜索阈值。其后端选择也不作为官方 GPUI 性能证据。

### rgitui · 切换对象时先清理旧内容

[详情切换测试](https://github.com/noahbclarkson/rgitui/blob/2b2953a263b0473e188be450ef1d47a82b98d53d/crates/rgitui_workspace/src/detail_panel.rs#L2558-L2588)覆盖新目标加载和失败时的旧详情。设备 A 切换到 B 的第一帧就移除 A 的操作入口。保留旧内容仅适用于同对象、仍有权限的刷新。此规则同步用于插件权限页。

## 4. 组件库、模板与平台库

- **GPUI Kit** 的[可访问名称测试](https://github.com/longbridge/gpui-kit/blob/b5f9294694dc63f7ff0dc4a6bebb69fefa6146b4/crates/kit/tests/integration/search.rs#L149-L198)和[搜索交互测试](https://github.com/longbridge/gpui-kit/blob/b5f9294694dc63f7ff0dc4a6bebb69fefa6146b4/crates/kit/tests/integration/search.rs#L201-L270)展示了如何分别检验名称、Unicode、取消与禁用结果。Synra 用自己的搜索行为做断言，尤其要区分 IME 消费 Esc 和面板关闭。
- **Kit Shell** 的[控件状态表](https://github.com/longbridge/gpui-kit/blob/b5f9294694dc63f7ff0dc4a6bebb69fefa6146b4/crates/shell/src/component_registry.rs#L16-L56)、[所有者和类型校验](https://github.com/longbridge/gpui-kit/blob/b5f9294694dc63f7ff0dc4a6bebb69fefa6146b4/crates/shell/src/component_registry.rs#L90-L105)与[清理逻辑](https://github.com/longbridge/gpui-kit/blob/b5f9294694dc63f7ff0dc4a6bebb69fefa6146b4/crates/shell/src/component_registry.rs#L177-L197)给 [G4](./desktop-plugin-renderer.md) 提供生命周期参考。只借鉴状态管理。[Shell](https://gpui-kit.com/shell/) 的脚本运行方式不进入产品，WIT、Wasm、权限和动作校验继续归 Host。
- **deck** 的[桌面启动模板](https://github.com/hellno/deck/blob/1d50d2098c4708e95a1645441e97330ea6e98517/src/tray.rs#L13-L43)先接事件，再创建托盘并设置显式退出。**gpui-tray** 的[所有者与线程检查](https://github.com/domenkozar/gpui-tray/blob/44296d49569069213ecda39bd1d27f7038d29719/src/tray.rs#L258-L283)和[菜单代次与关闭](https://github.com/domenkozar/gpui-tray/blob/44296d49569069213ecda39bd1d27f7038d29719/src/tray.rs#L326-L375)补足迟到点击、释放线程和重复关闭问题。[G5](./desktop-platform.md) 先验证行为，保留现有托盘候选，暂不新增产品依赖。

## 5. 哪些决定留到实验后

| 决策 | 最小证据 |
| --- | --- |
| 是否采用 Kit | 对照同一页的中文组合、可访问名称、Tab 单步、焦点恢复和构建代价。记录未通过的控件及自建范围 |
| 是否异步过滤、每批处理多少消息 | 在持续输入和持续事件并发下测端到端延迟、队列峰值、丢弃的旧结果与补读次数 |
| 是否增加插件树补丁 | 先分别测 Wasm 读取、校验、状态协调、布局和绘制。仅当完整树成本构成瓶颈时继续评估 |
| 能否默认关窗常驻 | Windows Release 实测托盘创建失败、重建、最后关窗恢复与有序退出。各平台分别签收 |
