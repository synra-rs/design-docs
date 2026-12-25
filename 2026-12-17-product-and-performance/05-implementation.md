# 05 · 输入节奏、事件等待与快捷键回执

[返回专题](./README.md) · [原始假设与验证计划](./03-performance.md) · [App 实现清单 §9](../2026-10-14-architecture-and-contracts/08-ipc-and-frontend.md#9-实现清单)

2026-12-17 · 第一轮开发记录

本轮优先解决源码里能定位、在本机能复现的问题。Core 负责输入发送和事件顺序，App 负责把事件送到窗口。Hotkey 自行筛选设备、解释按键、核对回执。宿主没有新增全局目标或快捷键业务接口。

## 连续移动时，接收端每隔多久开始处理下一包

先给 Core 原实现加上同一个测量用例，再换发送循环。两端在同一台 Windows 电脑上用 TCP 回环通信。接收端用模拟指针记录每次进入执行函数的时刻，随后按指定时长等待再返回。发送端在前一包尚未确认时就能排入下一次移动。每组 121 次移动，统计相邻的 120 个间隔，使用开发构建。

| 模拟处理时间 | 原实现频率 | 改后频率 | 改后复测频率 | 原间隔 P50 / P95 | 改后间隔 P50 / P95 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 ms | 56.70 Hz | 58.37 Hz | 58.35 Hz | 17.61 / 18.17 ms | 17.07 / 17.68 ms |
| 8 ms | 38.14 Hz | 58.14 Hz | 58.27 Hz | 26.17 / 26.95 ms | 17.13 / 17.74 ms |
| 20 ms | 26.13 Hz | 47.85 Hz | 47.85 Hz | 38.22 / 39.09 ms | 20.86 / 21.36 ms |

频率按全部间隔的总时长计算。表中改后分位数取首次结果。这里测的是接收端处理节奏，未包含手机采样、页面排队、手势识别和屏幕显示，不能据此判断触摸板端到端 P95 是否达到 35 ms。

[Core b582c64](https://github.com/synra-rs/synra-core/commit/b582c64df860873f5311993c801d42c3cdab8ce7) 保留逐包执行确认和 60 Hz 上限。从上次发包开始计时，收到确认时只等待剩余间隔。慢确认不再额外叠加一整个周期，迟到也不集中补发。

空队列改为等待入队、关闭、心跳或页面存活期限。发送前复核授权，过期页面不能靠一次迟到的状态查询恢复控制。曾尝试用条件变量同时控制短帧间隔，Windows 上约 17 ms 的等待有时延长到约 31 ms，因此短间隔保留线程定时休眠。

在 Core 仓库复测当前实现时运行以下命令。要重跑基线，可在独立的 `0934c91` 工作树只应用 `b582c64` 的 `src/input/tests` 部分。

```powershell
cargo test --locked -p synra-core --lib input_cadence_over_loopback -- --ignored --nocapture
```

## App 空闲时等待什么

[Core 3af3f9d](https://github.com/synra-rs/synra-core/commit/3af3f9de8d27296cdaf037ebe217eccc807f16d9) 在同一把锁下分配序号并入队，避免并发发布时后一个序号先送达。消息到达会唤醒等待者。超时保留订阅，移除订阅会明确告知等待者退出。

[App dd7fbe2](https://github.com/synra-rs/synra-app/commit/dd7fbe2da9e99d96381dcea660543fc6ab8fb09f) 去掉事件线程的 20 ms 空轮询。队列空时等到事件到达或下一次每秒清理任务，持续有事件时也会清理过期窗口和上传。退出时直接取消订阅，窗口投递失败也会释放队列。

这减少了这两个循环主动设置的定时唤醒。尚未记录进程树的实际唤醒次数、CPU、内存或电量变化。

## Hotkey 怎样判断电脑执行了快捷键

- [目标筛选 b969bf5](https://github.com/synra-rs/synra-plugin-hotkey/commit/b969bf5baa8677fe6eceb1de52b74248b72f1921) 允许手机、无界面设备与电脑同时出现在已配对列表。插件仅展示支持的电脑，继续检查设备 ID 格式和重复项。
- [执行和回执 498f659](https://github.com/synra-rs/synra-plugin-hotkey/commit/498f659daee1fe77b993d12c5bb95dc7d0bb71a1) 将固定按键映射到宿主支持的 `Ctrl+C`、`Meta+C` 等格式。第一次实际包回环发现旧写法 `^c` 在权限检查之前就被解析器拒绝。macOS 重做的显示和发送统一为 Cmd Shift Z。
- 宿主可能先向页面投递原始消息，再执行插件回调。插件核对请求 ID 和发送设备，只保留第一份匹配结果，随后通过新增的 `event:emit:_plugin.@synra-plugin/hotkey.ready` 权限发送本地通知。通知只携带请求 ID，页面通过 `hotkey.take-response` 读取一次结果。旧轮询动作已移除。
- 正常路径不再每 120 ms 查询。通知缺失时，页面在 4.5 秒补查一次，5 秒仍无结果就提示用户先检查电脑，不会自动重发按键。插件最多保留 64 条请求和结果。[漏通知后的恢复 6c55176](https://github.com/synra-rs/synra-plugin-hotkey/commit/6c5517605416b3511882e6fc25d4ac140eabf669) 会等待其他并发请求完成，再释放旧订阅，下次操作时重新订阅。

[App 回环用例 a6ae450](https://github.com/synra-rs/synra-app/commit/a6ae450109fc58c00f0d54fc31276609a52b34d9) 使用两个独立的宿主状态和实际 Wasm 包。接收端关闭按键模拟，核对发送端入队后尚无结果、通知到达后能读取具体拒绝原因、再次读取为空。该用例不产生真实按键。

## 验证范围

Core 常规单元测试通过 788 项，节奏用例单独运行。App 通过 Rust 测试 415 项、前端测试 786 项、21 项契约检查、默认 Tauri 编译和前端生产构建。Hotkey 通过前端测试 19 项、Rust 测试 4 项和插件包校验。Hotkey 和 Touchpad 的实际包验收命令见 [App 贡献指南](https://github.com/synra-rs/synra-app/blob/a6ae450109fc58c00f0d54fc31276609a52b34d9/CONTRIBUTING.md#插件集成验收)。

当前没有连接 Android 真机。下一轮先在同一台手机上关联采样编号与执行确认，合并移动时保留最早和最新编号。用这些数据区分页面等待、插件执行和网络耗时，再决定是否需要动作缓存或 IPC 前合并。真实按键、指针、后台切换、冷启动和空闲资源按 [03 的环境与样本计划](./03-performance.md#第一轮怎么测) 单独验收。
