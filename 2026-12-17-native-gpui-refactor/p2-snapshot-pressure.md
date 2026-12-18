# R07 · 快照覆盖与前台输入

[桌面回归](./gpui-regression.md) · [宿主](./p1-host.md) · [桌面运行时](./desktop-runtime.md)

## 为什么能跳过修订

桌面从同一个 Host 订阅收到完整状态。修订 8 到 12 之间即使合并了文件审批和插件撤权，12 仍包含最新传输记录和插件授权。界面将 12 与**实际应用的 8** 比较。只有资料修订、插件集合、指针会话、收件提示、任务 ID 与状态都未变化时，才按进度更新处理。任何授权或任务状态变化都要执行完整处理。对同一订阅丢弃过期、重复或其他代次的回调。

- [宿主投影](https://github.com/synra-rs/synra/blob/f05d88c427d65765a88b2b4597cb0e4e8c7303bb/crates/host/src/live/projection.rs)为每个订阅者保留一份未读快照。替换一个订阅者的未读值记一次合并，两个慢订阅者同时被替换记两次。诊断页显示本次宿主运行的累计次数。它不能表示漏掉了多少条业务事件。
- [GPUI 接收任务](https://github.com/synra-rs/synra/blob/f05d88c427d65765a88b2b4597cb0e4e8c7303bb/crates/desktop/src/live/updates.rs)每轮只处理一份快照，随后让出前台执行权并安排下一轮。队列排空后等待通道唤醒。隐藏首页时仍保存最新进度，恢复时通知界面。待确认请求、插件停用和撤权照常处理。
- 需逐条交付的插件事件仍由各自的通道处理。涉及副作用的命令由宿主重新验证，不从快照推断应该重发哪些请求。

## 复现

在原生应用仓库运行，Windows 的可见性测试使用 GPUI 测试调度器。

```powershell
cargo test --locked -p synra-desktop -p synra-host --all-features -- live::updates::tests transfers::pressure coalescing_wakes --test-threads=1
$env:ITERATIONS='20'
cargo test --locked -p synra-desktop --features smoke,gpui/leak-detection -- live::updates::tests gpui_regression --include-ignored --test-threads=1
```

| 层级 | 注入与观测 |
| --- | --- |
| [两个回环宿主](https://github.com/synra-rs/synra/blob/f05d88c427d65765a88b2b4597cb0e4e8c7303bb/crates/host/src/live/tests/transfers/pressure.rs) | 停读一个订阅者，收到 1 MiB 文件提议，撤销运行中插件的授权，再接受文件。恢复时首次读取就包含撤权与接收完成，重复审批失败 |
| [诊断](https://github.com/synra-rs/synra/blob/f05d88c427d65765a88b2b4597cb0e4e8c7303bb/crates/host/src/live/diagnostics/tests.rs) | 512 轮合并共计 1,024 次，仅读到一条唤醒信号，启动日志仍在 |
| [GPUI](https://github.com/synra-rs/synra/blob/f05d88c427d65765a88b2b4597cb0e4e8c7303bb/crates/desktop/src/live/updates/tests.rs) | 用同一宿主快照构造仅修订变化的进度分支。逐轮驱动 256 轮，每轮检查自唤醒。第 128 轮按向下键，选中第二台设备。最后一次替换后停止生产，界面保留选择并追到初始修订加 510。空闲时不再自唤醒 |
| 隐藏与恢复 | 隐藏首页，依次递送高 512 个修订的状态、旧状态及异代状态。隐藏时没有进度刷新，恢复只通知一次，保留正确快照 |

2026-12-18 在 Windows 上以上四项通过。另开 GPUI 泄漏检测，设置 20 次迭代，接收任务与窗口回归通过。手动推进异步任务验证了输入机会与尾批处理，未测量持续压力下的系统键盘延迟。

使用 `smoke` 构建执行 `scripts/lifecycle.ps1 -AllowMissingTray`，第 10、30、50 次隐藏恢复的进程句柄分别为 572、573、573，USER 对象均为 27，GDI 对象均为 46。隐藏后配对及收件请求唤醒窗口，仍需用户决定。Explorer 托盘不可用，按脚本记录为 `SKIP`。
