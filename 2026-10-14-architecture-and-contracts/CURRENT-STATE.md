# 当前实现状态

2026-12-21 按源码核对。版本组合以应用仓库的 [native-revisions.ps1](https://github.com/synra-rs/synra/blob/main/scripts/native-revisions.ps1) 和四个插件的 Cargo.lock 为准。[11 月联合验收](../2026-10-25-history/2026-11-27-implementation.md)记录旧版实现。

## 运行时

| 层次 | 实现 | 负责什么 |
| --- | --- | --- |
| Windows | [GPUI 桌面应用](https://github.com/synra-rs/synra/tree/main/crates/desktop) | 页面、托盘、系统交互 |
| Android | [Compose](https://github.com/synra-rs/synra/tree/main/android) 和 [UniFFI](https://github.com/synra-rs/synra/tree/main/crates/mobile-ffi) | 页面、系统分享、前台生命周期和原生桥接 |
| 共享宿主 | [synra-host](https://github.com/synra-rs/synra/tree/main/crates/host/src/live) | 持有本地资料、硬件适配器、用户确认和运行时，向 UI 发布快照 |
| 内核 | [synra-core](https://github.com/synra-rs/synra-core/tree/main/crates) | 设备协议、传输、插件执行、授权记录、资源预算与审计 |
| 插件 | [基础](https://github.com/synra-rs/synra-plugin-synra)、[Hotkey](https://github.com/synra-rs/synra-plugin-hotkey)、[Touchpad](https://github.com/synra-rs/synra-plugin-touchpad)、[Starter](https://github.com/synra-rs/synra-plugin-starter) | 各自定义业务请求、界面与回执，共用 Rust SDK 和 WIT |

两个设备各运行自己的宿主。UDP 广播更新可达地址，双方经 TCP 握手后交换定向事件、文件块或指针帧。插件看不到对方文件路径，也不持有套接字。文件选择和接收决定由宿主完成。

**当前业务连接仍使用明文 TCP。** 设备配对、插件签名、传输完整性检查分别解决不同问题，不提供链路加密。设备身份与加密传输仍处在[方案评审](../2026-12-17-product-and-performance/07-device-trust.md)阶段。

## 一次跨设备操作

1. 用户选择在线电脑，插件记录设备 ID。列表暂不可读时保留请求并停用操作，收到有效列表后按 ID 恢复。确认离线、移除或授权失效时清理相关状态。
2. 宿主检查页面、实例和授权，准备定向事件。同一目标按入队顺序发送，其他目标可以并行。入队、对端收下事件和实际执行完成是三个不同时间点。
3. 对端宿主校验请求上下文。插件按设备和请求 ID 匹配业务操作，宿主在执行系统动作前校验当前授权。剪贴板写入、粘贴按键发出和粘贴未确认分别反馈。按键发出不能证明目标程序已接收文字。
4. 文件选择器产生一次性句柄。发送后得到任务 ID，可读进度、取消或停止本地跟踪。请求前台选区得到请求 ID，只能匹配私有回执。排队成功不代表文件已送达。

## 并发与状态

- 同一插件实例串行。事件、页面和手势调用可以在不同插件上并发。注册表保护装载关系，同一代实例的锁保护 Wasm 状态。卸载和替换等待原实例退出。普通管理命令仍由单个工作线程处理。
- 发送队列最多等待 16 条，同一设备最多等待 8 条，3 个工作线程负责发送。当前入站上限按 3 个附件、1 个输入会话和 1 个控制连接计算。未识别连接同样占用总额。
- 手势使用独立队列。采集失效时停止投递。指针接收仍逐次检查配对、插件状态和授权版本。仅在版本相同时复用已验证的能力记录。
- 发现服务立即刷新内存路由。元数据没有变化时合并 15 秒内的重复落盘，离线或正常退出时补写。异常退出可能损失这一小段最近发现时间。
- 插件清单缓存只复用同一 ID、版本、原文对应的解析结果。每次投影重新计算授权、语言、可用性和运行状态。自动更新分开报告安装和激活结果。

## 修改与验证入口

- 修改 [WIT 源文件](https://github.com/synra-rs/synra-core/tree/main/wit/source)后运行 `cargo run --locked -p synra-wit-codegen`，再加 `-- --check` 核对派生文件。各插件在同一轮更新 SDK、CLI 和锁文件。
- [Android 工作流](https://github.com/synra-rs/synra/blob/main/.github/workflows/android.yml)在 PR 中构建真实插件并运行宿主联调。脚本入口为 `scripts/android-plugins.ps1 -WithHostTests`。Windows 系统输入、资源管理器选区和 Android 分享面板另需平台验证。
- [官网和 Schema](https://github.com/synra-rs/docs)面向用户与插件作者。设计背景见[原生重构](../2026-12-17-native-gpui-refactor/README.md)。
