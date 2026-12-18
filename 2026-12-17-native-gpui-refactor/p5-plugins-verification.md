# P5 · Android 插件管理与原生面板验证

2026-12-18 · [阶段计划](./p5-mobile.md) · [首轮构建和生命周期](./p5-android-verification.md) · [桌面 Hotkey](./p4-hotkey-verification.md)

**本轮结论**　Android 15 x86_64 模拟器已通过系统选择器导入签名 Hotkey，并由 Rust 宿主实际运行 Wasm，Compose 显示移动端控制页。同一包在 Windows 双宿主回环产生执行回执。两组实验独立运行，尚未完成手机与 Windows 之间的实机控制。

## 插件页面生命周期复测

2026-12-18 使用[原生应用 86c46a7](https://github.com/synra-rs/synra/commit/86c46a7c463d398e2221decbdc8b051fde5a32c6)复测[撤权与输入](./p4-page-lifetime.md)。在新的 Android 15（API 35、x86_64）模拟器上运行调试包。18 个测试均返回成功，未跳过，耗时 210.473 秒。APK 中 arm64-v8a 和 x86_64 的原生库检查通过，`:app:lintDebug` 通过。此次仅执行了 x86_64 版本。

| 范围 | 通过 | 核对内容 |
| --- | ---: | --- |
| 宿主与设备 | 6 | 订阅、取消、Activity 重建、扫描、名称编辑、筛选及确认隔离 |
| 插件控制页、发布者和审计 | 3 | 签名 Hotkey 的安装与逐项授权、隐藏和恢复时更换页面凭据、撤权结束订阅、密钥决定与清理历史 |
| 外部插件包、附件和读取 | 9 | 延后读取、缺少授权、取消和超时、失效确认与迟到的流 |

在原生仓库准备测试用签名包，按 [Android 说明](https://github.com/synra-rs/synra/blob/86c46a7c463d398e2221decbdc8b051fde5a32c6/android/README.md)在专用模拟器安装调试 APK 和测试 APK。指定测试类可排除依赖另一台设备的 Hotkey 和触控性能探针。以下命令要求已设置模拟器序列号 `$serial`。

```powershell
$classes = 'HostTest','PluginTest','PublisherTest','DeviceTest','ExternalPackageTest','AttachmentTest','AuditTest','DocumentReaderTest'
$selected = ($classes | ForEach-Object { "com.synra.app.$_" }) -join ','
$runner = 'com.synra.app.nativepreview.test/androidx.test.runner.AndroidJUnitRunner'
$result = adb -s $serial shell am instrument -w -r -e class $selected $runner
$result
if ($LASTEXITCODE -or !($result -match '^OK \(18 tests\)') -or
    @($result -match '^INSTRUMENTATION_STATUS_CODE: 0$').Count -ne 18) {
    throw 'Expected all 18 checks to pass without skips'
}
```

模拟器测试没有向 Windows 发送系统按键或真实鼠标输入。配对设备之间的网络波动、物理触摸与控制释放仍按 P5、P6 分项验收。

## 分工与约束

- Synra 管理文件读取、校验、安装、权限、设备、配对和页面生存期。选择目标、快捷键布局、执行请求与结果文案归 Hotkey。移动端应用代码没有根据插件 ID 分支。
- 系统选择器和[外部打开与分享入口](./p5-external-packages.md)交给应用的 `content://` URI 仅在宿主读取。Kotlin 每次读取 64 KiB，Rust 单块上限 128 KiB，总量上限 96 MiB。每个资料只允许一份正在写入的包。取消、超限、校验完成和关闭时删除暂存文件。启动取得独占资料后清理上次中断的暂存文件。
- Core 持有已审核内容。安装或放弃需要审核令牌。安装、授予运行权限、启用分开处理。可选权限默认不勾选，不可用的权限禁止勾选。启用、停用、撤权、卸载均复核宿主代次和插件修订。签名指纹只供核对。
- 首页订阅只带插件数和目录修订号。目录有变化时才读取详细权限。设备发现不会重复传输全量插件目录。Compose 只解释经 Rust 校验的布局、网格、文字、状态、按钮和单行输入，事件只携带页面凭据、节点编号和可选文本。
- 首次操作消费当前页面凭据。重复操作、过期页面和撤权后的操作均失败。变化提示由单个观察者接收，页面未变化时保留输入。进入后台立即停用旧控件，前台重新读取，退出释放页面。关闭插件页不关闭应用宿主。

## 实测记录

| 环境 | 结果 |
| --- | --- |
| Windows Rust 工作区 | 格式检查、全目标 Clippy 和含忽略项的 96 项测试通过。两个独立回环资料配对并安装同一签名包。选择设备后出现网格，重复提交一次按键只记录一次输出，收到“已执行”。隐藏、恢复、撤权后旧操作无效 |
| Android 调试构建 | arm64-v8a、x86_64 均含宿主和 JNA。`zipalign -c -P 16 4` 通过，Lint 0 错误、7 条依赖版本提示。主 APK 未包含测试包 |
| Android 15 模拟器 | API 35，x86_64，1080 × 2400。开启 `requireHotkey true`，3 项通过，0 跳过。覆盖损坏包、签名核对、重复安装请求、未授权启用、授权、实际运行、隐藏与恢复、退出、撤权、卸载 |
| 手动交互 | 从系统最近文件选择 `Hotkey.synra`，核对指纹，授权设备和事件能力，未授予存储权限。打开面板显示“没有已配对的电脑”。后台恢复、系统返回键和撤销授权通过。进程重启后仍为“待授权”，暂存目录为空 |

测试包使用一次性测试密钥签名。指纹 `67A6 AB05 8854 14CB` 仅用于复核此轮产物。私钥已删除，重新生成后指纹和摘要均会不同。构建与仪器测试命令见应用仓库 `android/README.md`。

| 产物 | 字节 | SHA-256 |
| --- | ---: | --- |
| Hotkey 0.1.0 | 59,415 | `A7C968F9D0CCDEAA3ED9A6B77EBEC971829CBC0BB92E55565528EC22CAD2D1E9` |
| 调试 APK | 112,299,584 | `39A85929BADF648A54AC320286BDD2E7E4EC0358770EF6F2FDD21A06CB8F3BE6` |
| 仪器测试 APK | 490,572 | `6572C940AE5E1C711AA4A4E64479B8367BA9CF4493FB0C37E9A43B28C0F0C2EF` |

## 故障与回归

1. Activity 重建测试留下进程宿主，后续插件测试无法启动第二个局域网宿主。重建测试改用独立缓存资料，并在 Activity 销毁后释放宿主。调试版已有插件的冷编译曾使立即停机超过 8 秒，仍需在优化包验证编译中断和停机耗时。
2. 面板等待变化时按返回键出现 ANR。`dumpsys activity lastanr-traces` 与 NDK 符号还原显示，`dismiss` 同步唤醒 `changed`，主线程在 Rust 监听器锁释放前再次轮询。观察协程改用排队的 `Dispatchers.Main`，退出时先取消订阅再释放页面。自动测试覆盖带未完成订阅的隐藏、恢复和退出，另以系统返回键复测。

## 仍待签收

- Android arm64 实体机与 Windows 同网发现、配对、双方授权和真实按键回执。当前生产宿主未开放模拟按键，回环仅使用测试记录器。
- 进程回收、离线恢复、API 24 和 37、优化包冷编译、燃料与超时、前后台耗电。调试包结果不外推至真机。
- [发布者密钥](./p2-publishers.md)已接入桌面。Android 已支持[额度、审计和保留期](./p5-audit.md)与[发布者密钥管理](./p5-publishers.md)，完整设置页仍待完成。后续已验证模拟器与 Windows 间的[插件同步](./p5-sync-release-verification.md)及[普通附件](./p5-attachments-verification.md)。Swift 绑定已重新生成，Apple 目标尚未验证。
