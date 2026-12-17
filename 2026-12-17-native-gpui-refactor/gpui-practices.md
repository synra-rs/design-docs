# GPUI 工程实践与评审标准

[总览](./README.md) · [P0](./p0-feasibility.md) · [P2](./p2-desktop.md) · [验收](./verification.md)

以 [GPUI 官方概念与示例](https://gpui.rs/docs/examples/) 为行为依据，参考 [Zed Workspace](https://github.com/zed-industries/zed/blob/main/crates/workspace/src/workspace.rs) 对窗口、任务和订阅的组织。Synra 只引入实际需要的层次。下面的类型名是建议的应用类型。

## 1. 先决定谁拥有状态

| 生命周期 | 建议所有者 | 内容 |
| --- | --- | --- |
| 进程 | `AppHost` | 设备事实、数据库、授权、插件实例、传输与输入会话 |
| 进程内 UI | `Entity<DeviceModel>` 等 | 按 ID 索引的只读投影、刷新状态、最近事件位置 |
| 单窗口 | `Entity<MainWindow>` | 当前页面、弹层栈、焦点恢复点、窗口级任务 |
| 单视图 | `Entity<DeviceSearch>` | 草稿、选区、筛选、请求代次、取消句柄 |
| 一次构建 | `DeviceRow: RenderOnce` | 名称、状态徽标、选中态和动作参数 |
| 插件会话 | `PluginViewSession` | 校验后的树、可调用绑定、修订号和事件订阅 |

根视图持有子 Entity 的强引用。子视图回调和长任务通过 `WeakEntity` 或事件联系上级。避免父子互持和任意组件通过全局可写对象改动身份、授权或任务。全局只放主题、语言等确实全局的服务。

依据见 [Entities and Data Flow](https://gpui.rs/docs/concepts/entities/)。`observe` 用于数据变化，`subscribe` 用于离散事件。`cx.emit` 通知特定订阅者，改变可见状态后仍需 `cx.notify()`。保存 `Subscription`，随所有者释放。重绘时不要新增订阅。

## 2. 从设备搜索走通一次异步更新

1. 搜索框变动只改本地查询和代次。已缓存的设备本地过滤，不因每个键重新扫描局域网。
2. 用户明确重读设备快照时，模型产生 `request_id` 和取消句柄，显示进行中。Host 接受请求后返回工作结果或可等待的响应。主动扫描有单独的扫描 ID，取消读取不能停止共享扫描。
3. 使用 `cx.spawn` 等待异步响应，保留 `Task`。同步耗时计算放到后台执行器。需要 Tokio 的网络和数据库工作由 Host 运行时管理，禁止在 GPUI 线程上 `block_on`。
4. 完成时通过弱引用更新 Entity。窗口已关闭、请求被替代、设备已移除或 Host 代次变化时忽略结果。旧请求的错误也不能清掉新请求的加载状态。
5. 对结果按设备 ID 合并，变化一次通知一次。设备事件期间的旧快照按 [P1](./p1-host.md) 的恢复规则处理。

```text
refresh()
  generation += 1
  cancel(previous_read)
  ticket = generation
  task = await_host_read(ticket)
  on_completion(weak_model, reply)
    if model_gone or ticket != current_generation then return
    if reply_is_stale then schedule_recovery_and_return
    apply_success_or_error(reply)
    notify_if_changed()
```

这里是时序伪代码。GPUI 的 [Task 生命周期](https://gpui.rs/docs/concepts/async/) 与业务操作分开管理。丢弃任务无法撤销已发出的远端按键，也无法强制停止一段同步运算。读操作可取消，传输、审批、控制必须走 Host 的显式取消与收尾。

## 3. 保持渲染路径可预测

- 持久视图实现 `Render`，轻量的卡片、徽标、空状态用 `RenderOnce`。自定义 `Element` 留给确实需要独立布局或绘制的场景。参见 [Views and Elements](https://gpui.rs/docs/concepts/views-elements/)。
- `render` 只从快照构建元素。禁止查库、读文件、调用 Wasm、等锁、建计时器、拉远端状态或每次重建输入框和焦点对象。
- 动态列表元素 ID 由类型和领域 ID 构成。行号只用来定位可见区。等高活动行用 `uniform_list`，可展开的变高记录使用支持高度变化的列表并维持滚动锚点。
- 日志保留有界缓冲，搜索与过滤可取消。进度按帧汇总，终态、审批和错误立即投递。不可见页面暂停动画，持续任务不依赖重绘时钟。
- 先测重绘次数、行构建数、文本整形、图标解码和锁等待，再引入缓存。缓存键覆盖字体、缩放、主题和语言。避免把整个应用挂在一次更新就使所有窗口重绘的 Entity 上。

## 4. 输入、焦点和无障碍

按 [Focus](https://gpui.rs/docs/concepts/focus/) 与 [Actions](https://gpui.rs/docs/concepts/actions/) 建立窗口、列表、搜索框、对话框等上下文。点击、菜单和键盘复用同一条语义动作。全局唤醒属于 OS 注册，应用内快捷键由焦点路径决定，远端热键由插件能力决定。

- `FocusHandle` 随视图创建。GPUI 不自动绑定 Tab。纯 GPUI 在适用的按键上下文绑定 Tab 和 Shift+Tab，分别调用 `window.focus_next(cx)` 和 `window.focus_prev(cx)`，用 `tab_stop` 与 `tab_index` 定义停靠点和顺序。用 Kit 时先核实已有绑定，确保一次按键只走一步。
- 弹窗打开先保存来源，焦点进入安全选项。只让顶层可交互控件参与遍历，必要时在首尾显式循环。Esc 退出最上层。只有焦点仍归该层时才恢复来源，来源被删除则回列表或页面标题。
- 危险动作不可绑定无条件回车。输入法候选确认、文本选择、剪贴板操作优先交给文本控件。测试中文组合和 emoji 在 UTF-8、平台文本范围之间的转换。
- 参照[无障碍文档](https://gpui.rs/docs/app/accessibility/)为自绘控件提供 role、名称、状态和可用动作。单独提供元素 ID 不足以让屏幕阅读器识别。颜色之外显示在线、拒绝、等待等文字。
- 窗口缩放与系统主题切换后维持选中项。高对比度、减少动画、大字体和窄窗口单独留证。插件文本不得覆盖宿主授权标题与来源。

## 5. 测试分层

| 层级 | 测试内容 | 能发现的问题 |
| --- | --- | --- |
| 普通 Rust | reducer、排序、代次、事件缺口、权限投影 | 旧响应覆盖新状态、跨设备误合并 |
| `#[gpui::test]` | Entity、观察者、事件、延迟任务、销毁 | 忘记保存订阅、后台任务延长窗口寿命 |
| 测试窗口 | 模拟点击、按键、焦点恢复、关键语义和布局 | Tab 逃逸、误提交、选中行跳变 |
| 真实 Release | 驱动、IME、多屏、系统菜单、读屏与睡眠恢复 | 无头测试无法发现的平台问题 |

测试依赖的 `gpui` 与生产版本一致，测试时启用 `test-support`。用 `TestAppContext` 的可控时钟推进超时，避免靠真实睡眠稳定测试。每个生命周期测试都检查关闭后的任务、订阅和弱引用。见 [Testing](https://gpui.rs/docs/concepts/testing/)。

仅启用 `test-support` 时，0.3.0 的 `assert_no_new_leaks` 可能为空实现。生命周期专项构建另启用泄漏检测，先证明故意保留一个新 Entity 会被检出。具体操作见[回归方案](./gpui-regression.md)，判断依据见[发行版源码](./gpui-source-review.md)。

## 6. 提交评审的六个问题

1. 这个字段的唯一写入者是谁，关窗后谁仍然拥有它？
2. 一次点击、一次回车、一次重放各会产生多少次业务副作用？
3. 什么事件唤醒了界面，哪些 Entity 需要刷新？
4. 数据迟到、任务取消、权限失效时哪一层阻止继续执行？
5. 重排、缩放、切换语言后焦点和正在编辑的文本是否保留？
6. 哪个测试能单独重现本次修复的问题，真实系统上还要验证什么？
