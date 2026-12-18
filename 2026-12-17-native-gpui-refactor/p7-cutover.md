# P7 · 系统集成、全原生切换与旧链路退役

[上一步 P6](./p6-touchpad.md) · [总览](./README.md) · [验收表](./verification.md)

**目标**　从干净检出构建、安装并运行原生应用和三个独立插件。最终产品不包含兼容 Web 壳。P2 开始逐项做平台集成，P7 统一核对剩余缺口并移除依赖。

## 7.1 系统能力由谁接手

Windows 已接入[插件包启动参数、二次启动交接和 GPUI 拖放](./p7-launch.md)，并完成[预览包隔离安装测试](#windows-x64-预览包实测)。系统注册与干净环境安装仍须单独验收。

按 [G5 系统集成](./desktop-platform.md) 逐平台签收。单实例普通唤醒与带文件路径或 URL 的再启动分别验证。旧前端退役前按 [G3 页面迁移](./desktop-pages.md) 留下原用例和新行为测试的对应记录。

| 现有职责 | 原生替代方向 | 必测场景 |
| --- | --- | --- |
| Tauri 窗口、菜单和退出 | GPUI 应用、窗口和操作系统事件适配 | 关闭隐藏、再次唤起、托盘退出、最后一个窗口释放 |
| 托盘与全局快捷键 | 试验 `tray-icon`、`global-hotkey` 或薄平台适配器 | 与 GPUI 主线程共存，菜单回调切回应用线程，冲突可恢复 |
| 开机启动 | [Windows 登录启动](./p2-system.md)按用户选择注册并回读，卸载按类型、命令和长度判断归属 | 已测拒绝写入、路径冲突和隔离卸载判断。真实登录、系统禁用及卸载清理待验 |
| 单实例、深链、文件关联 | 复用 `instance`，由启动参数和平台事件统一分发 | 已运行和未运行、重复事件、非法 URI、含空格或中文的路径 |
| 选择器、拖放、通知 | 平台原生选择器与现有平台能力 | 取消无副作用，内容 URI 和桌面路径按不同语义处理 |
| 配置、缓存和诊断 | 保持应用标识与目录规则，显式注入路径 | 只读目录、磁盘不足、崩溃后重启、日志脱敏 |
| 插件安装与更新 | 原有签名校验、来源信任、版本策略与逐端确认 | 被篡改、降级、撤销发布者、更新新增能力和安装中断 |
| 应用打包与分发 | 各平台原生构建和安装流程 | 安装、覆盖安装、卸载、离线启动和签名核对 |

表中的 crate 是技术验证候选。先验证线程、窗口句柄和 OS 事件循环要求，禁止再启动一个竞争性的 UI 主循环。托盘不可用时保留窗口、可见的退出和恢复路径。应用更新与插件更新分别设计，不能沿用插件签名判断应用更新是否可信。

## 7.2 分平台交付

- **Windows**　先生成 Release 可执行文件和隔离安装包，复核图标、版本资源、DPI、中文路径、快捷方式、深链、文件关联、运行库和卸载行为。普通用户权限下运行，记录干净虚拟机与真实 GPU 机器结果。
- **macOS**　核对 [Metal 工具和字体](https://gpui.rs/docs/platforms/macos/)、应用包、菜单、Dock、文件打开事件、权限提示和签名流程。隐藏、关闭和退出分别验证。
- **Linux**　按[官方平台说明](https://gpui.rs/docs/platforms/linux/)验证 X11 与 Wayland，记录驱动、字体、显示服务和桌面环境。托盘、全局快捷键或系统输入不可用时禁用相应功能并说明原因。
- **Android**　独立 Gradle 与 Rust 构建，验证 APK 内各 ABI、权限、文件选择器、返回、安装和应用数据生命周期。确认不再有生成的 Tauri Activity 或网页资源依赖。
- **iOS**　按 [P5](./p5-mobile.md) 逐项签收。未验证前不计入支持平台。平台未具备插件能力时明确限制，不能暗示用户可以加载任意外部插件。

### Windows x64 预览包实测

#### 窗口资源与安装复测

2026-12-19 · [App cd52c77](https://github.com/synra-rs/synra/blob/cd52c77c46c0bb454817f1133d821c11033944be/packaging/windows/README.md) · Windows x64，版本 0.1.0。使用开发机缓存，在中文和空格路径运行 `windows-package.ps1 -TestInstall`。安装测试使用禁用真实注册的独立安装器，安装的主程序与预览包逐字节核对摘要。

- [桌面资源](https://github.com/synra-rs/synra/blob/cd52c77c46c0bb454817f1133d821c11033944be/crates/desktop/windows/synra.rc)和 [NSIS](https://github.com/synra-rs/synra/blob/cd52c77c46c0bb454817f1133d821c11033944be/packaging/windows/setup.nsi) 共用已有的十尺寸 Synra 图标。安装器和主程序提取出的 32 像素图标一致。文件和产品版本均为 0.1.0，数字文件版本为 0.1.0.0。托盘从应用内读取图标组 1 的单测通过。
- [隔离启动](https://github.com/synra-rs/synra/blob/cd52c77c46c0bb454817f1133d821c11033944be/scripts/windows-install-check.ps1)检查了已安装程序的 GPUI 演示窗口。窗口类有图标，DPI 感知模式为 PerMonitorV2。采样 82 个运行模块，未检出网页运行时。托盘实际显示、跨屏缩放、文字和点击位置仍需实机核对。
- 复测了缺少两种运行库、外部目录保护、文件占用时更新失败、替换模拟旧程序、卸载保留外部文件以及登录项和协议归属模拟。未注册系统关联，未做不同发行版本间的真实升级和回退。产物见[本地预览](./iterations.md#2026-12-19-本地预览)。

#### 运行库检查

**2026-12-19**　[安装器修订](https://github.com/synra-rs/synra/commit/99f58d3f73ec021436b1dee789311adac487e62a)按本次 Release 实际导入，写入前检查 64 位系统目录中的 `VCRUNTIME140.dll` 与 `icuuc.dll`。本地隔离安装器分别模拟两种文件缺失，新装未创建应用目录，升级保留旧程序。正常安装后演示窗口可启动和关闭，外部目录拒绝、占用时更新失败、替换与卸载保留测试文件均通过。生产安装器不包含缺失模拟入口。检查只判断文件存在，不验证版本，也不下载或随包分发运行库。[当前预览版本与摘要](./iterations.md#2026-12-19-本地预览)。

新一轮[宿主与插件隔离验证](./p7-host-isolation.md)补充随机插件身份、实际可执行文件和 APK 内容检查。下表保留各轮对应的构建记录。

**2026-12-18 回归**　[桌面 86c46a7](https://github.com/synra-rs/synra/commit/86c46a7c463d398e2221decbdc8b051fde5a32c6)在下述开发机复测。生产依赖与构建依赖合计 467 项，38 条导入记录对应 37 个 DLL（忽略大小写），安装后演示窗口采样 81 个模块。脚本未检出网页运行时。隔离安装、归属冲突、锁定更新、替换、登录项与协议归属模拟、保留外部文件并卸载均通过。未操作真实系统注册，未发布。

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `synra-desktop.exe` | 43,267,584 | `E6ACAFE7C74F3D3718CA9A58473ABBB0E8F81B50762CF688ECFA8E5B4E57F2DA` |
| `Synra-0.1.0-windows-x64-setup.exe` | 10,805,957 | `60B01D5E9143C287CC07E5DD75B3591050E5A392BA64B80A695CAB6A7F385C9A` |

[打包清单 3b20007](https://github.com/synra-rs/synra/commit/3b20007cd260f9e1090b38b5bcc83402d4837a94)在同一环境再次构建。应用与安装包的摘要均与上表相同。普通依赖图有 445 项，包含应用自身。加入构建依赖后新增 22 项。467 项中有 450 项来自 crates.io，17 项来自本地工作区。报告中未声明许可证的 3 项是 `synra-desktop`、`synra-host`、`synra-ui`，本轮未替项目选择许可证。

报告中的 DLL 已按不区分大小写去重。元数据缺失或同名同版本有多个来源时拒绝生成清单。报告不含本机路径。该清单没有覆盖嵌入资源、系统组件或 NSIS 自身，发行前仍需做许可审查。

#### 初次测量

2026-12-18 在开发机使用 Rust 1.100.1、Windows SDK 10.0.19041.0、GPUI 0.3.0 与 NSIS 3.13。原生仓库执行 `.\scripts\windows-package.ps1 -TestInstall`。构建入口见 `packaging/windows/README.md`。工作区与缓存已存在，未在干净虚拟机验证。

| 证据 | 结果 |
| --- | --- |
| 构建来源 | `cargo build --frozen --release`，核对 Cargo 输出的应用路径及功能，排除 `smoke`。默认生产依赖与构建依赖按名称和版本去重共 455 项，程序直接导入 36 个 DLL。规则未检出 Tauri、Wry、WebView 或第三方 GPUI 组件库。 |
| 进程观察 | 隔离安装后以 `--demo 8` 启动，定位子进程的 GPUI 窗口。最终复测采样 81 个模块和当时的直接子进程，未检出 WebView、WebKit、CEF 或 Electron，发送正常关闭请求后退出。这是单次采样。 |
| 安装边界 | 含中文与空格的隔离目录首次安装、归属冲突拒绝、锁定时保留旧内容、释放锁后替换及摘要核对、卸载保留外部文件均通过。旧版本用占位文件模拟。测试安装器不压缩，编译时移除系统注册模块。 |
| Release 应用 | 39,308,800 字节，SHA-256 为 `11F7B46275292144D4DBE663845415F95D424B5D632F5B874200CB131AA2F769`。 |
| 未签名预览包 | `Synra-0.1.0-windows-x64-setup.exe`，9,650,482 字节，SHA-256 为 `37F16225700CDDB244556A8A196A640585EFAF677B5ED071C45EAF566AC8C7E5`。摘要只对应本次本地产物，重建以同目录 JSON 报告为准。 |

真实预览包选择当前用户安装，计划写入开始菜单、卸载项和 `.synra` 打开方式，保留默认应用选择。后续已增加[分享协议注册与隔离复测](./p7-share.md)，仅在协议空闲时注册。尚未运行真实注册逻辑。未携带 `VCRUNTIME140.dll`。仍需验证运行库版本兼容、真实版本升级、安装中断恢复、断网宿主、系统注册、托盘、网络规则及第三方许可。未做签名或发布。

### Windows 许可文件复核

2026-12-19 使用[离线收集脚本](https://github.com/synra-rs/synra/blob/2dbd1451210b04673dfc3f77b264e7e60d09885b/scripts/windows-notices.ps1)核对 App 1b83e81、App ec5fe38、App d4ee5a9 和 [App fb9f40c 预览](./iterations.md#2026-12-19-本地预览)的主程序、安装器和冻结依赖图。可在打包后运行 `./scripts/windows-notices.ps1`，查看 `target/windows/Synra-0.1.0-windows-x64-notices.json` 的 `review` 与 `packages[].issues`。文件供本地核对，未加入安装器。

- 共 472 个 Rust 包。420 个 crates.io 包找到候选许可文件。共核对 767 条文件引用、273 份去重后的文本摘要。App 1b83e81 连续两次生成的 JSON 摘要一致。App ec5fe38、d4ee5a9 与 fb9f40c 重建时仍为 273 份文本和 52 项待复核。
- 35 个 crates.io 包在扫描范围内没有找到许可文本，其中 32 个在普通依赖图中，3 个仅构建时使用。另有 17 个本地包未扫描，其中 synra-desktop、synra-host、synra-ui 缺少 Cargo 许可声明。
- 发布前按包和版本继续核对缺失文件、正文及署名，另查嵌入资源、安装器和运行库。本次没有判断许可适用性，未覆盖其他平台。

### 补查上游文件

2026-12-19，用 [App 320c3b1 的脚本](https://github.com/synra-rs/synra/blob/320c3b1bd90a18b0c05ec31f1e881a000a74d87c/scripts/windows-notices.ps1)复核同一份 fb9f40c 预览。只更新交付工具，没有更换预览版主程序、安装器或依赖。

```powershell
./scripts/windows-notices-check.ps1
./scripts/windows-notices.ps1 -Upstream Fetch
./scripts/windows-notices.ps1 -Upstream Cache
```

- [固定清单](https://github.com/synra-rs/synra/blob/320c3b1bd90a18b0c05ec31f1e881a000a74d87c/packaging/windows/notice-pins.json)记录 14 个源码提交的 25 条文件引用。收集时按上游 Git 树核对文件大小和对象 ID。脚本核对当前包名、版本、Cargo 记录的提交和文件 SHA-256，拒绝版本串用、源码标记为 dirty、摘要不符或来源不匹配。未声明仓库的两个 Cranelift 包按同一 Wasmtime 提交定位。
- 在缺少文件的 35 个第三方包中，31 个普通依赖和 3 个仅构建依赖找到候选文件。剩余的 [seahash 4.1.0](https://docs.rs/crate/seahash/4.1.0/source/Cargo.toml) 由 GPUI 0.3.0 引入，声明 MIT。请求上游对应提交的 LICENSE 返回 HTTP 403，暂未核实正文。17 个本地包仍单列，其中 14 个声明 MIT，3 个未声明。
- 扩展报告 `target/windows/Synra-0.1.0-windows-x64-notices-upstream.json` 的 `packages[].upstream` 单列候选文件，`missingRegistryTexts` 只剩 seahash。原始 52 项复核标记保留。清空本次缓存后下载与离线重跑的报告 SHA-256 均为 `9F00AFAA63F8968236BA8AF4F32E06638A29209851215AA3817B71F03D7ACA0A`。已逐一核对 283 份文本摘要，默认离线报告未变。
- [复测与维护说明](https://github.com/synra-rs/synra/blob/320c3b1bd90a18b0c05ec31f1e881a000a74d87c/packaging/windows/README.md#补查上游许可文件)。报告留在本地。发布前仍需核对各包许可适用范围和最终随附的文件。

## 7.3 移除顺序

每一步先列出生产读取方、写入方和测试，再删除旧路径。原有回归覆盖必须迁到对应行为测试，不能只删除失败的 Web 测试。

1. **固定新契约。** 保存基准提交、构建配置、资料快照和新包摘要。更新 Starter、Hotkey、Touchpad、清单 schema、SDK、CLI、示例和官网。新包全部重建并重新验签。
2. **替换 Web 专属测试。** 将 JS testkit 的错误、授权、注册表、事件和主题样例迁为 Rust 测试或跨端夹具。保留输入、双端同步、传输、撤权、安装和升级覆盖。先启用替代 CI。
3. **移除插件网页链路。** 注入脚本、Vite facade、`plugin_ui_ready/rpc`、自定义网页协议、旧页面权限、HTML 服务和 `ui.zip` 处理退出。保留受限资源读取、会话校验、动作声明、上传预算和失效清理。
4. **移除旧宿主。** 停用 Vue 页面、Pinia、Vue Router、xterm、Tauri wrappers、系统插件、旧移动生成工程、能力配置和打包脚本。将构建与发行入口切到独立的原生 App 仓库，更新贡献指南、AGENTS、版本检查和路径约定。
5. **处理跨仓库依赖。** 逐项审查 `synra-js` 的客户端、协议生成、测试、主题和其他消费者。只移除应用与插件对它的依赖。文档站、历史仓库和无关工具不在清理范围内。
6. **审查发布物。** 对所有所选平台执行依赖树、二进制动态依赖、归档内容、安装后进程与离线启动检查。检查构建过程中没有下载前端资源。列出第三方许可、软件物料与平台能力矩阵。

## 7.4 切换判定

- [ ] 用没有 Node.js、Tauri CLI 和前端产物的干净构建环境完成原生程序与插件构建。Android 另需 JDK、SDK、NDK，Apple 需相应工具链。
- [ ] 宿主默认无插件，正常发现、配对、任务管理和诊断。通过[角色验收](./verification.md)以及 P4–P6 所有强制正确性用例。清空插件后重新检查首页、设备和历史，不残留可执行入口。
- [x] [宿主与插件隔离验证](./p7-host-isolation.md)使用运行时生成的插件 ID 和事件全名，双端安装、运行、撤权、卸载均通过。审查生产路径、测试、示例及文档中的插件引用。
- [x] Windows x64 预览包依赖、导入表及隔离演示窗口采样未见应用创建的 WebView 或旧网页运行时。检查范围见[实测记录](./p7-host-isolation.md)。
- [ ] 在其余签收平台复查实际安装后的进程、注入脚本及网页运行时依赖。系统已有 WebView2 的安装状态不作为证据。
- [ ] 签收平台有版本、构建、安装、设备与性能证据。用户授权、数据安全、控制释放问题全部关闭。性能偏差有复测和明确处理决定。
- [ ] 更新 `CURRENT-STATE.md`、ADR 和文档目录，单独标记历史设计与新实现。仅在完成验收后修改已实现状态。

## 7.5 切换失败

阻止当前候选包进入发布流程。保留失败包、最小复现和脱敏日志。用上一组通过验收的代码和匹配测试数据独立复现。若原生实现已写入新格式，禁止旧程序直接读写同一资料目录。只恢复明确的隔离测试快照，用户资料保持原样。无需长期保留双栈，也不自动发布、推送或重签任何生产产物。
