# P5 · Android 本机设置与设备管理

2026-12-18 · [移动端计划](./p5-mobile.md) · [共享宿主与 Compose 首页](./p5-android-verification.md) · [桌面设备管理](./p2-devices.md) · [桌面本机名称](./p2-name.md)

## 用户操作

1. 打开首页的「本机设置」，核对完整设备 ID。设备名称可以包含中文和表情符号，限 64 个 UTF-8 字节，不能全为空白或包含换行。保存时移除首尾空白。修改名称不改变设备 ID 和已有配对。对端在后续发现或配对时看到新名称。
2. 点「扫描设备」可短时提高发现频率。点「取消扫描」只结束当前轮次的额外查询。后台发现、已在途的回复和历史记录保留。扫描到期不代表网络中所有设备都已响应。
3. 有设备记录时，在分组中按名称、平台或设备 ID 搜索。优先显示屏蔽状态，其次判断是否配对，再按近期地址分为附近和曾见。离线的已配对设备仍在「已配对」中。仅有历史记录的设备需重新发现后才能发起配对。
4. 配对弹窗显示对端名称、完整设备 ID 和六位配对码。先当面核对两台屏幕，确认认识对方且数字相同。配对码不能验证设备身份，配对不会自动授予插件权限。详见[一次配对的边界](./p2-devices.md)。可以确认、拒绝本次或选择「拒绝并屏蔽」。屏蔽前需再次确认设备名称和完整 ID。「返回核对」只退出二次确认。发起方仍可撤回等待中的请求。
5. 解除屏蔽允许后续配对请求，双方仍需重新确认。解除配对会中断相关传输，移除本机关系。对端保留自己的记录。当前传输为明文，只在可信网络使用非敏感数据测试。

## Android 设备链接

在「本机设置」复制本机设备链接。与 [Windows](./p2-devices.md#windows-设备链接) 使用相同的 `synra://device?id=<设备 UUID>`。链接包含长期设备标识，剪贴板和转发应用可能留存，只向可信对象分享。

- 系统调起后回到设备页点「查看链接」，先核对完整 ID。已知设备可点「查看设备」，回到全部分组并按 ID 精确筛选。名称或平台即使与完整 ID 相同也不会命中。屏蔽、历史和离线状态沿用现有设备操作规则。
- 未知设备可手动「扫描查找」，然后再次查看。链接指向本机时不能扫描或配对。收到链接不会自动扫描、建立连接、解除屏蔽或替用户确认配对。
- [接收与校验](https://github.com/synra-rs/synra/blob/157f990498399eb52a38288cffaaf961b549a99b/android/app/src/main/kotlin/com/synra/app/DeviceLinks.kt)只保留最近一个有效 ID。重复链接合并，新请求使旧提示上的操作失效。全零 ID、额外参数、片段、编码变体、混入文件或文本内容的请求均不能定位设备。文件分享仍走[插件包导入](./p5-external-packages.md)。
- [提示与操作](https://github.com/synra-rs/synra/blob/157f990498399eb52a38288cffaaf961b549a99b/android/app/src/main/kotlin/com/synra/app/DeviceLinkControls.kt)只在设备页空闲时显示，保留改名草稿和当前页面。Activity 重建后仍可查看，进程被回收后需重新打开链接。

2026-12-19，[App 157f990](https://github.com/synra-rs/synra/blob/157f990498399eb52a38288cffaaf961b549a99b/android/README.md#用设备链接定位) 使用已有的双架构调试库和 UniFFI 绑定，未改动 Host 与移动端 Rust 接口。3 项 JVM 测试通过。API 35 x86_64 独立模拟器上通过 [4 项入口测试](https://github.com/synra-rs/synra/blob/157f990498399eb52a38288cffaaf961b549a99b/android/app/src/androidTest/kotlin/com/synra/app/DeviceLinkIntentTest.kt)和 2 项改名、外部插件包回归。系统解析到 MainActivity。冷启动、重建、主动扫描与取消、热启动保留草稿使用隔离宿主。匹配后定位使用注入的设备行。APK 已检查入口隔离、两种 ABI 及对齐。真机剪贴板、浏览器调起及 Android 与 Windows 互发仍待验。

## 解除操作的二次复核

2026-12-19 · [App f8784b0](https://github.com/synra-rs/synra/commit/f8784b04abd60ff429d5f18fea42795bfacab72e)。Android 和 GPUI 共用[解除入口](https://github.com/synra-rs/synra/blob/f8784b04abd60ff429d5f18fea42795bfacab72e/crates/host/src/live/actions.rs)。配对、请求响应和移除设备关系各自使用对应的数据。移除操作已经不能只传设备 ID。

- [Android](https://github.com/synra-rs/synra/blob/f8784b04abd60ff429d5f18fea42795bfacab72e/android/app/src/main/kotlin/com/synra/app/DeviceRow.kt) 在宿主代次、设备 ID、名称、关系或可操作状态变化时关闭旧确认。[移动接口](https://github.com/synra-rs/synra/blob/f8784b04abd60ff429d5f18fea42795bfacab72e/crates/mobile-ffi/src/devices.rs)接收确认过的设备行，按当时的配对和屏蔽标记确定操作，不从刷新后的行推断用户意图。
- [桌面](https://github.com/synra-rs/synra/blob/f8784b04abd60ff429d5f18fea42795bfacab72e/crates/desktop/src/workspace/device.rs)保留焦点、选择与会话复核。两端进入宿主后，如有待处理配对，或数据库中找不到同 ID、同名、同关系的记录，操作失败，不中断原传输。成功时仍仅移除本机记录。这里没有为删除后以相同名称重新配对的记录分配独立版本号。
- [移动宿主测试](https://github.com/synra-rs/synra/blob/f8784b04abd60ff429d5f18fea42795bfacab72e/crates/mobile-ffi/src/tests/devices.rs) 4 项通过。包含旧名称、代次不符、错误关系、第三台设备发起配对、重复解除及对端记录保留。GPUI 通过设备读取失败时的确认失效和焦点恢复测试。[API 35 模拟器](https://github.com/synra-rs/synra/blob/f8784b04abd60ff429d5f18fea42795bfacab72e/android/app/src/androidTest/kotlin/com/synra/app/DeviceTest.kt) 2 项通过，分别验证改名与关系变化需重新确认、替换配对请求不会沿用屏蔽确认。窗口交互使用注入设备行，配对使用隔离宿主回环。

## 实现约束

- [移动端设备接口](https://github.com/synra-rs/synra/blob/049ee3c5aba4446eeb38ff81289d30de0c86308d/crates/mobile-ffi/src/devices.rs)接收页面看到的会话代次。绑定校验会话，宿主复核原名称、扫描编号或配对请求编号。名称写入由 Rust 串行处理，发现线程和配对沿用同一身份，无须重新创建宿主。扫描编号和名称字节上限随首页快照返回。
- [名称编辑](https://github.com/synra-rs/synra/blob/049ee3c5aba4446eeb38ff81289d30de0c86308d/android/app/src/main/kotlin/com/synra/app/DeviceNameDialog.kt)使用单行输入和 UTF-8 字节提示。输入法仍在合成、没有实质更改或名称无效时禁用保存。取消时可以继续编辑或放弃。已有草稿与当前名称冲突时，保留输入并要求重新核对。
- [首页状态](https://github.com/synra-rs/synra/blob/049ee3c5aba4446eeb38ff81289d30de0c86308d/android/app/src/main/kotlin/com/synra/app/HomeViewModel.kt)由 ViewModel 管理。Activity 重建复用草稿。未编辑的名称跟随宿主变化。异步保存失败保留输入，过期会话回调无法覆盖新会话。进程结束后重新读取已保存名称。
- [设备列表](https://github.com/synra-rs/synra/blob/049ee3c5aba4446eeb38ff81289d30de0c86308d/android/app/src/main/kotlin/com/synra/app/DeviceScreen.kt)按设备 ID 使用懒加载列表，按设备记录、筛选条件、搜索文字缓存结果。配对请求优先于名称编辑弹窗。收到不同编号的请求时，[确认弹窗](https://github.com/synra-rs/synra/blob/049ee3c5aba4446eeb38ff81289d30de0c86308d/android/app/src/main/kotlin/com/synra/app/DeviceRow.kt)从核对配对码重新开始。

## 验收记录

按 [Android 构建与模拟器步骤](https://github.com/synra-rs/synra/blob/049ee3c5aba4446eeb38ff81289d30de0c86308d/android/README.md)运行。下表分别列出真实网络回环、测试数据与原生界面验证的范围。

| 环境 | 证据 |
| --- | --- |
| [Rust 移动宿主](https://github.com/synra-rs/synra/blob/049ee3c5aba4446eeb38ff81289d30de0c86308d/crates/mobile-ffi/src/tests/devices.rs) | 双资料回环，改名后对端再次发现并读取新名称，建立配对后重启保留设备 ID、名称和配对。验证越界名称、过期编辑、跨会话操作、替换扫描、错误请求、取消和无回复到期。另测拒绝并屏蔽、拒绝重放及解除屏蔽 |
| [Android 仪器测试](https://github.com/synra-rs/synra/blob/049ee3c5aba4446eeb38ff81289d30de0c86308d/android/app/src/androidTest/kotlin/com/synra/app/DeviceTest.kt) | Android 15、API 35、x86_64。隔离资料下启动扫描并等待结束。真实 Compose 输入验证空白、超长、64 字节边界、重建后保留草稿、外部改名冲突、载入、放弃和保存回读 |
| Android 测试数据 | 在可控的扫描状态下核验取消按钮准确返回当前编号。用构造的设备记录检查筛选优先级和搜索匹配。用连续两个测试配对请求操作实际弹窗，确认第一次的选择不会传给第二次 |
| 构建 | 检查调试包和未签名 Release 的 arm64-v8a、x86_64 原生库与 16 KiB 对齐。模拟器运行调试包 |

### 小屏配对回归

2026-12-18 在 Android 15 API 35 x86_64 模拟器上复测[配对弹窗](https://github.com/synra-rs/synra/blob/36e92221ad5d174818695818f68b9b2e6a7cd6cc/android/app/src/main/kotlin/com/synra/app/DeviceRow.kt)。最初的自动点击能点到仅露出一部分的「拒绝并屏蔽」。现在三个动作都在弹窗底部，设备信息和说明可独立滚动。屏蔽二次确认复用同一份设备信息布局。

- [仪器测试](https://github.com/synra-rs/synra/blob/36e92221ad5d174818695818f68b9b2e6a7cd6cc/android/app/src/androidTest/kotlin/com/synra/app/DeviceTest.kt)在 320 × 480 和 360 × 640 dp 下检查完整 ID、前导零、明文说明、插件权限说明和三个按钮的屏幕边界。另核对 320 × 480 dp 截图，确认按钮均完整可见。
- 两次请求使用同名设备与不同 ID。在第一次请求的屏蔽确认页切换到第二次请求，须重新核对新设备 ID 和配对码。返回后仍可再次查看，最终只提交第二次请求。
- 配对窗口使用构造的请求和隔离资料。移动宿主另跑三项 Rust 设备测试。调试 APK 验证两种 ABI 与 16 KiB 对齐。ARM64 在本轮仅做构建与包检查。

扫描加速只持续约 1.2 秒，繁忙模拟器的无障碍轮询曾错过取消按钮。回归拆为真实扫描到期、固定请求下的按钮回调与 Rust 端拒绝过期取消三个检查，保留生产扫描时长。

尚需验证 Android 真机与 Windows 之间的组播发现、断网恢复、真实配对和改名传播，另需覆盖 API 37 局域网权限变化与进程回收。
