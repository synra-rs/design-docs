# 交付顺序与验收

[专题首页](./README.md) · [能力对照](./capabilities.md) · [文件传输](./files.md) · [插件接口](./sdk-and-views.md)

P0 和 P1 已在本地联合构建。下方矩阵列出验收目标，实际覆盖范围见[首轮联合验证](#首轮联合验证)。上一版[收件箱联调记录](../2026-12-24-plugin-actions-and-inbox/verification.md)保留作历史参考。

## 各仓库的交付顺序

| 阶段 | 仓库和入口 | 交付条件 |
| --- | --- | --- |
| P0.1 身份与路由 | [Core 协议](https://github.com/synra-rs/synra-core/tree/main/crates/synra-protocol)、[存储](https://github.com/synra-rs/synra-core/tree/main/crates/synra-store) | 明确目标插件、接收声明、授权修订、空间所有者、文件和任务标识。确定配额及卸载保留策略。 |
| P0.2 受控能力 | [WIT 源文件](https://github.com/synra-rs/synra-core/tree/main/wit/source)、[SDK](https://github.com/synra-rs/synra-core/tree/main/crates/synra-plugin-sdk)、[共享宿主](https://github.com/synra-rs/synra/tree/main/crates/host) | 跑通同插件普通推送与主动获取。支持有界列举、导出、定位、删除、任务查询和取消。 |
| P1.1 导航和渲染 | Core 清单与视图协议、[Desktop](https://github.com/synra-rs/synra/tree/main/crates/desktop)、[Mobile FFI](https://github.com/synra-rs/synra/tree/main/crates/mobile-ffi)、[Android](https://github.com/synra-rs/synra/tree/main/android) | 两端支持插件动作、子页返回、列表和进度。系统分享按声明投递，待处理请求可恢复。 |
| P1.2 插件交付 | Synra、Starter、Hotkey、Touchpad | 重新生成绑定并统一更新 SDK、CLI 依赖及锁文件。Synra 接管「我的文件」，Starter 独立验证文件能力，其他插件不增加文件权限。 |
| P1.3 删除与联调 | Core、Native、四个插件、[官网和 Schema](https://github.com/synra-rs/docs) | 删除旧专用接口和双端页面，更新构建版本表、清单示例和使用说明。全新资料目录联合验收。 |
| P2 后续扩展 | 按具体需求确定 | 更细的通知与设置、分块读写、跨插件调用等独立评审。首轮不依赖这些扩展。 |

本次协议可以直接替换。开发阶段采用一组明确的匹配版本，不保留旧收件箱回退路径。更新过程中遇到不支持的协议应明确失败，不自动改投其他插件。

## 旧实现与替代入口

| 已移除的实现 | 替代入口 |
| --- | --- |
| Core 的 `ActionCommand::OpenInbox`、清单的 `host.openInbox`、`Navigation.inbox` | 插件本地绑定和通用标题栏动作 |
| 共享宿主的全局文件分页、`InboxStats` 和专属提醒偏好 | 按调用者隔离的文件查询、通用待处理请求和插件业务偏好 |
| Windows 的 `live/inbox.rs`、`screen/home/inbox.rs` 和首页、插件窗口入口 | 插件视图栈、系统定位桥接和通用任务确认 |
| Android 的 `FileInbox.kt`、`InboxViewModel.kt`、全局文件路由和 FFI 聚合列表 | 插件页面、系统另存桥接和独立的 `RequestsViewModel` 确认调度 |
| `SharedFiles.kt` 对唯一文件按钮的查找 | 按处理器声明与一次性句柄交付外部资源 |
| 文件收件箱中的插件包记录 | 插件管理的待审核入口、安装状态和失败说明 |

保留传输执行、授权检查、可信弹窗、配对与插件同步。检查名称相似的模块时按用途区分，内核的网络接收队列和安装包暂存仍有独立职责。

## 验收矩阵

| 场景 | 可观察的通过条件 |
| --- | --- |
| 空宿主启动 | 可以发现、配对和管理设备，能安装插件。首页、设置、托盘和快捷键中均无文件管理入口。 |
| 仅安装 Starter | 两台设备可在授权后完成普通传输，不需要安装 Synra。拒绝、撤回、超时均不发布文件。 |
| 两个插件同时启用 | 分别接收同名文件。列表、数量、事件和任务彼此隔离。使用另一插件的 ID 查询、导出、取消或删除均被拒绝。 |
| 对端缺失、停用或撤权 | 返回对应原因，不进入全局目录，不转交其他插件，不自动安装。传输中撤权时复查提交边界。 |
| 主动获取 | 单次点击只接受原连接上匹配请求的一份文件。多选、重放、过期、错误设备均失败。普通推送仍需确认。 |
| 稍后处理 | 设备页输入中暂缓请求，草稿和焦点保留。从待处理入口继续。旧按钮无法批准下一条请求。 |
| 关闭页面与进程重启 | 关闭插件页面后传输可继续，重开仍能看到进度。重启后已提交文件可查，不显示半成品。 |
| 失败与并发 | 注入磁盘满、校验失败、提交中断、回执丢失和取消竞争。没有重复文件、错误成功或越权清理。 |
| 文件管理 | 网络离线仍可分页、另存或定位。删除仅影响所选副本。旧菜单、选择器迟到回调和已失效句柄无法越权。 |
| 更新和卸载 | 可信升级能看到保留文件。替换身份后不能接管数据。明确清理仅影响本插件。 |
| 分享与返回 | Android 单文件和多文件分享可交给选定插件，取消不发送。两端返回依次关闭菜单、子页和插件页，回到原入口。 |
| 插件包审核 | 普通同名附件不触发安装。真实安装包暂缓后可从插件管理继续审核，拒绝不产生业务文件。 |
| 输入和文字回归 | 文字复制、粘贴结果、Hotkey 去重、Touchpad 失焦松键均保持。大文件传输期间输入通道仍可结束。 |

## Windows 阶段记录

以下按签名后的提交号列出各阶段对应版本。阶段测试在签名前执行，最终联调使用签名后的依赖。

| 验证范围 | 当时版本与结果 |
| --- | --- |
| 私有索引 | Core `18ddb24`，存储库 252 项通过。覆盖身份、授权修订、配额和恢复。 |
| 认证传输 | Core `945f036`，内核和协议库 1110 项通过，5 项忽略。接收声明 `0cfdad7` 的宿主能力测试 20 项通过。 |
| 文件与任务接口 | Core `08c5181`，插件运行时、SDK 和 WIT 生成器共 421 项通过，生成物检查及 Clippy 通过。 |
| 共享宿主 | Native `7ae07cd`，143 项通过，103 项默认忽略。覆盖真实资料目录、离线导入、同名文件、跨插件拒绝、重启恢复、撤权和索引写入失败。 |
| 真实组件回环 | Native `b4ba454`，Core 与 SDK `08c5181`。重新生成的 roundtrip 组件 53 项通过，Starter 本地工作树的单元测试 24 项、文件回环 6 项通过。包含安装包回执丢失与文件回执丢失两种场景。 |

回环测试使用同一台 Windows 电脑上的独立资料和真实网络连接。没有覆盖 Android 真机、系统另存、桌面 UI 和通知。后续记录单独列出。

## 首轮联合验证

本组签名版本由 Core、SDK 和 CLI `97c2cd7`，Native `43104ac`，Synra `6a900a2`，Starter `755cf73`，Hotkey `eb42dd4`，Touchpad `d0cf47d`，官网 `d72be88` 组成。使用本机 Core 仓库解析未推送的 SDK 提交，插件清单和锁文件仍指向公共仓库。

| 范围 | 结果 |
| --- | --- |
| Core | 插件 API、UI、运行时、SDK 和 WIT 生成器共 730 项通过，含 Wasmtime 专项测试。CLI、内核、协议和存储另有 1518 项通过，5 项默认忽略。生成物检查和 Clippy 通过，含 Wasmtime 运行时。 |
| 四个插件 | Synra 18 项、Starter 25 项、Hotkey 14 项、Touchpad 26 项通过。原生与 Wasm 检查通过，重新生成四个插件包。Starter 覆盖满页 32 个文件和删除确认。 |
| Native | 工作区默认 222 项通过，119 项默认忽略。按测试全名比对，另行运行并通过其中 111 项。Clippy、宿主隔离脚本和 APK 校验通过。 |
| Windows | 插件窗口脚本 41 项通过。独立宿主回环 61 项通过，另测 Starter、Hotkey、Touchpad、切换设备和手势回放。两条过时的文案断言按实际操作分别更新，失败用例复测通过。 |
| Mobile FFI | Windows 上使用真实插件包和隔离的宿主资料，双端联调 14 项及 Hotkey 串行回执 1 项通过。覆盖获取文件、读取导出内容、拒绝旧句柄和确认删除。 |
| Android | JVM 4 项通过。构建 Debug 应用和测试包，应用包含 arm64-v8a 与 x86_64。Android 15 API 35 模拟器报告 38 项、零失败，其中 36 项实际执行，2 项因未提供外部对端跳过。快捷入口用例改为等待编辑结束和根页恢复，全套与单独复测均通过。 |
| 官网 | `pnpm ready` 和 `pnpm build` 通过，包含结构、清单 Schema、中英文内容检查。 |

各组有重叠，不相加。Native 余下 8 项为 6 项依赖前台窗口、选区或剪贴板的交互检查，以及 2 项手工性能测量。未实测 Android 真机、系统另存对话框、Windows 资源管理器定位、跨物理设备的输入探针。桥接和回环结果只覆盖程序能验证的部分。

本轮没有旧收件箱迁移。文件索引跨重启保留，近期任务记录限当前进程。未读状态、完成通知、空间用量与清理界面、独立本机导入入口留待后续。

### 重新签名后的构建顺序

签名会改写提交号。先确定 Core 的新版本，再更新四个插件的 SDK 和 CLI 引用、锁文件及开发说明。插件版本确定后更新 Native 的 `scripts/native-revisions.ps1`，重新构建并核对上述测试。最后更新联调记录中的版本号。

## 验证入口

- Core 修改 `wit/source` 后运行 `cargo run --locked -p synra-wit-codegen`，再运行 `cargo run --locked -p synra-wit-codegen -- --check`。补充协议、能力拒绝、存储隔离和提交恢复测试。
- Native 运行 `cargo test --locked --workspace` 与 `scripts/host-boundary-check.ps1`。使用新构建的插件包执行跨端联调，单独记录依赖真实包的忽略用例。
- Windows 按 `scripts/windows-plugin-tests.ps1` 的前置要求准备测试组件。Android 通过 `scripts/android-plugins.ps1 -WithHostTests` 准备联调，另跑 Compose 测试与真机分享、另存、通知场景。
- 各插件分别运行单元测试并重新打包。官网仓库运行 `pnpm check` 验证结构、清单 Schema 和公开内容。
- 结果记录 Core、SDK、宿主与插件提交号、平台和设备类型。分别列出已通过、失败、跳过和未实测项目，区分模拟输入、双宿主回环与真机操作。
