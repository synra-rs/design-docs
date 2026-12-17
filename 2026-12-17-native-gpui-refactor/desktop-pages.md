# G3 · Vue 页面与交互迁移清单

[总览](./README.md) · [桌面状态所有权](./desktop-runtime.md) · [P2](./p2-desktop.md) · [系统入口](./desktop-platform.md)

按 [App 927bb13 的前端源码](https://github.com/synra-rs/synra-app/tree/927bb132fb2cb3dd15011ca1ec234e4bd8daa690/src) 与[测试目录](https://github.com/synra-rs/synra-app/tree/927bb132fb2cb3dd15011ca1ec234e4bd8daa690/tests) 逐项核对。下文路径以 App 仓库为根。原生类型均为建议命名，状态均待移植。

## 1. 先迁移跨页行为

`src/App.vue` 在路由之外承载搜索、配对、输入、传输、同步请求、崩溃提示和调试控制台。新根窗口必须先接住这些事件，避免用户只有进到设备页才能回应配对。

| 旧入口 | 建议模型或动作 | 关键验收 |
| --- | --- | --- |
| `src/app/router.ts`、AppNavigation | `Route` 枚举，携带设备、插件、类别和来源 | 四页互切，带目标跳转可恢复，退回时不重复打开详情 |
| `src/app/viewport.ts` | `NavigationMode` 由窗口可用宽度派生 | 边界缩放不销毁输入框、草稿或模态请求 |
| `src/stores/dialogs.ts`、AppDialog | `OverlayCoordinator` 管理请求、优先级、父子、焦点 | 关闭最上层，恢复仍有效的原流程，过期请求不复活 |
| SearchPalette 与 `use-search-palette.ts` | `OpenSearch` 与窗口级搜索实体 | 页面、设备、插件、设置四组。插件读取失败可重试，其他结果仍能使用 |
| PairingPrompt、InputPrompt、TransferPrompt、PluginSyncPrompt | 可信确认组件，绑定 Host 请求 ID | 关闭或超时不等于批准，设备失效后不能提交 |
| NoticeHost、CrashNotice、DebugConsole | 有界通知、崩溃摘要、诊断窗口 | 断网、异常和待处理状态能区分，查看日志不打断原任务 |

现有断点为 48rem 与 64rem。按 16px 基准先用逻辑宽度 767/768、1023/1024 的成对测试，分别核对底栏、窄导航和完整侧栏。补测 420 × 420、1100 × 720、150% 缩放与长中文名称。若决定改变桌面窄窗导航，应记录键盘可达性和操作步数差异。

### 弹层恢复

原 `useDialogVisibility` 按优先级选择当前请求并保留可见祖先。已有优先级包括调试元数据 120、控制台 110、配对 100、输入 97、搜索 90、传输 80、同步 50、插件详情 20。这些是现状对照值，原生实现用具名优先级，不能依赖组件创建顺序。

1. 记录弹层 ID、可选父级、触发控件、业务请求和恢复条件。临时遮挡仅暂停交互，保留草稿和选中设备。当前窗口之外的 OS 焦点变化单独处理。
2. 同步从详情打开时，关闭同步回详情；从列表直接打开时回列表。详情被删除后同时失效其子层。控制台遮挡同步时，关控制台恢复同步，禁止重复提交。
3. Esc 仅交给最上层。不可取消的确认收到 Esc 时也不能把事件漏给下层。恢复前校验请求期限与目标。调用原生文件选择器后，同样处理目标已被卸载的情况。
4. 搜索用 Ctrl/Cmd+K 或 `/`。输入控件内的斜杠只输入文字，IME 组合期间不处理全局快捷键。已有对话框时不抢占。方向键循环、Enter 跳转、清除查询与关闭后恢复焦点分别测试。

## 2. 页面逐项接手

### 首页 · `src/pages/index.vue`

| 行为 | 原数据与组件 | 原生验收 |
| --- | --- | --- |
| 活动与处理 | HomeTaskList、HomeTransfers、intents | 区分待处理、传输、进行中、历史；审批或取消只作用于选中项 |
| 引导 | HomeWorkspace | 依次覆盖无配对、无插件、单个待授权、多个待授权或全停用、已配对但离线 |
| 收藏 | favorite-plugins、plugins | 只出现有界面的有效收藏；禁用进入管理，卸载移除入口 |
| 接收历史 | 文件名、路径和时间 | 长路径换行，显示元数据，不加入打开文件的固定业务操作 |

读取尚未完成时不能显示“没有设备”。已有活动时刷新失败保留旧内容和重试。首页就绪保留独立打点，不能等待与首屏无关的完整插件目录。

### 设备 · `src/pages/devices.vue`

- [ ] 已配对、附近、曾见和已屏蔽分组保持互斥。同一设备改名、短暂离线和重新发现后不新增卡片。
- [ ] 扫描可启动、取消、失败重试，区分取消失败与扫描失败。带目标跳转时，首次快照与扫描未完成前不提前宣告设备缺失。
- [ ] 配对的发起、等待、核对、拒绝、取消和屏蔽均有可见结果。忘记设备先展示确认，默认焦点保留在安全操作。
- [ ] 从搜索进入详情后删除当前设备。退出详情的焦点落到有效列表或页头，不能落到已经复用给其他设备的行。

### 插件 · `src/pages/plugins.vue`

- [ ] 已安装和发现页保留类别、查询、过滤和返回来源。注册表为空时能进入设置，保存后回到发现并恢复搜索意图。
- [ ] 本地选择和注册表安装分别验证包信息、发布者状态、授权、启用和失败恢复。空权限列表仍显示明确的运行决定。
- [ ] 详情涵盖概览、权限、额度、审计、清理与发布者管理。启停开关、检查更新、更新、重载、移除分别验证取消和错误。
- [ ] 同步入口区分管理页多设备和插件请求的指定设备。同步期间插件被移除、对端下线或配置变化时废弃旧的操作上下文。
- [ ] “打开”由 [G4](./desktop-plugin-renderer.md) 接管。连续点击只创建一个会话；无页面插件不产生空窗口。

### 设置 · `src/pages/settings.vue`

- [ ] 将设备名称、注册表地址、保留天数分别建成带基线值的草稿。外部更新时未改字段跟随新值，已改字段提示冲突。
- [ ] 分类切换、全局搜索跳转、离开页面时统一处理保存、放弃与留下。保存部分失败时保留未完成的草稿和原跳转意图。
- [ ] 语言、接收通知、插件更新策略、登录启动、信任记录和诊断分别显示实际生效值。系统注册失败后不得保留虚假的已开启状态。
- [ ] 诊断页保留健康信息、导出、崩溃提示处理和日志检索。将 xterm 的相关功能映射为原生只读列表、暂停滚动、筛选、复制与元数据弹层。

## 3. 用旧测试反推原生回归

| 旧测试锚点，路径相对 `tests/` | 新测试层 | 必须复现 |
| --- | --- | --- |
| `pages/home-workspace.mount.test.ts`、`pages/index-intents.mount.test.ts` | 普通 Rust 状态测试与 GPUI 窗口 | 首次引导、收藏和任务终态 |
| `pages/devices.mount.test.ts`、`components/PairingPrompt.mount.test.ts` | 领域模型与跨页提示 | 扫描期间跳转、用户拒绝和焦点恢复 |
| `components/search-palette-overlay.mount.test.ts`、`components/search-plugin-loading.mount.test.ts` | 测试窗口与真实 IME | 遮挡、恢复与慢加载 |
| `pages/plugins/overlay-flow.mount.test.ts`、`pages/plugins/plugin-sync.mount.test.ts` | 弹层状态与窗口联调 | 行入口和详情入口不同的退出路径 |
| `pages/plugins/empty-permissions.mount.test.ts`、`components/InputPrompt.mount.test.ts` | 可信对话框 | 零权限审核，控制超时或拒绝 |
| `components/settings/use-settings-draft.test.ts`、`pages/settings-registry.mount.test.ts` | 草稿模型与路由 | 冲突、保存失败、返回原入口 |
| `pages/plugins/debug-console.mount.test.ts`、`pages/home-ready.test.ts` | 窗口与 Release 探针 | 日志覆盖恢复、首屏就绪时刻 |

每个场景保留原用例名、原生测试路径、受影响平台、结果和差异说明。只做静态截图不能替代行为回归。P7 删除旧测试前核对该表及旧目录中的剩余用例。
