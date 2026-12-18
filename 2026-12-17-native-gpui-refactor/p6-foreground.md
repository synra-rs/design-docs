# P6 · Android 前台触摸与控制会话

**验证日期**　2026-12-18。Core `e439ca2`，Touchpad `ce04a36`，Android 15 API 35 x86_64 模拟器，Windows 侧使用 `android_peer --touchpad` 回环记录器。只对本次实测链路给出结论。P6 仍需真机与真实指针验收。

## 谁能启动连接

1. 手机插件通过组件树选择设备。只有当前插件页面的按钮交互可以调用 `input-session open`。宿主检查启用、信任和授权版本、设备配对与屏蔽状态、近期地址和目标平台。手机必须拥有 `device:list`、`device:input` 和匹配该设备的 `device:send` 权限。插件拿到的编号仅指向这次提议，此时不会连电脑。
2. 宿主检查下一次发布的 `GestureSurface` 是否属于同一页面、代次和目标。手机在插件布局外显示配对名称、完整设备 ID 和明文风险。用户在此处确认才允许建连。即使插件在自己的页面写了不同的名称，也无法替换宿主确认页里的目标。
3. 同一提议只能建立一次连接。电脑需要同名插件、有效授权及 `platform:control-pointer`。每次都等接收端允许，手机的等待状态不能采集触点。电脑 GPUI 的人工确认入口见[首轮验证](./p6-gesture-verification.md)。本次模拟器实验用示例的标准输入代替 GPUI 按钮。
4. 仅当前页面的手势批次可提交输入帧。宿主核对提议编号后换成真实会话编号。插件不能指定套接字，也不能通过后台事件、普通动作或定时器续租。

## 线程和停止路径

| 位置 | 职责 | 关键限制 |
| --- | --- | --- |
| Android `GestureArea` | 用户确认、等待、显示本次控制目标、停止 | 可见且聚焦时由主线程安排续租。等待约 180 ms 一次，激活约 300 ms 一次，IO 工作线程查询 |
| `TouchCaptureView` | 接收原生触点、每帧回调和一次性长按定时器 | 每个样本最多两个触点。抬起事件包含最后位置。使用同一个 uptime 时钟，精度为毫秒，接口单位为微秒 |
| `synra-mobile` | 以页面令牌和节点编号换取一次性提议，连接激活后绑定实际尺寸 | 不接收任意设备地址或鼠标命令。页面隐藏会清空令牌并中断等待中的读取 |
| `synra-host` | 管理捕获、手势队列和发送许可 | 每次捕获只有一个异步消费者。队列 32 个样本，批次最多 8 个。插件工作线程处理批次，不为每个触点更新界面树 |
| Touchpad Wasm | 按[手势契约](./p6-native-plugin.md)决定移动、点击、滚动和拖拽 | 只有当前批次的答复能为仍在按下的触点设置长按截止时间 |
| Core | 传输、续租和释放 | 发送端前台租期 750 ms，接收端独立租期 1 s。计时阈值不代表实测释放耗时 |

失焦、切后台、用户停止、区域尺寸变化、第三指、系统取消、撤权或页面失效时，宿主直接关闭会话并停止采样。停止路径不等待插件返回。回到前台只能重新发起。连接未加密，ID 与配对记录不能提供密码学身份认证，仅限可信局域网。

## 建连期间失去前台

2026-12-19 · [App f303a7d](https://github.com/synra-rs/synra/blob/f303a7d90bbc72b0dbb428dad4fa71a9e0244cbf/android/peer.md#单独验证前台控制的取消时机)，Touchpad 0.2.1，Core bc20092。此前停止操作依赖手机界面持有的连接对象。若工作线程还没有返回连接，失焦只能等线程交还对象后再清理。Activity 暂停且仍有窗口焦点时也需要停止。

- [宿主提议](https://github.com/synra-rs/synra/blob/f303a7d90bbc72b0dbb428dad4fa71a9e0244cbf/crates/host/src/live/plugins/views/input/mod.rs)和实际连接共用停止标记。提议仅能绑定一次。取消后不能再建连或续租，旧提议上的取消不会影响新控制会话。[移动绑定](https://github.com/synra-rs/synra/blob/f303a7d90bbc72b0dbb428dad4fa71a9e0244cbf/crates/mobile-ffi/src/panel/touch.rs)提供 `TouchOffer.cancel()`，不必等待 `connect()` 返回。
- [Android 触摸页](https://github.com/synra-rs/synra/blob/f303a7d90bbc72b0dbb428dad4fa71a9e0244cbf/android/app/src/main/kotlin/com/synra/app/GestureArea.kt)监听窗口焦点和生命周期。暂停、停止、失焦、离开或用户取消均撤销本轮提议。只有窗口聚焦且生命周期为 RESUMED 才能确认和续租。迟到的连接会被关闭。已发出的请求可能先到达对端，仍需核对接收端最终结束。
- [双宿主回环](https://github.com/synra-rs/synra/blob/f303a7d90bbc72b0dbb428dad4fa71a9e0244cbf/crates/host/src/live/tests/touchpad/control.rs)用实际 Touchpad 包与指针记录器覆盖建连前取消、等待同意时取消、后续会话不受旧取消影响和拖拽释放。3 项宿主测试与 1 项移动接口测试通过。没有驱动真实系统鼠标。
- [API 35 x86_64 模拟器](https://github.com/synra-rs/synra/blob/f303a7d90bbc72b0dbb428dad4fa71a9e0244cbf/android/app/src/androidTest/kotlin/com/synra/app/GestureForegroundTest.kt)上 2 项通过。对实际 Compose 控件注入可延迟返回的连接和可独立暂停的生命周期。窗口仍聚焦时暂停并立即恢复，工作线程返回前已收到取消，返回后续租次数为零。另在生命周期保持前台时打开系统对话框，未确认的提议只取消一次。
- 调试 APK 重建两种 ABI，Kotlin 与 Swift 绑定重新生成。真机分屏、锁屏、厂商后台回收和跨机释放延时仍待验证。

## 验证结果

应用仓库 `android/peer.md` 的“触控板前台控制”记录了复验命令。测试包由本地独立仓库构建，未签名，仅在一次性资料中导入。Android 通过文件选择器安装并仅选择上述三项权限。电脑只授权控制指针。使用 adb 双向转发 TCP 和本地发现转发，结束后清除转发并删除临时模拟器。

| 实验 | 观察 |
| --- | --- |
| Rust 双宿主和移动接口 | 同包、两套授权。页面旧令牌、错误节点、重复连接、未允许时采集均被拒绝。隐藏唤醒读取任务。拖拽中撤销手机授权会释放指针 |
| 模拟器首轮请求 | 插件提交请求后电脑无会话。核对手机显示的完整 ID 并确认后出现 Pending。接收端允许后才出现 Created 和触摸区 |
| 轻点和水平滑动 | 记录一次 LeftClick，随后为水平 Move，竖向增量为零 |
| 双击后按住 | 先记录 LeftClick 和 LeftDown，移动后按手机 Home，接收端记录 Move 与 Released，状态为 Ended。恢复后没有重新连接 |
| 第二次请求被拒 | 新会话结束，未创建指针，没有执行指令 |
| 第三次请求获准后在手机停止 | 记录 Created、Released，状态为 Ended |
| 构建 | arm64-v8a 和 x86_64 调试 APK、仪器测试包及库架构校验通过。Android Lint 无错误，7 项版本更新提醒 |

## 本轮之后的验证计划

后续已在优化版模拟器补测多指、取消、旋转、强制停止和慢回执，详见[测量记录](./p6-android-timing.md)。

- 模拟器输入由 adb 产生。掌根拒绝标志处理是在本轮模拟器运行后补入并重新编译的。还需验证实际多指、第三指、取消、旋转和分屏失焦。
- 本轮接收器不会移动 Windows 系统指针。另用专用测试账户检查真实效果、Windows 侧停止和系统释放。
- 首次校验调试包时界面显示等待较久，未精确计时。另测优化构建下的冷启动与插件校验。按[性能矩阵](./verification.md)采集真机端到端分位数、功耗与网络中断释放时间。
