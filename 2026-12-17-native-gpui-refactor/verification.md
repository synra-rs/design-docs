# 验收矩阵、性能测量与交付记录

[总览](./README.md) · [P7 切换](./p7-cutover.md) · [原生宿主与 Core 优化验证](./native-optimization.md) · [参考依据](./references.md)

本页是执行清单。旧基线已有测量记录。新程序尚未完成整阶段验收，空白项必须保留为待测。按“通过、失败、阻塞、待测、明确不适用”记录，注明对应构建、设备和证据。

## 1. 阶段签收表

| 阶段 | 最小可运行成果 | 强制回归 | 状态 |
| --- | --- | --- | --- |
| P0 | Windows GPUI Release | 中文组合输入、缩放、托盘恢复、后台任务销毁 | [关窗与泄漏检测](./gpui-regression.md)通过，系统输入法、缩放和真实托盘仍待验 |
| P1 | 无界面的双 Host | 启动失败、端口释放、事件缺口、慢订阅者、维护任务 | [本地六项回归](./p1-host.md)通过，阶段级矩阵和远端联调另验，未签收 |
| P2 | 接入真实 Host 的桌面应用 | 四个页面、配对、任务终态、超时拒绝、系统唤醒 | [首页引导和插件收藏](./p2-home.md)、[设备管理](./p2-devices.md)与[一万行列表回归](./p2-device-list.md)、插件和[本机设置](./p2-name.md)均有入口，[诊断](./p2-diagnostics.md)、[主题](./p2-theme.md)、[语言](./p2-language.md)、[异常退出恢复](./p2-recovery.md)、[Windows 系统入口](./p2-system.md)、[文件接收提醒](./p2-receipts.md)、[发布者密钥](./p2-publishers.md)、[插件更新检查与签名升级](./p2-updates.md)、[发现与首次安装](./p2-discovery.md)、[已安装插件搜索](./p2-installed.md)、[额度与审计](./p2-audit.md)和[全局搜索](./p2-search.md)已接入，跨机测试待验 |
| P3 | 无界面调用、原生 UI 组件与校验器 | 真实 WIT 调用、跨端事件与回执、非法树、配额、授权变化、旧句柄拒绝 | 双端回环、[设备通知](./p3a-device-verification.md)、[组件树](./p3b-view-verification.md)、[真实页面](./p3b-wasm-verification.md)、[文件确认](./p3b-file-verification.md)、[后台刷新](./p3b-refresh-verification.md)、[插件页面同步](./p3b-sync-verification.md)已验证，未签收 |
| P4 | Starter 与 Hotkey 回环 | 同包双实例、乱序、重放、回执丢失、模拟按键次数 | 已验证[开发模板](./p4-template-verification.md)、[Starter 双端诊断](./p4-starter-verification.md)、[单行输入](./p4-text-entry-verification.md)、[回执期限](./p4-response-verification.md)、[接收端剪贴板核对](./p4-clipboard-verification.md)、[HTTPS 地址核对](./p4-link-verification.md)、[应用名单和启动确认](./p4-app-verification.md)、[Hotkey 桌面回环](./p4-hotkey-verification.md)、[Windows 快捷键逐次确认](./p4-key-approval.md)和[选区分享](./iterations.md#windows-选区分享)。真实系统效果待测 |
| P5 | Android 实体机和 Windows | 同包安装、双端授权、生命周期、文件选择和真实回执 | [双架构与生命周期](./p5-android-verification.md)、[本机设置与设备管理](./p5-devices.md)、[签名插件和面板](./p5-plugins-verification.md)、[外部插件包导入](./p5-external-packages.md)、[插件审计与保留期](./p5-audit.md)、[发布者密钥](./p5-publishers.md)、[双向同步与 Release 回执](./p5-sync-release-verification.md)、[模拟器与 Windows 双向附件](./p5-attachments-verification.md)已验证。实体机跨端与真实按键待测 |
| P6 | 手机控制电脑 | 快速抬起、长按、双指、拖拽中断、撤权、租期和释放 | [GPUI 逐次确认](./p6-gesture-verification.md)、[类型化手势](./p6-native-plugin.md)、[前台会话](./p6-foreground.md)、[模拟器多指与取消](./p6-android-timing.md)和[双宿主并发附件与断流](./p6-load.md)已验证。真机、真实指针和网络拥塞待测 |
| P7 | 干净环境的原生安装包 | 构建依赖、窗口进程、离线启动、安装升级卸载、资料保护 | [Windows 插件包交接](./p7-launch.md)、[分享链接预览](./p7-share.md)与[隔离安装](./p7-cutover.md#windows-x64-预览包实测)已测，系统注册和干净环境待验 |

桌面部分按 [GPUI 回归 R01–R10](./gpui-regression.md)附证据。P0 做 R01–R04，P2 接入真实 Host 后复测并完成 R05–R08，P3/P4 做 R09–R10，P7 在安装包复测 R01、R02、R08。未覆盖的平台和跳过的用例分别标注。

### 首轮实测 · 2026-12-17

新仓库本地工作树，Windows x86_64 MSVC，Rust 1.100.1，官方 GPUI 0.3.0，关联 Core 版本 `d554fff1`。Release 构建成功。桌面构建依赖树不含 Tauri、WRY、WebView 和 GPUI Kit，Host 普通依赖不含 GPUI。

开发构建开启 `smoke` 后在隐藏的 Windows 原生窗口中分别载入 8 条和 1 万条演示记录。捕获设备页、搜索结果和本地插件预览。方向键、中文查询、清空、双向 Tab、计数按钮、撤销会话及 Esc 返回通过。中文查询由输入接口注入，尚需实测系统拼音候选。列表帧耗时、托盘、Window 销毁泄漏、联网配对、真实 Wasm 与跨端行为仍待测。

按新仓库 README 的 `SYNRA_SMOKE_DIR` 示例复现。截图仅作局部验证，未完成 P0 或 P1 签收。

### 原生宿主和配对 · 2026-12-17

Windows x86_64 MSVC，使用 [原生 App d8282ef](https://github.com/synra-rs/synra/commit/d8282ef09170a26e184256efeaf7f486d5d57384)、[Core 设备服务 67d744f](https://github.com/synra-rs/synra-core/commit/67d744f0cfc692678b8c12bc41f72aee80214b9c) 和 [Core 原生检查 5d2fd10](https://github.com/synra-rs/synra-core/commit/5d2fd10a44840395ebcc541f28d5104bfe16d2fc)。本机系统临时目录拒绝测试进程写入，测试使用工作区 `target` 下的临时目录。

| 范围 | 本机结果 |
| --- | --- |
| App | 格式检查、全特性 Clippy 和工作区 18 个测试通过。桌面 Release 构建成功，exe 为 16,106,496 字节。依赖树无 Tauri、WRY、WebView 与 GPUI Kit。 |
| 无窗口宿主 | 两份隔离资料经 UDP 发现和 TCP 配对，覆盖拒绝、撤回、屏蔽、解除关系、慢订阅者、重启与资料独占。保持静默 TCP 连接及待答配对时可在两秒期限内退出并重新绑定端口。 |
| GPUI | `--demo 10000` 窗口回归通过。`--smoke-pair` 用两份临时资料在回环地址收发，核对配对码，Tab 和 Enter 确认后检查双方配对记录。生成 `nearby.png`、`incoming.png`、`paired.png`。 |
| Core | 工作区 Clippy、9 份 WIT 产物、12 项 guards 通过。`synra-core` 库 798 通过、5 忽略，`synra-store` 库 240 通过，guards 15 通过，`pairing_exchange` 与 `pairing_record` 各 3 通过。 |

按 [App README](https://github.com/synra-rs/synra/blob/d8282ef09170a26e184256efeaf7f486d5d57384/README.md) 复现两组窗口测试。此次仅验证本机回环。物理设备间广播、防火墙、托盘与恢复、完整任务和插件总线、移动端以及远端 CI 均待验证。

### Windows 主窗、唤醒与退出 · 2026-12-17

[原生 App c72f9c1](https://github.com/synra-rs/synra/commit/c72f9c18dbab5755a869c3dafb82950c47a6b96f)，Windows x86_64 MSVC、官方 GPUI 0.3.0。格式检查、Clippy、全特性 23 项测试、正常 Release 构建、1 万条演示记录和双宿主回环配对窗口复测通过。以下窗口数据来自开发构建和临时回环资料，不能当作 Release 性能结论。

| 场景 | 观察结果 | 状态 |
| --- | --- | --- |
| 冷启动期间争用资料锁 | 建窗前多次唤醒仅积压一次，数据库尚未打开。启动任务晚于停止时不能重启宿主。 | 通过 |
| 再次启动 | 真实子进程使用同一资料目录，主窗从隐藏变为可见，原 Host 代次保持不变。为防打断桌面操作，测试不抢前台焦点。 | 显示通过，前台焦点待验 |
| 单独隐藏主窗 50 次 | 第 10、30、50 次各有 2 个 GPUI 窗口、513 个进程句柄、16 个 USER 对象、39 个 GDI 对象。测试插件窗保持可见。本次旧实现以同一份投影重建主窗。后续改为[释放原工作区、复用宿主](./gpui-regression.md)。 | 原生窗口通过，未运行 Wasm 插件 |
| 无恢复入口 | 故意占用 Ctrl+Shift+Space 并模拟托盘失败。父进程向唯一测试窗发送 `WM_CLOSE`。延迟停止 350 ms，GPUI 仍执行前台任务，Host 停止后才退出。 | 通过，超时和强退另测 |
| 托盘和全局快捷键 | 快捷键注册及冲突处理通过。Explorer 托盘可用性检查返回拒绝访问，错误码 5。50 次循环直接调用窗口隐藏函数。真实托盘点击、菜单、Explorer 重启和按键均未验证。 | 部分阻塞，R01 未签收 |

按 [Windows 检查脚本](https://github.com/synra-rs/synra/blob/c72f9c18dbab5755a869c3dafb82950c47a6b96f/scripts/lifecycle.ps1)复测。默认脚本在托盘不可用时失败。本次使用 `-AllowMissingTray`，跳过项保留为 `SKIP`。

[按职责拆分后复测 cea6d3d](https://github.com/synra-rs/synra/commit/cea6d3dbf1629c459d62185307e2b154211aeca3)保留相同的托盘限制。原生窗口循环第 10、30、50 次各有 515 个进程句柄、17 个 USER 对象和 39 个 GDI 对象。关注单次运行内是否持续增长，不要求不同进程的初值相同。宿主和窗口、设备列表、输入处理、系统回调与对应测试已按职责拆分。原生仓库 47 个 Rust 文件中最长 183 行。

2026-12-18 补测了[停止超时、拖动时强退和设备弹窗焦点](./gpui-regression.md)。系统托盘、中文输入法及系统读屏仍待真机复验。

### 首页与附件接收 · 2026-12-17

Windows x86_64 MSVC，[原生 App fb7b1e5](https://github.com/synra-rs/synra/commit/fb7b1e5430255e26980cae1d9ecc831c2cb382d8)、[Core 898d2fb](https://github.com/synra-rs/synra-core/commit/898d2fbe4c58db6d8a7087a7a5724dfb96e7d2d1)。按 [App 验证说明](https://github.com/synra-rs/synra/blob/fb7b1e5430255e26980cae1d9ecc831c2cb382d8/README.md)运行。测试使用隔离资料与本机回环网络。

| 范围 | 本机结果 |
| --- | --- |
| App 构建 | 格式检查、全特性 Clippy 和 34 项测试通过。Release 构建成功，exe 为 16,770,048 字节。桌面依赖树无 Tauri、WRY、WebView 或 GPUI Kit，Host 无 GPUI 依赖。 |
| Core | Clippy、9 份 WIT 产物、12 项 guards 通过。启用 `SYNRA_REQUIRE_NATIVE=1` 实查相邻 App。工作区 3,539 项通过、5 项忽略。首次因 Windows 内存和临时目录路径限制中断，改用 2 个编译任务和 `target/t` 后完整复测。单独启用 `wasm-runtime` 的插件宿主测试 395 项通过。 |
| 编译矩阵 | 指定 NDK 28.2 后 7 项通过、4 项跳过、0 项失败。Android ARM64 覆盖协议、网络、存储、Core 和带 Wasm 引擎的插件宿主。另测了本机无引擎宿主与 CLI。无插件 Core、wasmi、预编译引擎和无 TCP 组合尚无对应开关或实现。交叉编译只验证 `cargo check`，未链接或在手机运行。 |
| 无窗口 Host | 拒绝未配对设备、重复或过期决定、非法文件名和超限分块计划。取消、断线、解除配对、摘要校验失败均清理未完成文件。两次批准同名文件后重启，两份内容均保留，活动记录清空。停止时等待中的请求与停滞传输都转为已取消。 |
| GPUI | `--demo 10000` 通过。`--smoke-pair` 完成发现和配对，Ctrl+1 回到首页，直接 Enter 不能接受。用 Tab 和 Enter 先拒绝、再接受同名附件。拒绝后无收件目录，接受后 176 KiB 文件逐字节一致。新增 `home.png`、`attention.png`、`attachment.png`、`received.png` 四张图，共 7 张。 |
| Windows | `lifecycle.ps1 -AllowMissingTray` 验证隐藏时配对和附件请求分别唤醒主窗，恢复后仍需确认。第 10、30、50 次循环各有 522 个进程句柄、17 个 USER 对象、39 个 GDI 对象。Explorer 返回错误码 5，真实托盘仍为 `SKIP`。 |

该用例用测试发送端驱动真实协议，普通构建尚无发送入口。设备 ID 由对端声明，链路为明文。待验证跨机互通、长期传输、异常退出恢复和插件授权。首页只展示本次运行的有限历史，此轮记录早于插件管理与[本机设置](./p2-name.md)接入。

本机 Release 的 SHA-256 为 `2F57F307AF0886A9DEB882B9870E06A2DDE55DB1E0C01F428631A7D3886FD66C`。Core 的 `checks` 由发布工作流调用，本次推送 `main` 未触发远端 CI。

### 本地插件管理和真实 Wasm 激活 · 2026-12-17

Windows x86_64 MSVC，[原生 App b68238c](https://github.com/synra-rs/synra/commit/b68238cd23368823392f042de4687661877bcee3)、[Core 150481a](https://github.com/synra-rs/synra-core/commit/150481a62ae3b85829fc68d442e4fc9bd10de645)。按 [App 验证说明](https://github.com/synra-rs/synra/blob/b68238cd23368823392f042de4687661877bcee3/README.md)使用隔离资料。下表为本地结果。

| 范围 | 实测结果 |
| --- | --- |
| 构建 | App 格式检查、全特性 Clippy、39 项测试及 Release 构建通过。桌面使用 Wasmtime 38.0.4，生产依赖树无 Tauri、WRY、WebView、GPUI Kit 或测试夹具，Host 无 GPUI。 |
| Core | 修改文件格式检查、工作区 Clippy、9 份 WIT 产物、12 项 guards 通过。工作区 3,541 项通过、5 项忽略。单独启用 `wasm-runtime` 后插件宿主 395 项通过。编译矩阵 7 项通过、4 项跳过，范围与上轮一致。 |
| 审核和升级 | 更换原包或清理临时目录不会替换已审核内容。拒绝错误签名、旧 Web 声明、重放决定、降级和运行中替换。升级后需重新授权。磁盘上的组件被修改时拒绝激活，其他插件仍可用。 |
| 授权和吊销 | 零能力组件仍需获准才能启用。拒绝写入时激活失败且没有数据。授权并启用后只写自身存储，卸载清除该键。信任签名密钥不授予运行权，吊销后两个同密钥插件均停止，重启后拒绝启用和新装。 |
| GPUI | `--demo 10000`、`--smoke-pair` 通过。后者复测配对和附件，Ctrl+3 进入插件页，注入路径后按 Enter 未安装。再用键盘确认安装、选择写入、保存、启用与撤权。新增 7 张图，共 14 张，输出 `activation-check.synra` 供手测。 |
| Windows | `lifecycle.ps1 -AllowMissingTray` 复测唤醒和退出。第 10、30、50 次各 523 个进程句柄、18 个 USER 对象、39 个 GDI 对象。Explorer 错误码 5，托盘检查跳过。 |

本机 Release 为 37,397,504 字节，SHA-256 为 `7A5048571180CFAB493865A42290740A2598BC8A8724EAF3302E512C6C84CCA0`。接入编译引擎后比上次大 20,627,456 字节。后续分别测空资料冷启动、首个组件编译、重启恢复的时间与峰值内存。

系统选包框与真实托盘待人工验证。此轮只覆盖无界面插件的本地生命周期和部分能力，未验证对端同步、跨设备事件回执、Starter 或 Hotkey 业务视图。

### 双端插件事件与回执 · 2026-12-18

Windows x86_64 MSVC，[原生 App 3f38a8d](https://github.com/synra-rs/synra/commit/3f38a8d2317b040a602d81ead97e9908e0e40075)、[Core bac92f5](https://github.com/synra-rs/synra-core/commit/bac92f568f1b4b74ff66de73bccc60df48290025)。同一测试进程内的两个无窗口宿主各用独立资料、数据库、引擎和端口。网络只走 UDP 和 TCP 回环。当前链路不验证设备的密码学身份。

| 范围 | 实测结果 |
| --- | --- |
| 工具链 | 最初直接编译的 WASI 组件因导入环境接口被拒绝。改用 Core 的 Rust 1.99.1 SDK 与 CLI，在 `wasm32-unknown-unknown` 目标编译，再按 WIT 封装。最终组件 86,172 字节，清单、组件和 4 项实际导入全部通过 CLI 检查。 |
| 设备列表 | 真实组件调用 `device-list` 读取测试库中的配对记录。Android 和 iOS 均得到 `mobile`，桌面及无界面主机分别得到 `desktop`、`headless`。无地址的设备可见，未知平台跳过。屏蔽或解除配对后立即重读，列表不再包含对应设备。未连接手机真机。 |
| 业务结果 | 两端安装同一无视图组件。A 调用已声明的 `probe`，B 读取 41 并写入私有存储，回送 42。A 匹配设备及业务请求标识，记录响应并发布本机完成事件。三次回调共享 trace，请求与响应各有独立的传输 ID。换用 `@acme/second` 的清单和事件命名空间后同一份 Wasm 再次完成。 |
| 实时授权 | 未授权必需的 `device-send` 导入时不能启用。接收端拒绝订阅时对端仍可收到入队确认，回调执行数为零。拒绝外部命名空间、未声明事件、错误数据、未声明动作和过期修订。 |
| 竞态 | 在入队和回调间解除配对，未写入插件存储。第一条事件暂停、第二条等待时停用并重新启用，旧实例的两条消息均被拒绝。退出后事件线程已停止。相同请求重复投递不会重复入队，内容冲突和零 TTL 均被拒绝。 |
| Core | 工作区 3,545 项通过、5 项忽略。启用 `wasm-runtime` 后插件宿主 396 项通过。修改文件格式、Clippy、9 份 WIT 产物与 12 项 guards 通过。编译矩阵 7 项通过、4 项跳过，范围沿用上轮。 |
| 构建元数据 | 修改 `build.rs` 后重新编译，提交后捕获当前修订 `bac92f5` 和干净工作区。连续构建 CLI 时，第二次日志将 Core 和 CLI 均标为 `Fresh`，本次用时 1.79 秒。 |
| 原生 App | 格式检查和全特性 Clippy 通过。指定 `SYNRA_ROUNDTRIP_WASM` 后，工作区 45 项测试全部通过，含默认跳过的 5 项真实 SDK 组件测试。另用 Release 重跑其中 11 项插件测试，全部通过。 |
| 桌面 | 一万条设备列表、回环配对、附件和授权流程复测通过。Windows 隐藏恢复 50 次，第 10、30、50 次各有 524 个进程句柄、17 个 USER 对象和 39 个 GDI 对象。Explorer 访问错误 5，真实托盘仍为 `SKIP`。 |

本机桌面 Release 为 37,761,536 字节，SHA-256 为 `841BE024267665BD71B0D3AADA66F59DFD3887E87106715164EB2C183AA76DF9`。宿主生产依赖树未引入 GPUI，桌面未引入 Tauri、WRY、WebView、GPUI Kit 或测试夹具。

#### 无窗口插件耗时

在 Windows 10 19045、i7-10750H、12 个逻辑处理器、16 GiB 内存上运行 `.\scripts\measure-plugin.ps1 -Samples 20`。等其他构建结束后单独采样，每次都启动新 Release 测试进程，使用全新资料和两个回环宿主。组件 SHA-256 为 `4CB045039A69CB0C85BA1B40CA7926E670FB58E70E01CC7A67956031CAB55EBB`。本地原始数据位于 `target/plugin-20261218-004716.csv`。

| 测量区间 | 中位数（ms） | 最近秩 P95（ms） | 最小至最大（ms） |
| --- | ---: | ---: | ---: |
| 发起审查至确认安装完成，含首次编译 | 328.93 | 397.81 | 284.56–501.15 |
| 提交授权至首次激活 | 10.19 | 25.21 | 7.12–25.46 |
| 已停用后再次请求启用至新实例激活 | 7.28 | 10.35 | 5.73–11.71 |

各段计至观察到对应宿主快照，排除构建、启动测试进程、配对和人工等待。后两段可复用已编译的同一组件。这里只覆盖一个小组件，不能推算多插件切换、桌面冷启动、首帧或手机端耗时。后续优先拆测审核阶段的解包、校验、编译和写盘。

本轮没有提供用户调用插件动作的页面。后续已验证[对端配置与单设备同步](./p3a-peer-verification.md)及[测试组件的视图 WIT](./p3b-wasm-verification.md)。真实跨机网络、丢包、远端迟到业务回执和受控系统操作待验。

### 跨阶段角色验收

按[宿主与插件分工](./roles.md)补充行为验收。每条使用隔离资料，记录实际调用次数和状态变化。B01–B08 都有部分本地证据，见[指定设备与目标切换](./iterations.md#插件权限与目标切换)及 [Starter 文件发送与对端检查](./iterations.md#starter-文件发送与对端检查)。B07 的[文件任务隔离与取消](./p3a-file-verification.md)使用真实 Wasm 与临时资料，前台选择器和跨机场景仍待验。

| 用例与阶段 | 操作 | 合格条件 |
| --- | --- | --- |
| B01 空宿主 · P1/P2 | 两台设备均无插件，发现、配对、重启、屏蔽、解除配对 | 基础通讯与管理独立可用，屏蔽后不继续接受业务操作，没有固定插件按钮 |
| B02 无视图 · P3/P4 | 分别执行一次性动作和后台事件，关闭主窗口后再发事件，最后停用 | 无空白窗口，无伪造视图会话；停用后组件调用数不再增加 |
| B03 授权 · P2/P3 | 对零能力插件信任密钥但拒绝运行；另一个声明定向发送的测试插件仅获准发往 A | 前者不得自动运行；后者在获准并启用后可发往 A，发往 B 被拒绝 |
| B04 配置 · P3/P5 | 覆盖五类对端配置、超时、同步取消、目标被屏蔽、平台拒绝 | 检查不发业务动作，超时不冒充 missing，安装不代替接收端授权 |
| B05 目标隔离 · P4–P6 | Touchpad 曾控制 A，Hotkey 发往 B 再改选 A，B 回执晚到，随后重开两插件 | 新目标不显示旧反馈；Hotkey 重新选，Touchpad 仅恢复候选，不自动连接 |
| B06 结果语义 · P1/P4 | 排队成功后断网、系统拒绝、回执丢失、重复回执 | 不误报成功，未知结果不重发，执行次数和请求追踪可核对 |
| B07 能力迁移 · P3/P7 | 验证设备混合列表、存储受限、文件传输取消、跨插件读取拒绝 | 受限设备字段一致，无权限泄漏，真实 Wasm 接口可用后才删除网页桥 |
| B08 可扩展性 · P4/P7 | 固定宿主二进制摘要，安装无预设名称的新插件，收藏、停用、卸载 | 不改宿主即可使用已有能力；停用引导管理，卸载后不可从历史执行 |

### 任何一次出现都阻止签收

- 错目标、错误身份、未经确认执行、重复执行、撤权后仍能触发新动作。
- 丢失释放、系统后台继续控制、失效页面恢复权限、插件伪造审批。
- 文件内容不一致、错误覆盖资料、签名校验绕过、机密进入日志。
- 恶意或异常插件使宿主无法停止、不可恢复地失去控制，或异常输入导致崩溃。

## 2. 旧版对照和候选目标

| 指标 | 已有测量 | 建议首轮目标 | 新原生程序 |
| --- | --- | --- | --- |
| Windows 进程到首页 | P50 893.94 ms，P95 1176.82 ms | P95 尝试低于 1 s | [首页就绪事件](./p2-home.md)已接入，进程启动到可见首帧仍待测 |
| Windows 空闲进程树 | 平均 CPU 0.039%，专用工作集均值 96.89 MB | CPU < 0.5%，专用工作集 < 120 MB，另对照旧版变化 | 待测 |
| Hotkey 桌面首次打开 | P50 213.94 ms，P95 249.92 ms | 可交互 P95 < 300 ms | [隐藏调试窗单次绘制记录](./g4-plugin-windows.md#hotkey-窗口分段计时)，Release P95 待测 |
| Hotkey 桌面再次打开 | P50 155.77 ms，P95 191.76 ms | 分开统计冷实例和热实例 | [已验证关闭重开](./g4-plugin-windows.md#hotkey-窗口分段计时)，正式采样待测 |
| Android 模拟器首页 | P50 2849 ms，P95 3107 ms | 真机候选 P95 < 1.5 s，模拟器单列 | [Release 已启用 Hotkey](./p5-sync-release-verification.md) 20 次系统 P50 1272 ms、P95 1423 ms，应用内首页 P50 511 ms、P95 763 ms |
| 热键手机发起到手机收到回执 | 尚无同口径真机基线 | P95 < 100 ms，排除人工授权 | [无障碍探针](./p5-sync-release-verification.md)观测 P95 652 ms。[分段测试](./p5-hotkey-latency.md)提交到页面更新 P95 530 ms，adb 双向转发下 P95 56 ms。真机待测 |
| 触点采样到执行 ACK | 尚无同口径真机基线 | P95 < 35 ms，点击与移动分列 | [Release 模拟器回环](./p6-android-timing.md)单击 13.3 ms，移动两轮 15.4 和 9.5 ms。真机待测 |

来源为[Windows 记录](../2026-12-17-product-and-performance/08-windows.md)、[模拟器记录](../2026-12-17-product-and-performance/13-android.md)与[候选性能预算](../2026-12-17-product-and-performance/03-performance.md)。这里将部分预算具体化为 P95 作为建议，尚未批准为硬性发布标准。

Windows 旧首页使用隐藏窗口、精简服务和复用资料。旧插件测量使用真实页面与无操作 Wasm，计到页面报告就绪。模拟器使用软件图形。以上数据不能直接推算完整原生程序收益。首次创建资料、复用缓存启动、已运行唤起须分别测量。即使落在预算内，也要解释相对旧版的明显回退。

### 统一采样

1. 固定 Release、硬件、驱动、电源模式、显示刷新率、网络和插件包摘要。两组交替运行。记录编译选项、GPU、分辨率和可见性。每轮只改一个因素。
2. 启动和插件打开各至少 20 次，分别记录首次安装、首次运行、重复进程启动和热唤起。用自动操作确认输入与模型回执，单列首帧和可交互时刻。报告样本数、范围、中位数和最近秩 P95。
3. 预热后测至少 10 分钟空闲，约每 5 秒采样。分别覆盖无配对、已配对、控制中、关闭插件后。Windows 汇总进程树专用工作集与整机归一 CPU，同时报告 GPU 显存、线程、句柄和唤醒。移动端单列功耗与温升。
4. 热键至少 100 次。触控连续 60 秒以上，每个场景至少三轮。比较正常局域网、受控增加延迟和同时传文件。报告成功、超时、拒绝、重复、丢失样本数和 P50/P95/P99，失败样本不能静默删除。
5. 长列表分别测滚动、检索、增量更新、主题切换。记录帧间隔分布和可见行构建数。长时循环开关插件和窗口，跟踪订阅、实例、临时文件、任务及内存是否持续上涨。
6. 使用本机单调时钟，跨进程需注明时钟域。不同设备只用请求 ID 串联，端到端延迟从同一设备起止。原始数据脱敏，禁止收集密钥、完整触摸轨迹或文件内容。

## 3. 验证命令

以下为实施阶段应使用的命令。每段在对应仓库根目录单独运行。首个非零退出码即记录失败，不能用最后一条命令替代整组结果。

### 现有 Core 与文档

在独立 PowerShell 会话中执行。本次 Windows 检查遇到并发编译内存不足、系统临时目录不可写、控制套接字路径超过 103 字节。复现时可以将并发降至 2，选用短的可写临时目录。仓库本身的路径过长时还要进一步缩短临时路径。

```powershell
$env:CARGO_BUILD_JOBS = '2'
$testRoot = New-Item -ItemType Directory -Path 'target/t' -Force
$env:TEMP = $testRoot.FullName
$env:TMP = $testRoot.FullName
```

本机安装了 Android NDK，在执行 `matrix` 前为当前会话指定工具路径。请按实际安装版本选择目录。只检查桌面时可以跳过这一步，单独记录 Android 检查结果。

```powershell
$ndk = Join-Path $env:ANDROID_HOME 'ndk/28.2.13676358/toolchains/llvm/prebuilt/windows-x86_64/bin'
$env:CC_aarch64_linux_android = Join-Path $ndk 'aarch64-linux-android24-clang.cmd'
$env:CXX_aarch64_linux_android = Join-Path $ndk 'aarch64-linux-android24-clang++.cmd'
$env:AR_aarch64_linux_android = Join-Path $ndk 'llvm-ar.exe'
$env:CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER = $env:CC_aarch64_linux_android
```

下列命令用于联调，在相邻目录准备 `synra-native` 和 `synra-core`。若只检查 Core 自身，可去掉 `SYNRA_REQUIRE_NATIVE`，将缺少原生工作区的检查记录为跳过。

```powershell
cargo run --locked -q -p synra-wit-codegen -- --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
cargo test --locked -p synra-plugin-host --features wasm-runtime
$env:SYNRA_REQUIRE_NATIVE = '1'
cargo run --locked -q -p guards
cargo run --locked -q -p matrix
cargo run --locked -q -p doc-links -- ../design-docs
```

修改 SDK 或 WIT 时按 [Core 独立验收与联调步骤](./core-refactor.md)执行 Rust guest 构建、Host 与 CLI 的 `rust-guest-tests`。P1 将 guards 和 CI 的兄弟仓库检查切到原生 App，记录两端修订与实际工作目录。P7 复核 MSRV、无 GUI 依赖、能力门控和检出路径。SKIP 必须带原因，不能计为联调通过。

### 现有 App 对照期

```powershell
cargo test --no-default-features --manifest-path src-tauri/Cargo.toml
cargo check --manifest-path src-tauri/Cargo.toml
pnpm test
pnpm run lint
pnpm run build
pnpm run shapes
```

只在仍维护旧 App 代码时执行这一组。保留旧脚本的采样口径，将 `scripts/measure-startup.ps1` 和 `measure-android-startup.ps1` 的启动方式、包名与就绪信号改为原生版可识别的设置。

### 独立原生 App 工作区

按包名限定格式检查范围，避免遍历相邻 Core 工作区。共享视图模型在 Core 单独检查。后续新建的 App 成员也要加入检查。在 Windows 图形会话中运行窗口回归。

```powershell
cargo fmt -p synra-desktop -p synra-host -p synra-ui --check
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
cargo test --locked --workspace --all-features
.\scripts\roundtrip.ps1
.\scripts\measure-plugin.ps1 -Samples 20
cargo build --release --locked -p synra-desktop
cargo build --locked -p synra-desktop --features smoke
$env:SYNRA_SMOKE_DIR = Join-Path (Get-Location) 'target/render-check'
cargo run --locked -q -p synra-desktop --features smoke -- --demo 10000
$env:SYNRA_SMOKE_DIR = Join-Path (Get-Location) 'target/render-pair'
cargo run --locked -q -p synra-desktop --features smoke -- --smoke-pair
.\scripts\lifecycle.ps1
cargo tree --locked -p synra-desktop -e normal,build
cargo tree --locked -p synra-host -e normal
```

平台任务按实际目标补充交叉编译、绑定校验、移动 UI 测试、发行包签名和设备验证。桌面测试构建启用与生产同版本的 GPUI 测试支持。每次拆分后检查新增和修改的手写源文件，按含注释、空行的 300 行上限计数。

### 各插件仓库

```powershell
cargo fmt --all --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
synra-plugin build
synra-plugin verify --dir dist
```

CLI 和 SDK 固定同一轮 Core 修订。另在隔离环境签名、验签、打包并安装。篡改副本应被拒绝。验证不包含发布或上传步骤。

## 4. 每次签收使用的模板

```text
阶段、日期、负责人、结论
Core / App / SDK / 插件提交与工作树差异
锁文件、工具链、系统、设备、驱动、ABI、包摘要
场景、前置状态、复现步骤、期望、实际
测试命令、退出码、未运行项与原因
样本量、计时边界、失败数、分位数、同机对照
脱敏日志、截图、原始数据位置
剩余风险、决定、可撤回的提交与隔离数据版本
```
