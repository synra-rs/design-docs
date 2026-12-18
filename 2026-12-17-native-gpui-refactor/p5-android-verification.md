# P5 · Android 共享宿主与 Compose 首页

2026-12-18，Windows x86_64。[应用与复测命令](https://github.com/synra-rs/synra/tree/3ab5afa6dbcec27a9ddb1dbcea4cb9f9fd52cf84/android) · [Core](https://github.com/synra-rs/synra-core/commit/d5b620937b511ee54af12a5117c8e1c3cd8e328a) · [阶段计划](./p5-mobile.md) · [后续本机设置与设备管理](./p5-devices.md)

**首轮通过的是 Android 调试包、x86_64 模拟器与 Rust 双端回环。** 还没有 Android 实体机与 Windows 的签名插件联调证据。iOS 本轮只生成绑定。

## 交付与边界

- 独立 Gradle 工程在 `synra/android`。Compose 调用 `crates/mobile-ffi`，桌面 GPUI 和移动端共用 `synra-host`。原有 Tauri 工程未参与构建。新宿主仍负责设备、网络、配对、授权和运行时，插件业务不写入移动首页。
- Android 和 iOS 目标由 Rust 编译配置选择 `mobile` 角色。平台能力仍由宿主逐项放行。插件清单、消息和 Kotlin 调用方都不能自行选择桌面身份。
- Rust 使用 `Profile::claim` 独占资料，应用进程持有单例。页面只持有订阅，退出页面不关闭服务。关闭订阅会唤醒在途读取。关闭宿主可重复执行，重启后设备身份不变，会话代次更新。
- 订阅初始值和增量均为完整快照。Rust 只缓存一份最新值，Kotlin 协程在 IO 线程等待。ViewModel 按代次和修订过滤已读快照。Compose 用 `collectAsStateWithLifecycle` 收集，重组不创建额外宿主。
- 接受、拒绝、撤回和屏蔽使用本机请求编号。另一台设备的同次请求有独立编号。解除配对与解除屏蔽需要本地确认。当前连接为明文，测试应在可信网络中进行。
- 默认名称使用设备编号末尾 8 位。之前截取 UUIDv7 的开头，在短时间内创建的资料容易重名。已有名称保持不变。显示名称不能充当信任凭据。

## 旧 Android 入口清单

| 旧入口 | 已处理 | 后续 |
| --- | --- | --- |
| 应用标识、图标 | 保留 `com.synra.app` 与原图标。调试包额外使用 `.nativepreview`，资料位于应用私有免备份目录 | 正式签名与发行渠道另验 |
| MainActivity、SynraSafeArea、SynraWebView | Compose 使用系统安全区域与深色状态栏。首页数据就绪后报告首屏指标 | 横屏、输入法、放大字体与读屏 |
| WebView、Wry、TauriActivity 与构建插件 | 新工程无网页入口，原生绑定从 Rust 动态库生成 | 检查每次发布的依赖与包内容 |
| PluginActivity | 旧实现含独立返回栏及暂停时的页面通知 | 接入原生插件导航与交互租约，失焦时撤销控制，确认层优先处理返回 |
| 局域网 | 保留网络、Wi-Fi 和组播声明，前台持有组播锁。目标 API 37 按 [Android 局域网权限说明](https://developer.android.com/privacy-and-security/local-network-permission)申请访问 | 模拟器 API 35 不触发该权限。需在 API 37 测试拒绝、重试、撤权和后台切换 |
| 文件、分享与深链 | 旧清单包含 `application/x-synra` 的 SEND、SEND_MULTIPLE、VIEW 和 FileProvider。深链占位区为空 | 后续已接入[打开与分享插件包](./p5-external-packages.md)，验证了跨应用临时授权、逐包审核与取消清理。后续支持[设备链接](./p5-devices.md#android-设备链接)，未接入通用文件分享和旧电视入口 |

## 构建与复测

构建使用 JDK 21、Gradle 9.6.1、AGP 9.3.1、NDK 28.2.13676358。最低 API 24，目标 37。Rust 1.99.1 编译 Android 动态库，1.100.1 编译开发机生成器。二者固定 UniFFI 0.33.0。首次 Lint 发现默认生成的 `reachabilityFence` 需要 API 28。启用生成器的 `java_8_compatible` 后重新生成，未修改生成代码。

```powershell
cargo test --locked -p synra-mobile -- --test-threads=1
.\scripts\android.ps1
.\android\gradlew.bat -p android :app:lintDebug
```

| 检查 | 证据 |
| --- | --- |
| Rust | 工作区 94 项测试通过，含 79 项宿主与 3 项移动绑定测试。格式与全功能 Clippy 通过。两个回环资料发现、核对配对码、错误编号拒绝、接受、重复决定拒绝。另测取消等待、重复关闭、重开和过期代次 |
| Android 构建 | arm64-v8a 和 x86_64 均含 `libsynra_mobile.so`、`libjnidispatch.so`。NDK 工具读取 ELF 架构，APK 通过 `zipalign -c -P 16 4`。Lint 0 错误、7 条版本更新提示 |
| 最终调试包 | 111200672 字节，SHA-256 为 `4BD929A10470297C8B26D081F2684271BB3833DACF39841D7F5B339E5983791A`。调试签名与打包条件会影响摘要 |
| 模拟器 | Android 15，API 35，Google APIs x86_64，1080 × 2400。仪器测试 `nativeLifecycle` 与 `recreationKeepsTheProcessHost` 均通过。后者强制重建 Activity 并验证身份和代次 |
| 性能采样 | 首页显示后单次 `dumpsys meminfo` 记录 PSS 86064 KiB、RSS 189480 KiB、WebViews 0。未做长时间空闲或功耗测试 |

### 模拟器计时

对同一最终 APK 连续执行 5 次 `am start -S -W`，使用新进程的 PID 读取 `SynraStartup` 日志，每轮沿用同一应用资料。后台另有 Rust 工作区测试。宿主库已打包，未加载插件。

| 指标 | 5 次采样，毫秒 | 中位数 |
| --- | --- | ---: |
| 系统 TotalTime | 3662、3563、3597、3612、3304 | 3597 |
| Activity 创建到首页数据就绪并报告绘制 | 1690、1701、1728、1713、1556 | 1701 |

系统总耗时包含进程建立。应用内记录始于 Activity 对象构造。两个起点不同，不能直接用差值归因初始化成本。以上为调试环境冒烟记录，未测正式包、首装、物理设备或 P95。

## 首轮结束时的计划

插件导入、授权和面板已有[第二轮验证记录](./p5-plugins-verification.md)。以下保留首轮后续计划，便于对照仍待完成的项目。

1. 在 Android 宿主验证真实签名组件的导入、权限、激活、视图、燃料和超时。用通用语义树渲染控件，复核 [Hotkey 样例](./p4-hotkey-verification.md)。
2. 接入本机插件导入、管理、审批与同步。用相同包摘要验证 Windows 和 Android，区分未安装、未授权、平台拒绝与真实执行回执。
3. 复测真机发现、配对、旋转、后台、进程回收、断网和撤权。另验 Release 和 API 24、37。Swift 生成文件仍需 macOS 和 Apple 目标动态库验证。
