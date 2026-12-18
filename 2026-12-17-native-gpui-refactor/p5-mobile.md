# P5 · Android 原生化与 iOS 可行性

[上一步 P4](./p4-hotkey.md) · [总览](./README.md) · [下一步 P6](./p6-touchpad.md)

**主交付**　Android Compose 与桌面 GPUI 使用同一个 Host 契约和同一个已签名 Hotkey 组件。**独立验证**　SwiftUI、iOS Wasm 执行与分发。P1 定下边界时即可启动最小技术验证，不必等待所有页面完成。

## 5.1 先验证最昂贵的假设

[第一轮验证记录](./p5-android-verification.md)覆盖 UniFFI、Compose、两个 Android ABI 和模拟器应用生命周期。[第二轮验证记录](./p5-plugins-verification.md)覆盖签名 Hotkey 在 Android 模拟器的实际执行和 Windows 双端回环。[第三轮验证记录](./p5-sync-release-verification.md)覆盖模拟器与 Windows 测试宿主双向同步、权限变化、Release 加载与连续热键回执。首页已接入[本机改名、扫描与设备筛选](./p5-devices.md)和[设备链接](./p5-devices.md#android-设备链接)。插件管理已增加[外部插件包导入](./p5-external-packages.md)、[审计与保留期](./p5-audit.md)和[发布者密钥](./p5-publishers.md)。后续须在实体设备验证配对、授权、控制和回执。

| 小样 | 必须观测 | 失败后的选择 |
| --- | --- | --- |
| Rust 绑定 | Kotlin/Swift 创建 Host，读快照，订阅，取消，重复关闭 | 优先缩小绑定面，分离生成器和平台问题 |
| 组件执行 | arm64 真机加载实际 Component，执行 lifecycle、views 和受限导入 | 记录编译器、执行后端、系统限制和启动成本，阻止声明平台支持 |
| 生命周期 | 前后台切换、系统回收、重建、断网恢复 | 只恢复可重读状态，控制须重新确认 |
| 交互成本 | 批量设备列表、快速按钮、触点批次的复制与延迟 | 先合并跨语言批次，再决定是否需专用传输接口 |

现有 `synra-plugin-host` 使用 Wasmtime 38 系列并启用 Cranelift。桌面能运行不代表移动平台可以直接执行同一引擎配置。两端先以锁定版本验证真实组件、权限、燃料与超时。对 iOS 分开评估解释执行、可信构建产物与发行渠道限制。参阅 [Wasmtime Pulley](https://docs.wasmtime.dev/examples-pulley.html) 和 [Apple 审核指南](https://developer.apple.com/app-store/review/guidelines/)，重点核对 2.5.2、4.7 和具体分发方式。解释器可用性与商店接受条件分别留证。

### 连续操作验证

[热键分段计时](./p5-hotkey-latency.md)复现并修复设备列表读取耗尽发送配额的问题，分别记录 Windows 双宿主、Android 模拟器虚拟网络和 adb 双向转发。真机需保留相同的提交、回执、绘制和实际执行次数统计。

### 附件与插件包

[附件验证记录](./p5-attachments-verification.md)覆盖 Android 系统文件选择、插件发起与宿主确认、对端接收、重启另存。两种传输按协议类型分流。只有插件包能从收件记录进入安装审核。普通附件即使同名同内容也只能保存、另存或删除。

## 5.2 共享 Rust 绑定

已采用 [UniFFI](https://mozilla.github.io/uniffi-rs/latest/)。`mobile-ffi` 暴露粗粒度调用，逐个验证 Kotlin 与 Swift 的对象寿命和出错路径。WIT 只用于 Wasm 边界。绑定生成器与 Rust 运行库同版本，生成代码在 CI 复核。

| 接口草案 | 设计要求 |
| --- | --- |
| `start / shutdown` | 应用拥有单一 Host，页面无权销毁全局运行时。多次 shutdown 安全 |
| `snapshot / subscribe / cancel` | 不可变 DTO、epoch 与游标，回调只入队，界面在主线程更新 |
| `library / decide_install / manage` | 目录修订号独立更新。审核请求一次有效，操作需匹配宿主代次、插件 ID 和权限修订 |
| `prepare_sync / decide_sync` | 只读检查和发送分离。管理页与插件页分别持有一次性方案，插件页还要校验发布代次。网络操作在后台运行 |
| `incoming_package` | 仅可操作当前宿主代次的插件收件。接收、审核、安装、授权和启用逐步确认 |
| `begin_file / append_file / finish_file / decide_file` | 点击凭据只消费一次。系统选取、分块暂存和独立确认共享期限，插件不接触系统 URI |
| `incoming_file / saved_files` | 收件动作校验宿主代次和传输类型。已保存项脱离短期流水，按请求编号倒序分页。[收件箱](./iterations.md#附件收件箱)返回 `SavedPage { files, more }`，界面按 `more` 显示翻页入口 |
| `open_saved_file / next_chunk / remove_saved_file` | 只接受宿主编号，流式导出，删除仅作用于明确确认的私有副本 |
| `open_panel / dispatch / changed / observe` | 返回已校验视图，Rust 校验控件与页面凭据。订阅只传变化提示，收到提示后按需重读 |
| `hide / refresh / dismiss` | 挂起后旧输入失效，恢复时重新授权读取。退出时先取消订阅再释放页面，避免同步唤醒重入 |
| `resolve_prompt` | 只来自可信原生确认组件，检查来源、期限与决定是否已执行 |
| `begin_package / append_package / review_package / cancel_package` | 系统授权读取，受限暂存，审核完成或失败即清理。附件另走独立审批 |
| `rename_device` | 校验会话和编辑时的原名，保存后由宿主通知发现服务 |
| `start_scan / cancel_scan` | 启动短时发现，通过首页快照中的请求编号取消当前轮次 |
| `decide_publisher` | 对照本次目录请求、发布者、指纹和原决定提交信任、吊销或重置，宿主串行复核 |
| `push_samples` | P6 批量传入，固定字段与容量，无逐触点跨语言回调 |

错误返回稳定代码与参数。Rust 内部错误和 panic 不跨语言边界展开。取消后可能已有回调在途，以代次再次过滤。UI 重组不创建新订阅。只对已声明线程安全的对象跨线程共享。

## 5.3 Android 实施顺序

1. 新建独立 Gradle 工程，接手 `src-tauri/gen/android` 内的应用标识、权限、文件关联、深链与图标。清点原 `MainActivity`、`PluginActivity`、Tauri 自动生成代码和自定义修改。测试包使用独立标识，避免覆盖现有资料。
2. 固定 Android SDK、NDK、Rust 目标与 ABI。先覆盖 arm64 真机和 x86_64 模拟器。CI 检查每种 ABI 均有对应原生库、绑定与依赖。Release 开启实际打包配置后再测加载。
3. 进程级容器持有 Host。按 [Android 架构建议](https://developer.android.com/topic/architecture/recommendations) 使用 ViewModel 暴露 UI 状态，Compose 用 `collectAsStateWithLifecycle` 收集。旋转仅重建界面；进程重建重新校验身份、授权和任务。
4. 接入首页、设备、配对、设置、插件管理、任务审批。将原 PluginActivity 的返回栏与返回键迁移到宿主导航。先关最上层弹窗，再退出插件，最后按宿主退出策略处理。控制页面离开时先停止输入。
5. 复用 P3 校验后的树，由 Compose 组件按稳定 ID 渲染。对比 P4 语义样例，允许字体、导航和控件外观遵循 Android。权限确认由宿主绘制。系统文件选择器返回的内容 URI 不直接交给插件。
6. 显式定义后台行为。失焦、切后台和锁屏撤销实时控制。后台传输是否可持续由平台生命周期与任务能力决定，经真机验证再承诺。重返前台重读待处理任务与授权状态。
7. 用首份首页快照完成布局后的回调报告 `reportFullyDrawn`，同时记录首帧与首次可交互时间。参照[旧模拟器记录](../2026-12-17-product-and-performance/13-android.md)，分开报告模拟器和真机。

## 5.4 iOS 独立里程碑

- **I0**　在 macOS 构建绑定与开发包，模拟器和实体设备分别启动，调用受限组件。先完成运行时与分发评审。
- **I1**　按 [SwiftUI 状态管理](https://developer.apple.com/documentation/swiftui/managing-model-data-in-your-app) 建立主线程模型。接入配对、原生审批、插件语义树、文档导入与场景失活收尾。
- **I2**　同包联调、可访问性、后台恢复、安装和签名验证。必要时设计明确受限的发行范围并单独决策。没有实际证据时标记未支持，禁止用模拟器结果代替上架可行性。

## 5.5 真机签收

1. 先只在手机安装 Hotkey。选择未安装该插件的电脑，进入同步确认后取消，确认电脑没有收到安装请求。再明确确认同步，核对两端最终包摘要一致。
2. 电脑端先拒绝插件运行或模拟按键授权，手机显示对应配置缺口。电脑端随后授予所需能力并启用，手机重新检查。用一次受控操作核对平台执行与业务回执。Hotkey 的插件授权和 Touchpad 的每次控制同意分别测试。
3. 随后模拟误选目标、网络断开、快速旋转、后台切换、撤权和进程重建。验证设备状态、服务数量、回执归属与执行次数。另测“已启用但系统拒绝执行”，确保配置检查没有被当作业务执行结果。

4. 从真机系统选择器分别选择本地与云端文件，检查返回、慢读、取消、授权失效和独立发送确认。与 GPUI 宿主双向传输并比对摘要。覆盖同名附件、空间不足、弱网、进程重建后另存和删除私有副本。
5. 从文件管理器直接打开签名包，再分享一组含损坏包和有效包的文件。检查待导入提示、名称草稿、当前审核和进程重建。记录提供方返回的 MIME、读授权有效期、打开计数与取消延迟。忽略后不能打开文件，完成审核前不能安装。

完整记录机型、ABI、包摘要、耗时、崩溃和取消后残留订阅。P5 以 Android 真机完成主流程为准。iOS 状态独立登记，不能从 Android 推断。
