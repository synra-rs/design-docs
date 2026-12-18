# P5 · Android 外部插件包导入

2026-12-18 · [移动端计划](./p5-mobile.md) · [插件管理与面板](./p5-plugins-verification.md) · [Windows 文件交接](./p7-launch.md)

**操作路径**　从文件管理器打开插件包，或从其他应用分享一个或多个包给 Synra。回到首页，选择「插件 · 待导入」，查看内容提供方和待导入数量。用户点「读取并审核」后，宿主才打开当前文件。可以先处理已有草稿和审核，也可以跳过当前文件或忽略整批。

内容提供方只说明从哪里读取文件。用户需要在校验后核对发布者指纹、插件版本和请求的权限。安装、授权、启用仍分开确认。插件拿不到外部 URI，也不能注册自己的文件入口。普通附件继续走[附件收件箱](./p5-attachments-verification.md)。

## 从系统入口到宿主审核

| 阶段 | 处理方式 | 失败或取消 |
| --- | --- | --- |
| [系统分发](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/android/app/src/main/AndroidManifest.xml) | `VIEW` 接收 `content://`，`SEND` 和 `SEND_MULTIPLE` 接收分享。只声明 `application/x-synra` | 文件管理器只提供通用二进制类型时，改用「插件 → 导入插件包」 |
| [生命周期](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/android/app/src/main/kotlin/com/synra/app/MainActivity.kt) | 单个主 Activity 在首次创建或收到新 Intent 时登记请求。ViewModel 保留内存队列 | 重建时不重放旧请求，忽略从历史任务恢复的 Intent。进程被回收后需要重新分享 |
| [入队](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/android/app/src/main/kotlin/com/synra/app/ExternalPackages.kt) | 单次最多 8 项，队列最多 8 个不同 URI。校验协议、内容提供方地址、读授权标记和载荷类型。两种载荷同时存在时逐项比对 | 混合来源字段冲突、无效项或超限导致整批拒绝，已有队列保留。过期的忽略操作无法清空新批次 |
| [用户选择](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/android/app/src/main/kotlin/com/synra/app/ExternalPackageCard.kt) | 只展示提供方标识，隐藏路径。确认后才检查实际临时读权限、解析提供方并拒绝自身 UID。未显式携带类型的 `VIEW` 还要核对提供方返回的 MIME | 授权失效或内容不可用时提示重新选择。应用不持久化 URI 授权，不申请全盘访问 |
| [读取](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/android/app/src/main/kotlin/com/synra/app/PackageReader.kt) | 与系统选择器共用同一条读取路径。后台按 64 KiB 分块写入，[Rust 暂存区](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/crates/mobile-ffi/src/package.rs)每份资料只允许一个在写文件，总量上限 96 MiB | 取消后等待正在进行的底层读取返回，释放流和暂存槽位。提供方阻塞时无法保证取消时延。失败或取消只移除当前项 |
| 审核 | 主线程依次处理取消与切换到校验阶段的请求。进入原生校验后不再提供取消读取按钮。审核令牌对应宿主已校验的内容 | 校验失败可继续下一项。审核中收到新请求只入队，放弃或安装后才处理下一个包 |

设计依据见 Android 的[接收分享内容](https://developer.android.com/develop/ui/compose/sharing/receive)、[内容提供方访问风险](https://developer.android.com/privacy-and-security/risks/content-resolver)和[任务返回栈](https://developer.android.com/guide/components/activities/tasks-and-back-stack)。

## 如何复验

按 [Android 构建说明](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/android/README.md)生成签名 Hotkey 样例。Rust 回环测试的 `SYNRA_HOTKEY_PACKAGE` 必须指向 `android/app/build/generated/synra/fixtures/hotkey.synra`。插件仓库的普通构建产物缺少 `signature.json`，不会产生发布者密钥记录。

安装 Debug 应用和独立测试 APK，运行仪器测试时传入 `-e requireHotkey true`。仅执行本组时在测试运行器名称前加上 `-e class com.synra.app.ExternalPackageTest`。测试发送方运行于另一个 UID，只能交付固定样例。[APK 检查脚本](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/scripts/android-verify.ps1)检查入口声明，并拒绝混入测试组件或插件包的应用 APK。

[仪器测试](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/android/app/src/androidTest/kotlin/com/synra/app/ExternalPackageTest.kt)与[测试提供方](https://github.com/synra-rs/synra/blob/713d3796ea9b8d27dbb85f94599dbf394ff8d3de/android/app/src/androidTest/java/com/synra/app/test/PackageSource.java)覆盖以下情况。

1. 拒绝缺少读授权标记的冷启动请求。关闭提示后重建 Activity，提示不会复现。另验重复请求、类型与地址错误、冲突载荷、队列容量及过期点击。
2. 编辑本机名称时分享两个文件。未保存的输入仍在。重建后待导入数量不变，读取计数不增加。损坏包失败后仍能打开签名 Hotkey 并看到指纹，此时安装列表为空。
3. 审核时再次打开文件，原审核令牌保持不变。放弃后忽略后续请求。单项分享直接忽略，提供方的打开计数保持不变。
4. 用管道模拟慢速文件，等提供方记录打开后再取消。验证没有遗留审核，并能重新申请、释放宿主暂存槽位。

**实测范围**　Android 15、API 35、x86_64 模拟器。上述 4 项与设备管理、发布者、审计、插件、宿主和附件合计 15 项通过。使用签名样例的 `synra-mobile` 测试共 17 项通过，包含 8 项需额外准备样例的测试。Debug 和经 R8 处理的未签名 Release 均检查 arm64-v8a、x86_64 和入口声明。Release 尚未在真机验证本次入口。

调试时，模拟器在导入签名包时曾超过 90 秒仍停在校验页。改为显示静态阶段文字，校验期间暂停展示列表和持续动画，随后同一模拟器通过。该现象缺少独立性能对照，不能据此推断真实设备的提速幅度。

**待验证**　用实体手机的本地文件管理器和云盘分别测试 MIME 匹配、授权到期、长时间无响应、切换应用，以及进程被系统回收后重新分享。跨端配对和真实按键回执仍按[阶段签收表](./verification.md)单独验收。
