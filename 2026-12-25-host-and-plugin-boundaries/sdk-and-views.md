# 插件接口与原生交互

[专题首页](./README.md) · [能力对照](./capabilities.md) · [文件传输](./files.md) · [验收](./verification.md)

下文的接口名和组件名均为设计示意。最终签名、错误码、权限名和预算由 Core 的 WIT、清单校验器和 SDK 同步定义。当前已接入的操作见[能力对照](./capabilities.md)。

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

### 文件操作与传输分开授权

- `pick` 取得用户选择的临时资源。`import` 将其放入当前插件的受限空间。`send` 可以使用获准的临时资源或私有文件，发送前核对目标与用户选择。导入本身不发送。
- `list` 使用有界分页，返回稳定文件 ID、显示名、大小、时间和允许公开的来源摘要。文件枚举权限与现有 `file:transfer:read` 的任务状态权限分开。
- 列举、接收、导入、导出、定位、删除分别说明用途。识别调用者的依据来自运行时，接口不接受业务代码指定任意插件空间或真实路径。
- 首轮文件管理无需把文件内容完整复制到 Wasm。未来需要编辑、缩略图或压缩时，再定义受配额限制的分块读写和内容权限。
- `Task` 统一进度、取消和终态。业务插件可在 `Transfer` 中订阅传输事件，但两套接口不能维护彼此独立的完成状态。长操作返回任务 ID，避免阻塞实例处理其他事件。

### 已落地的 WIT 契约

| 导入函数 | 权限 | 结果 |
| --- | --- | --- |
| `file-list`、`file-info` | `file:private:list` | 首次传空游标，之后传上一页的 `next`。单项返回 `id`、`task`、`name`、`bytes`、`source`、`createdMs`。 |
| `file-import` | `file:private:import` | 消费本机选择句柄并返回任务 ID。该句柄不能用于网络发送。 |
| `file-reveal`、`file-export` | 分别为 `file:private:reveal`、`file:private:export` | 限当前插件页面的一次点击。返回 `requested` 表示已请求系统操作，文件写入结果由原生端确认。 |
| `file-remove` | `file:private:remove` | `removed` 表示删除完成，`cleanupPending` 表示副本已隐藏，等待下次清理。 |
| `transfer-list`、`transfer-status` | `file:transfer:read` | 从正在执行的任务与近期记录生成。包含方向、状态、字节数和能否取消。接收或导入完成后关联 `fileId`。 |
| `transfer-cancel` | `file:transfer:cancel` | 允许拒绝本插件的未决来件、取消本插件的传输和导入，不授予发送或接收权限。 |

普通发送继续使用 `transfer-send` 和绑定目标设备的临时句柄。接收由 `file:transfer:receive` 声明，平台负责询问用户和校验内容。插件可查看任务、拒绝来件，不能代替用户批准接收。宿主只向当前授权修订的插件页面发出刷新信号。离线文件列表以持久索引为准，任务历史只保留在当前宿主进程。

## 导航从专用命令改为插件绑定

当前[清单贡献定义](https://github.com/synra-rs/synra-core/blob/main/crates/synra-plugin-api/src/manifest/types/contributions.rs)把 `plugin.actions` 限定为 `host.openInbox`。新协议保留首页收藏与入口排序，把插件页动作绑定到当前插件声明的操作。

建议让静态声明提供稳定 ID、默认标题、图标与绑定，让运行中的页面提供角标、是否可用和当前标题。下面是一种候选写法。

```json
{
  "id": "files",
  "title": "我的文件",
  "icon": "folder",
  "command": "plugin.invoke",
  "binding": "openFiles"
}
```

1. 用户点击工具栏，宿主核对最新页面修订、可见动作和声明绑定，再向当前实例投递交互。动作不能指向任意其他插件。
2. Synra 切换到「我的文件」，返回新的视图树、标题和可返回状态。插件管理业务页面栈，宿主保存与栈项关联的焦点和滚动位置。
3. Android 返回键或 Windows Esc 优先关闭当前菜单、选择器或弹窗。还有插件子页时返回上一级，到根页后返回原来的首页或插件库。
4. 停用插件、撤权、替换实例时使旧动作失效。不得把过期点击投递给新页面中碰巧同名的操作。

## 用通用组件表达界面

目前 `runtime.headless.hints` 用节点编号标注分组、复制、粘贴、上传和下载。下一版将布局和图标表达为结构化字段，移除按业务含义解释节点的逻辑。

| 常见需求 | 建议原生组件 | 插件决定的内容 |
| --- | --- | --- |
| 分区和布局 | Column、Row、Section、Card | 顺序、标题和分组 |
| 操作和设备选择 | ActionRow、ListItem、Icon | 文案、图标、绑定、启用状态 |
| 文件及记录列表 | List、ListItem、Menu、EmptyState | 分页、排序、空状态和菜单操作 |
| 进度与状态 | ProgressBar、Status、Badge | 已确认进度、等待提示、未读数量 |
| 页面切换和配置 | HeaderAction、Tabs、Switch、Dialog | 路由、选项、业务确认 |
| 专用输入 | EditText、Grid、GestureSurface | 文本提交、快捷键排列、手势意图 |

首轮优先实现文件流程需要的操作行、分组、列表、菜单、进度和导航。保留现有节点数量、深度、文本和事件预算，文件列表通过分批查询渲染。图标来自受控资源集。普通 Dialog 不能模拟平台授权，也不能替代受控文件选择、接收或系统输入确认。

## 两个必须跑通的流程

### Synra 的「我的文件」

| 位置 | 用户操作与反馈 |
| --- | --- |
| 传输首页 | 标题栏打开「我的文件」。有设备时可复制、发送或获取文件。无设备时仍能打开本地文件。 |
| 最近接收 | 插件可展示最近条目，按文件 ID 定位。完成后只更新相关项目，保持当前位置。 |
| 已接收 | 分页展示名称、大小、时间和来源。Android 提供另存，Windows 提供定位。删除前明确影响的是应用内副本。 |
| 传输记录 | 区分传输中、成功、拒绝、失败、取消、未确认。只有任务仍允许取消时显示取消操作。 |
| 设置 | 插件自行管理完成提醒与历史偏好。平台只管理通知权限和可用性。 |

### Android 系统分享

当前 [SharedFiles.kt](https://github.com/synra-rs/synra/blob/main/android/app/src/main/kotlin/com/synra/app/SharedFiles.kt) 会寻找插件视图里唯一的文件控件。改造后用处理器声明匹配资源类型，用户选定本地插件后，宿主传递一次性资源句柄和有效期。插件可以导入、发送或放弃，不要求页面中存在特定按钮。多文件逐项确认结果，取消、失效或插件退出时释放剩余临时授权。
