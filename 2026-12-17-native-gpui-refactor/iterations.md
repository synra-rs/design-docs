# 原生版剩余迭代与交付

2026-12-19 · 工作清单。阶段签收仍以[验收矩阵](./verification.md)为准。按可独立使用的功能提交，每次只跑改动包的检查和相关场景。最终统一交付安装材料、版本对应表和手工验收步骤。

当前验收请使用[一次授权预览](#2026-12-19-本地预览)。前面各阶段记录中的逐项授权、按键确认和指针连接确认仅适用于旧版。

## 开发顺序

| 顺序 | 范围 | 交付条件 |
| --- | --- | --- |
| 1 · 桌面日常操作 | P0–P2、P4 | 已接入选区预览、授权剩余时间和后台提醒。[安装和启停](./p2-installed.md#安装审核与启停确认)已验证取消和失败恢复。桌面收件箱已支持重启后查看与定位，收到新任务时自动回到接收列表。 |
| 2 · 跨端协作 | P1、P3–P6 | 已对齐桌面和 Android 的收件分页、未加密提醒和校验状态。已覆盖 B03 指定设备授权、B04 配置查询、B05 目标切换和 B07 文件发送的本地场景。已接入[扫描广播失败](./p2-devices.md)和[同步结果分类](./p3b-sync-verification.md#发送结果)。实机重点核对失联释放、真实系统操作和回执丢失。 |
| 3 · 交付准备 | P0、P5、P7 | 已生成 Windows x64 Release、安装器与 Android 双架构调试包，附版本和校验值。[上游文件补查](./p7-cutover.md#补查上游文件)补齐 34 个第三方包的候选材料。干净环境、其他平台和实际系统集成仍待验。 |
| 4 · 统一验收 | P0–P7 | 用同一组候选版本完成下表。按平台记录通过、失败和缺环境的项目，验收后再更新 CURRENT-STATE 和 ADR，不自动发布。 |

## Windows 选区分享

[宿主代码](https://github.com/synra-rs/synra/commit/4d432317754b3b3b5f08bfb87ef36bb69b76ee5d)已接入 Starter 的获取所选文本请求。插件需要独立的 `platform:read-selection` 和发往请求设备的权限。请求到达时绑定原窗口和焦点控件。接收方点击预览后才通过 UI Automation 读取，核对来源、文本和目标后再分享一次。连接未加密，使用无敏感信息的样例。

仅支持提供 TextPattern 的非密码编辑或文档控件，单段单行，最多 500 个字符且不超过 1024 个 UTF-8 字节。失败时不模拟复制、不读取剪贴板。窗口变化、撤权、拒绝或过期不能向插件返回新读取的内容。预览后确认分享的是预览中的文本。

已用隔离控件覆盖选区读取与密码框拒绝，用双宿主和 GPUI 定向检查覆盖拒绝、撤权、迟到结果与再次确认。真实编辑器兼容性、托盘提醒和远端接收效果留到最终验收。

## 附件收件箱

- 桌面首页在没有活动传输时可打开「收件箱」。按 Esc 返回任务。点击「在文件夹中显示」时，宿主按本地请求编号重新定位，核对文件名和大小，再交给系统文件管理器定位。不会执行附件。此处不复核文件内容。
- Android 仍通过系统文件选择器导出，允许删除应用内的副本。两端共用同一份宿主查询，每页最多 50 项，额外检查一项来判断是否还有下一页。普通附件即使扩展名是 `.synra` 也不提供安装入口。
- 隔离目录和双宿主定向验证覆盖整页边界、异常目录、文件消失、关闭后丢弃查询、接收后重启和分块导出。Windows 文件管理器实际选中效果、Android 系统选择器留到真机检查。

## 插件权限与目标切换

桌面和 Android 在安装审核和运行授权中共用[宿主说明](https://github.com/synra-rs/synra/blob/49effe16afbba46f143a1c8f8cd88ff58eb3725f/crates/host/src/live/plugins/capabilities/description.rs)。插件自述单独标注。`device:send:*` 包括今后配对的设备。清单声明单设备权限时，宿主按原始标识限定范围。用户在插件页面选中一个目标不会自动收窄通配权限。

| 场景 | 本地隔离结果 |
| --- | --- |
| [B03 指定设备](https://github.com/synra-rs/synra/blob/49effe16afbba46f143a1c8f8cd88ff58eb3725f/crates/host/src/live/tests/plugins/roundtrip/scope.rs) | 三宿主，两台目标均已配对并在线。Wasm 组件只获准向第一台发送，向第二台发送未入队，第一台收到消息。 |
| [B05 目标切换](https://github.com/synra-rs/synra/blob/49effe16afbba46f143a1c8f8cd88ff58eb3725f/crates/host/src/live/tests/targets.rs) | 实际加载 Touchpad 和 Hotkey，用记录器代替系统输入。拖动结束后释放按键。改选目标后等原设备的回执到达，当前面板未显示旧结果。重开 Hotkey 需要重选，Touchpad 只标记上次使用的电脑。 |

## Starter 文件发送与对端检查

[0.2.7 文件发送](https://github.com/synra-rs/synra-plugin-starter/commit/0502014a7bd1906fcb9965d2cd30a352ded67e75)和[0.2.8 对端检查](https://github.com/synra-rs/synra-plugin-starter/commit/c73ac50cc670965efdd6b629a5abc8e180e3a62e)都在插件侧实现。桌面和 Android 使用相同组件与清单，宿主提供通讯、系统选择器、权限和用户确认。无需在宿主登记 Starter 专用入口。

- **B07 文件发送**　只在发送端安装 Starter，授予 `device:list`、`device:send:*`、`file:transfer:send`、`file:transfer:read`。在选择电脑之前点「发送文件…」，可选手机或电脑。宿主保管文件，插件只收到一次性句柄。双方确认后才传内容。插件按本次任务显示进度，以接收端确认的完成状态为准。关闭页面再打开能查看本次运行的记录，停用后清空。接收普通附件不需要安装插件。
- **B04 检查配置**　选择电脑后点「检查对端安装与权限…」。区分未安装、待授权、已停用、缺少指定权限和已启用。查询链接、剪贴板、选区或应用权限不会执行操作。6 秒未收到有效回复显示状态未知。只有对应目标和请求明确返回未安装，才显示「同步 Starter…」。发起检查 59 秒后撤下建议，重新检查或换目标淘汰旧结果。宿主仍须核对页面与凭据，收包、安装、授权、启用分别确认。
- **修复与验证**　[宿主修复](https://github.com/synra-rs/synra/commit/c45ca267ff17a6f36ae4e6415a34b53c0cc4e392)解决同一次检查安排超时和过期两次刷新时丢失凭据的问题。需配套更新宿主。Starter 0.2.8 的 26 条单测、真实插件双宿主 3 条和移动端 Rust 接口 2 条通过，覆盖权限与取消、过期结果、同步确认不可重用和空宿主收件。GPUI 已用 0.2.7 走通发送入口和收件箱。新版真机文件选择与跨机安装仍待验。

## 三个插件共用对端检查

[SDK 的可选 PeerCheck 组件](https://github.com/synra-rs/synra-core/blob/5c8688f63334c32fd4e0d24b382e875b75351b0b/crates/synra-plugin-sdk/src/peer_check.rs)统一处理检查提示、请求关联、超时和一次性同步确认。独立插件开启 `peer-check` 后，在用户选择电脑并点击检查时调用。宿主继续校验权限、目标和同步凭据。未使用此组件的插件无需引入事件解析依赖，WIT 契约不变。

| 插件 | 首次检查 | 返回操作页后 |
| --- | --- | --- |
| Starter | 查询安装状态，可逐项检查四种权限 | 用户选择具体操作才发业务请求 |
| Hotkey | 查询模拟按键权限。等待快捷键回执时不提供检查入口 | 还需双方消息授权、系统支持及接收方逐次确认 |
| Touchpad | 查询指针权限。进入控制会话后不提供检查入口 | 用户必须再点「请求控制」，并在电脑确认 |

[移动接口测试](https://github.com/synra-rs/synra/blob/cc0f709a95a5c310242eb72df8ce6c06a6b967db/crates/mobile-ffi/src/tests/setup.rs)只给控制端设备列表和发送权限。三个真实 Wasm 包分别验证未安装、取消同步、拒绝重复确认及安装后复查。未模拟按键、未打开指针会话。另通过四项宿主回环，覆盖 Starter 多权限、Hotkey 布局、Touchpad 两端授权隔离与切换目标。仍需真机检查操作效果。SDK 11 条单测、1 条文档测试，三个插件共 63 条单测通过，原 Starter 的超时和回执匹配测试已迁入 SDK。

## 2026-12-19 本地预览

当前使用 `target/preview-quick-access`。Windows 和 Android 对应 [App 2cd10df](https://github.com/synra-rs/synra/commit/2cd10dfb6b92af40374ac1635ca0c12b217038b2)，[构建脚本](https://github.com/synra-rs/synra/blob/2cd10dfb6b92af40374ac1635ca0c12b217038b2/scripts/native-revisions.ps1)固定了三个插件的提交，Core 和 SDK 沿用上一版。完整摘要见目录内的 `SHA256SUMS.txt`。

| 产物 | SHA-256 前 12 位 | 验收重点 |
| --- | --- | --- |
| Windows x64 主程序 | `464762C8DB03` | 从托盘退出旧版，用 `Start-Synra.cmd` 沿用预览资料 |
| Windows x64 安装器 | `DCB8C9612BEB` | 在干净环境单独验收 |
| Android Debug APK | `004916CC16D4` | 与新版 Windows 宿主配对 |
| [Starter 0.2.11](https://github.com/synra-rs/synra-plugin-starter/commit/c403c8cd10cc869249fc12474fa13817a46484e4) | `4B3774BCE4C8` | 直接写入剪贴板和打开 HTTPS 链接。回传选区和启动程序仍需确认 |
| [Hotkey 0.1.2](https://github.com/synra-rs/synra-plugin-hotkey/commit/f2af8bf078cd75625e2498ac667b0eb9abcd85f2) | `20B225EDE022` | 记事本保持前台，手机依次发送全选、复制、粘贴和撤销，核对实际效果和回执 |
| [Touchpad 0.2.2](https://github.com/synra-rs/synra-plugin-touchpad/commit/de7b74f42763396d7b082b2dfcc43b04f5398788) | `DD1C60C3533B` | 手机点击「开始控制」后电脑无需确认。拖拽中切后台应释放鼠标 |

使用可信局域网和无敏感信息的样例。旧插件先停用，再导入新版并点「升级并启用」。同步仅适用于对端未安装的插件，不覆盖已有安装，也不复制设置。两端的真实系统动作仍待人工验收。

### 上一版预览记录

本地工作区 `target/preview-c9c1713` 中，Windows 和 Android 使用 [App c9c1713](https://github.com/synra-rs/synra/commit/c9c1713fe7d52286201d1f4851914db6d180ae15)，均已接入[发送前核对](./p3b-file-verification.md#发送前核对)与[解除操作的二次复核](./p5-devices.md#解除操作的二次复核)。Windows 包含[插件长页面与焦点滚动](./g4-focus-lifetime.md#长页面键盘导航)及[设置与安装审核的键盘导航](./g4-focus-lifetime.md#主窗口设置与插件审核)。Android 包含[设备链接](./p5-devices.md#android-设备链接)和[建连期间失去前台的处理](./p6-foreground.md#建连期间失去前台)。两端共用 [Core bc20092](https://github.com/synra-rs/synra-core/commit/bc20092d8627b81c0e032743899ddcc605e9c9db)。已验证[回执丢失与传输途中地址变化](./p3a-file-verification.md#发送端如何处理回执丢失)。Windows 还可测试[设备链接](./p2-devices.md#windows-设备链接)。本轮修复了[已吊销插件的启用与卸载](./p2-publishers.md#拒绝启用后仍可卸载)，并通过[移动插件集成检查](./p5-sync-release-verification.md#移动插件集成检查)。三个插件沿用 [SDK 联调版本](https://github.com/synra-rs/synra/commit/cc0f709a95a5c310242eb72df8ce6c06a6b967db)。目录附 `验收说明.md` 和 `SHA256SUMS.txt`。构建产物不进 Git。

| 产物 | SHA-256 前 12 位 | 本机检查 |
| --- | --- | --- |
| Windows x64 主程序 | `C378178089CB` | Release x64 图形程序。已检查版本和导入库。[窗口图标与 DPI 实测](./p7-cutover.md#窗口资源与安装复测)沿用上轮记录 |
| Windows x64 安装器 | `4F873DCC6E24` | 450 项普通依赖、22 项仅构建依赖、37 个直接导入 DLL。本轮未重复隔离安装、替换和卸载检查 |
| Android Debug APK | `53765BA2D13B` | `com.synra.app.nativepreview`，复查 arm64-v8a 和 x86_64 两个架构 |
| [Starter 0.2.10](https://github.com/synra-rs/synra-plugin-starter/commit/e2793bad456ae6fad9131eedb61262acae74c291) | `3A5FC84514CC` | 18 个导入通过校验。若之前已安装 Starter，请核对此版本 |
| [Hotkey 0.1.1](https://github.com/synra-rs/synra-plugin-hotkey/commit/15526fb1b8ae2fa70232b3d01a31405753081a4d) | `BCD261DA6C7F` | 11 个导入通过校验 |
| [Touchpad 0.2.1](https://github.com/synra-rs/synra-plugin-touchpad/commit/5da5ed03e3e3fcde334a8b36c154fe78c0bdb90d) | `2B6978C7E17E` | 8 个导入通过校验 |

Windows 双击 `Start-Synra.cmd` 使用独立资料，与 fb9f40c 预览共用 Windows 资料目录。Android 同包名调试版可能复用资料。先用空宿主配对，再只给手机安装 Starter，给电脑发普通附件，然后检查电脑并请求同步。连接未加密，限可信网络和无敏感内容的样例。系统关联走默认资料，仅在干净测试环境检查。本轮没有正式发布，iOS、macOS 与 Linux 没有本轮安装产物。

## 最终一次人工验收

| 环境 | 操作与观察 |
| --- | --- |
| Windows 桌面 | 核对桌面窗口与托盘图标。检查设备链接从复制到调起的完整过程、中文组合输入、跨屏缩放、托盘隐藏与唤醒。检查确认提示是否可见，失焦后敏感内容是否收起。设置和插件窗口内用 Tab 和 Shift+Tab 遍历长页面。安装审核时用 Page Down、Home 和 End 读完权限与警告，核对未自动确认。 |
| 两台隔离设备 | 无插件发现、配对、重启、屏蔽、解除配对，核对取消时原关系保留、解除时仅清除本机记录。发送附件和同步插件前先核对设备信息、发送内容与未加密提醒。分别测试取消、同意、拒收、传输途中切换地址和接收完成时断网。回执不明先查对方接收记录。重启后查找已保存的普通附件。 |
| 插件与系统动作 | 点一次「安装并启用」，核对本机支持的声明权限默认全开。对端点一次「接收并启用」，校验通过后直接使用，无需另行授权或启动。拒收或校验失败时不运行，普通附件仅保存。按上表核对系统动作，网络中断不自动重发。停用、卸载后无残余入口。 |
| Android 真机与 Windows | 双向分享设备链接，核对仅按 ID 定位且不自动配对。两台目标间切换，重开 Hotkey 重新选，Touchpad 只恢复候选。手机确认后立即切后台，核对恢复时没有自动连接。再测拖动中失焦、锁屏、断线与撤权，确认按键和指针释放。 |
| 干净系统 | 安装、更新、协议关联、卸载和用户资料保留。按[切换条件](./p7-cutover.md)另列平台缺口，不把 Windows 结果外推到其他平台。 |
