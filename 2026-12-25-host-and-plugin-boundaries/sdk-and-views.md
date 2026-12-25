# 插件接口与原生交互

[专题首页](./README.md) · [能力对照](./capabilities.md) · [文件传输](./files.md) · [验收](./verification.md)

首张表描述目标能力。实际文件调用、导航和控件见下方实现说明。最终签名、错误码、权限名和预算由 Core 的 WIT、清单校验器和 SDK 同步定义。当前已接入的操作见[能力对照](./capabilities.md)。

## SDK 的最小职责

| 模块 | 代表操作 | 约束 |
| --- | --- | --- |
| Device | `list`、`on_changed`、`plugin_status` | 返回获准设备摘要。连接、配对与路由由平台管理。 |
| Message | `send`、`request`、`reply`、`on` | 关联插件、设备、请求和时限。分别表达入队、对端接受和业务完成。 |
| Storage | `get`、`set`、`remove`、`keys`、`usage` | 保留插件私有 KV。适用于配置、标签和历史索引。 |
| File | `pick`、`selection`、`import`、`list`、`info`、`export`、`reveal`、`remove` | 系统资源用临时句柄，已保存资源用文件 ID。无需联网即可管理本地文件。 |
| Transfer | `send`、`on_offer`、`accept`、`reject`、`on_complete` | 明确目标设备和插件。接受提议只表达插件意图，用户授权由宿主核验。 |
| Task | `list`、`get`、`cancel`、`on_changed` | 提供当前插件的异步任务和近期结果。所有传输使用同一份任务状态。 |
| Platform | 剪贴板、选区、键鼠输入、通知和外部分享 | 根据平台支持和实时权限开放。敏感操作保留可信交互。 |
| View | 页面栈、标题、工具栏动作、角标、返回事件 | 插件决定内容和业务路由，宿主维护会话、渲染和系统返回。 |

### 文件操作与传输的授权设计目标

- 选择文件时取得临时资源。导入将其放入当前插件的受限空间。定向发送前核对目标与用户选择。导入本身不发送。首轮只支持发送获准的临时资源。
- `list` 使用有界分页，返回稳定文件 ID、显示名、大小、时间和允许公开的来源摘要。文件枚举权限与现有 `file:transfer:read` 的任务状态权限分开。
- 列举、接收、导入、导出、定位、删除分别说明用途。识别调用者的依据来自运行时，接口不接受业务代码指定任意插件空间或真实路径。
- 首轮文件管理无需把文件内容完整复制到 Wasm。未来需要编辑、缩略图或压缩时，再定义受配额限制的分块读写和内容权限。
- 进度、取消和终态由同一份任务状态驱动。首轮由宿主通知页面刷新，插件按 ID 查任务或读取近期列表，暂未提供独立的业务事件订阅。

### 已落地的 WIT 契约

| 导入函数 | 权限 | 结果 |
| --- | --- | --- |
| `file-list`、`file-info` | `file:private:list` | 首次传空游标，之后传上一页的 `next`。单项返回 `id`、`task`、`name`、`bytes`、`source`、`createdMs` 和 `createdUtc`。 |
| `file-import` | `file:private:import` | 消费宿主通过 `Host::approve_import` 批准的本机句柄并返回任务 ID。宿主 API 已验证，暂未提供单独的原生导入控件。 |
| `file-reveal`、`file-export` | 分别为 `file:private:reveal`、`file:private:export` | 限当前插件页面的一次点击。返回 `requested` 表示已请求系统操作，文件写入结果由原生端确认。 |
| `file-remove` | `file:private:remove` | `removed` 表示删除完成，`cleanupPending` 表示副本已隐藏，等待下次清理。 |
| `transfer-list`、`transfer-status` | `file:transfer:read` | 从正在执行的任务与近期记录生成。包含方向、状态、字节数和能否取消。接收或导入完成后关联 `fileId`。 |
| `transfer-cancel` | `file:transfer:cancel` | 允许拒绝本插件的未决来件、取消本插件的传输和导入，不授予发送或接收权限。 |

普通发送继续使用 `transfer-send` 和绑定目标设备的临时句柄。接收由 `file:transfer:receive` 声明，平台负责询问用户和校验内容。插件可查看任务、拒绝来件，不能代替用户批准接收。宿主只向当前授权修订的插件页面发出刷新信号。离线文件列表以持久索引为准，任务历史只保留在当前宿主进程。

## 导航从专用命令改为插件绑定

[清单贡献定义](https://github.com/synra-rs/synra-core/blob/main/crates/synra-plugin-api/src/manifest/types/contributions.rs)保留首页收藏与入口排序。插件页动作使用 `plugin.invoke`，绑定名必须列在 `runtime.view.bindings`。静态声明提供 ID、默认标题、图标、平台与绑定。运行中的页面在根列下发布 `ViewNode::header_action`，提供当前标题、启用状态和同名绑定。

```json
{
  "id": "files",
  "title": "我的文件",
  "icon": "folder",
  "platforms": ["desktop", "mobile"],
  "command": "plugin.invoke",
  "binding": "openFiles"
}
```

1. 用户点击工具栏，宿主核对最新页面修订、可见动作和声明绑定，再向当前实例投递交互。动作不能指向任意其他插件。
2. Synra 切换到「我的文件」，返回新的视图树、标题和可返回状态。插件管理业务页面栈，宿主按返回控件的稳定 ID 区分滚动位置。根页保留自己的视口，近期子页最多保留 12 项。
3. Android 返回键或 Windows Esc 优先关闭当前菜单、选择器或弹窗。还有插件子页时返回上一级，到根页后返回原来的首页或插件库。
4. 停用插件、撤权、替换实例时使旧动作失效。不得把过期点击投递给新页面中碰巧同名的操作。

## 用通用组件表达界面

原生渲染器直接读取 `GroupRole`、`Feedback`、`Progress` 和 `Navigation`，不再从清单提示或固定节点编号推断语义。根列最多包含一个工具栏动作和一个返回动作。两端共享相同的绑定校验和交互有效期。下表包含后续设计方向。

| 常见需求 | 建议原生组件 | 插件决定的内容 |
| --- | --- | --- |
| 分区和布局 | Column、Row、Section、Card | 顺序、标题和分组 |
| 操作和设备选择 | ActionRow、ListItem、Icon | 文案、图标、绑定、启用状态 |
| 文件及记录列表 | List、ListItem、Menu、EmptyState | 分页、排序、空状态和菜单操作 |
| 进度与状态 | ProgressBar、Status、Badge | 已确认进度、等待提示、未读数量 |
| 页面切换和配置 | HeaderAction、Tabs、Switch、Dialog | 路由、选项、业务确认 |
| 专用输入 | EditText、Grid、GestureSurface | 文本提交、快捷键排列、手势意图 |

首轮已实现操作行、分组、列表、菜单、进度和导航。保留现有节点数量、深度、文本和事件预算，文件列表通过分批查询渲染。图标来自受控资源集。普通 Dialog 不能模拟平台授权，也不能替代受控文件选择、接收或系统输入确认。

## 两个必须跑通的流程

### Synra 的「我的文件」

| 位置 | 用户操作与反馈 |
| --- | --- |
| 传输首页 | 标题栏打开「我的文件」。有设备时可复制、发送或获取文件。无设备时仍能打开本地文件。 |
| 文件详情 | 使用点击时的文件 ID 读取详情，返回列表时恢复滚动位置。 |
| 已接收 | 分页展示名称、大小、时间和来源。Android 提供另存，Windows 提供定位。删除前明确影响的是应用内副本。 |
| 传输记录 | 区分传输中、成功、拒绝、失败、取消、未确认。只有任务仍允许取消时显示取消操作。 |
| 设置 | 后续由插件自行管理完成提醒与历史偏好。平台只管理通知权限和可用性。 |

### Android 系统分享

[SharedFiles.kt](https://github.com/synra-rs/synra/blob/main/android/app/src/main/kotlin/com/synra/app/SharedFiles.kt) 按 `shareHandlers`、插件启用状态和发送授权筛选。清单的 `runtime.view.sharedFile` 指定一个已注册的选择绑定。Mobile FFI 只发布与该绑定唯一匹配的节点 ID。当前没有目标或匹配歧义时不得发送，也不改投其他控件。

用户选定目标后，宿主凭当前页面令牌打开一次性选择流程。每份资源分别读取、确认和发送。系统 URI 不进入 Wasm。取消分享会清空待发送队列。首轮复用前台选择与设备确认，独立的本地导入入口留作扩展。
