# P5 · 插件双向同步与 Release 联调

[回到 P5](./p5-mobile.md) · [前次验证](./p5-plugins-verification.md) · [验收矩阵](./verification.md)

2026-12-18。Android 15 x86_64 模拟器已与 Windows 测试宿主配对，双向传输同一份签名 Hotkey，验证独立授权、拒绝及成功回执。Windows 示例只向内存记录器写入按键。实体机、GPUI 生产桌面执行和真实局域网仍待验收。

## 移动端发送确认

2026-12-19 · [App 0990e1c](https://github.com/synra-rs/synra/commit/0990e1c971b85fb2e9bc4b7cc5e26b995a0ad181) · Android Debug。[附件与插件包确认框](https://github.com/synra-rs/synra/blob/0990e1c971b85fb2e9bc4b7cc5e26b995a0ad181/android/app/src/main/kotlin/com/synra/app/OutgoingDialog.kt)把接收方、发送内容和授权范围放入可滚动区域，单独显示未加密提醒。发送前检查对应设备 ID、名称、配对、屏蔽和可达状态。界面一旦观察到目标变化或设备读取失败，即便设备随后恢复原状态，也需取消并重新发起。

- [目标检查](https://github.com/synra-rs/synra/blob/0990e1c971b85fb2e9bc4b7cc5e26b995a0ad181/android/app/src/test/kotlin/com/synra/app/DestinationTest.kt) 2 项 JVM 测试通过。覆盖设备同名、改名、离线、解除配对、屏蔽和读取失败。
- [API 35 模拟器](https://github.com/synra-rs/synra/blob/0990e1c971b85fb2e9bc4b7cc5e26b995a0ad181/android/app/src/androidTest/kotlin/com/synra/app/OutgoingDialogTest.kt) 2 项通过。用注入的请求检查长文件名下的提醒和取消、改名后恢复仍禁用发送、换新请求后可重新确认。测试回调仅记录选择，未向实际设备发送。下文保留前次真实双端联调记录。

## 移动插件集成检查

在 App 根目录运行 [`./scripts/android-plugins.ps1`](https://github.com/synra-rs/synra/commit/c9c1713fe7d52286201d1f4851914db6d180ae15)。同级需有 Core、Starter、Hotkey、Touchpad，版本见 `scripts/native-revisions.ps1`。脚本构建 SDK 往返测试模块和三个插件，用临时密钥签署 Hotkey 的测试副本，然后串行运行依赖真实插件包的移动宿主用例。发布用插件不使用测试密钥。

本机使用已有依赖缓存，离线通过 11 项，覆盖三个插件的启动检查、权限、交互中断、发布者吊销、附件和同步等。已[更新双宿主测试的解除配对流程](https://github.com/synra-rs/synra/commit/5c3d795766778bbfcd670ab86188f862226a1c62)，定向通过重启后解除配对、拒绝与拉黑、签名同步三项检查。

手动触发 Android 工作流会加 `-WithHostTests`。本轮仅本机跑快速路径，跳过计时探针，未实跑远端工作流、全新系统或真机。

## 复现环境

- Android API 35，Google APIs，1080 × 2400，2 vCPU，1792 MiB，SwiftShader。Windows 10 使用 WHPX。仅在本机隔离测试，传输尚未加密。
- 从应用仓库的 `android/peer.md` 复现。启动空白模拟器后配置 UDP 回环转发 45821 → 32101，再按发现结果用 adb 转发本次 TCP 端口。双方核对设备 ID 和六位码，切换方向使用新的接收端。进程重启须重新查询端口。
- Windows 使用 `test-peer` 功能下的 `android_peer`，共享真实宿主与协议。分别与 Android 调试包和优化包联调。未测试局域网广播、真实 Wi-Fi 抖动或系统级键盘注入。
- Hotkey 0.1.0 测试包 59,415 字节，SHA-256 为 `A7C968F9D0CCDEAA3ED9A6B77EBEC971829CBC0BB92E55565528EC22CAD2D1E9`，测试公钥指纹 `67A6 AB05 8854 14CB`。测试私钥已清理，再次签名后需记录新摘要。

## 宿主和插件的边界

| 入口 | 约束与结果 |
| --- | --- |
| 插件管理 | 用户选择设备。共享宿主检查当前插件和目标，只在对端缺少插件时给出限时方案。原生确认框展示目标、插件 ID 和版本。Rust 持有实际方案，确认或取消均消费一次性凭据，网络等待不持有队列锁 |
| 插件页面 | 插件可以提出请求，宿主独立绘制确认。页面更新、隐藏、关闭后不能使用旧确认。由 SDK 测试组件验证。本次联调的 Hotkey 0.1.0 使用管理页入口。后续 [Hotkey 0.1.1](https://github.com/synra-rs/synra-plugin-hotkey/blob/15526fb1b8ae2fa70232b3d01a31405753081a4d/README.md) 已支持在检查后请求同步 |
| 接收 | 首页投影当前进程的插件传输。接受、拒绝、取消与审核都要匹配宿主代次和传输 ID。收完后还要主动审核包、决定安装、授权和启用。普通附件另行处理 |
| 业务动作 | Hotkey 负责选择目标、命令、等待和展示回执。宿主检查能力。Compose 和绑定不根据 Hotkey ID 特判 |

## 联调记录

1. **Android → Windows**。调试包从系统选择器导入、授权并启用。第一次取消同步，Windows 无收件任务。第二次 Windows 拒收，发送端没有显示成功。第三次接受，Windows 逐字节核对原包。审核和安装后无自动授权。
2. **权限变化**。Windows 排除 `platform:simulate-keys` 后启用。点击复制，手机显示「接收端未授权模拟按键」，记录器增量 0。撤权、重新授予模拟按键并启用，手机收到成功回执，仅新增一次 Ctrl+C。再次排除该权限，复测拒绝且计数不变。
3. **Windows → Android**。新 Windows 宿主本地审核、安装、授权并启用原包，发送至配对的 Release 应用。手机显示待接收，接收后仍需打开审核，核对指纹与版本。安装并授予设备列表、发送及两项事件能力后启用。打开控制页，选择测试电脑，点击复制收到成功回执，记录器仅新增一次 Ctrl+C。
4. **重启**。切断转发并退出 Windows 测试宿主。强停重启后保留 1 台已配对设备与 1 个运行中插件。重新打开 Hotkey 回到选设备页，原目标显示离线。

Rust 全工作区开启所有特性并包含忽略用例，98 项通过。覆盖过期或重复决定、跨代次、拒收、包内容、无自动安装授权、页面隐藏与确认。调试包的 3 项基础仪器测试启用签名样例并通过。压力探针单独运行，默认跳过。

## 构建与加载

| APK | 字节数 | SHA-256 |
| --- | ---: | --- |
| Debug | 113,653,568 | `B7E0FB506106994C81496932AE0EAC85EF9B009259C0C060B94ADFF93608C74E` |
| Release 未签名 | 50,904,463 | `4A71F59348BF491F10C75BAEDAFA8ED321BBCE9BAFA414048E8E230A4FA91A6F` |

- R8 初次构建因 JNA 的桌面 AWT 引用失败。仅对四个缺失的 AWT 类定向忽略警告。Debug 与 Release Lint 各 0 错误、7 条版本提示。JNA 预编译库保留未剥离警告。
- `android-verify.ps1` 检查应用标识、调试标志、两个 ABI 的宿主与 JNA、无内嵌插件、全部 6 个原生库的架构和 ELF LOAD 对齐，并验证 ZIP 对齐。参阅 [Android 16 KiB 页支持](https://developer.android.com/guide/practices/page-sizes)。实际 16 KiB 页设备待测。
- `android-release-smoke.ps1` 仅对临时副本进行[测试签名](https://developer.android.com/tools/apksigner)，在空白模拟器安装并启动，随后删除临时副本和密钥。原包保持未签名，未发布。测试结束移除转发和一次性模拟器。

## 性能记录

冷启动使用 `am start -S -W`。系统 TotalTime 和应用内 homeReadyMs 的起点不同，分别统计。P50、P95、P99 采用最近秩，单位毫秒。

| 场景 | 样本 | 系统 P50 / P95 | 首页 P50 / P95 |
| --- | ---: | ---: | ---: |
| Release 空资料，含首次启动 | 5 | 1494 / 1918 | 478 / 814 |
| Release 已启用 Hotkey，已配对但离线 | 20 | 1272 / 1423 | 511 / 763 |

前两轮压测的输入方式不同，保留全部数据。`adb shell input tap` 固定点位实验未读取按钮状态，不能将差额归为网络丢包。

| 操作 | 注入 | Windows 记录器增量 | 观察 |
| --- | ---: | ---: | --- |
| 连点复制，每次 sleep 320 ms | 100 | 51 | 总耗时 36,141 ms，未识别忙碌窗口 |
| 连点复制，间隔 1 s | 20 | 20 | 仅统计记录器 |
| 交替复制和剪切，每次 sleep 320 ms | 40 | 27 | 复制 14 次，剪切 13 次 |
| 探针点击复制，最小间隔 360 ms | 40 | 20 | 20 次忙碌，20 次收到成功回执 |
| 探针逐次等回执再点 | 100 | 100 | 忙碌、未确认均为 0，复制计数 112 → 212，剪切保持 13 |

`HotkeyProbe` 从输入注入前开始计时，要求先观察到等待，再看到按钮恢复且成功回执匹配。串行 100 次最小 301、P50 **620**、P95 **652**、P99 **662**、最大 671 ms。包含模拟器渲染、转发、无障碍查询和轮询。此值无法用于判断真实局域网的协议往返耗时。

[后续分段实验](./p5-hotkey-latency.md)记录了注入、提交、分发、变更通知、页面更新和绘制，另核对接收端执行次数。保留等待期防重入和授权校验。对端处理和协议回执到达仍需按同一请求细分。以真机和真实桌面重复采样，另测增加延迟、并发传文件和断线场景。[性能预算](./verification.md)仍待同口径验证。
