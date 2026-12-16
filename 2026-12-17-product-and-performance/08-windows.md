# 08 · Windows 测量记录

[验收记录](./06-delivery.md) · [候选预算](./03-performance.md)

2026-12-17，Windows 10 专业版 19045，i7-10750H，12 个逻辑处理器。机器同时承担开发和构建工作。下列数据用于定位开销，不能替代 Android 与 Windows 之间的真机测试。

## 首页启动与后台占用

[首页计时](https://github.com/synra-rs/synra-app/commit/8ce78132531829b3f632f5acf18fd33c73213fb8)记录从创建应用构建器到首次活动读取结束、Vue 更新后下一帧回调到达宿主的时间。插件窗口单独记录通过会话校验的首次就绪信号，重复上报不增加样本。插件的设备列表有可能仍在刷新。两项均不等于屏幕实际呈现时间。

在 App 根目录运行 [Windows 测量脚本](https://github.com/synra-rs/synra-app/commit/882c8bfb076f17453b386565b17e743bf2a1387e)。脚本构建 Release，使用独立标识和空链接配置，不注册托盘和全局快捷键。窗口保持隐藏。初始化状态与发现服务后跳过常规桌面集成、入站服务循环和更新任务。样本描述的是未配对、无插件时的首页基线，完整应用另测。

```powershell
pnpm run build
./scripts/measure-startup.ps1 -Runs 20 -IdleSeconds 600
```

首次创建资料目录单独记录，进程启动到首页信号 2135.4 ms，构建器到首页信号 1023.9 ms。以下 20 次重启复用资料目录与系统缓存。进程计时使用系统时间，构建器计时使用单调时钟。

| 阶段 | 样本 | 最小值 | P50 | P95 | 最大值 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 进程到首页 | 20 | 844.58 | 893.94 | 1176.82 | 1191.42 |
| 构建器到首页 | 20 | 744.44 | 786.32 | 1078.92 | 1095.57 |
| 首页信号到进程退出 | 19 | 310.95 | 320.63 | 330.59 | 330.59 |

单位为 ms，百分位按最近秩。20 次中 4 次进程启动超过候选的 1 秒。最后一次用于空闲测量，不计入退出时间。退出时间包含测量文件写入、退出调度和系统清理。

预热至少 15 秒后每隔约 5 秒读取一次 Windows 进程性能计数器，按父进程关系包含 WebView 子进程。CPU 按整机总算力归一。连续采样之间很快退出的子进程可能漏计。内存为各进程专用工作集之和，1 MB 按 1,000,000 字节计算。峰值为采样峰值。

观察 601.95 秒，共 116 个采样点。平均 CPU 0.039%，专用工作集均值 96.89 MB，采样峰值 105.53 MB。这个配置下两项均低于候选值。需要补测完整桌面程序、配对状态和保持控制会话时的占用。

## 已有进程的唤起通知

[实现与复测](https://github.com/synra-rs/synra-app/commit/d943219a73b27d25dcd661545e73cd2a0f6d4cb9)。调用第二次 `claim`，到主进程调用显示窗口的回调为止。两个实例共用临时目录。20 次请求分散到原先 500 ms 的轮询周期中，不包含启动第二个进程、恢复窗口、获取焦点和首帧。

| 实现 | P50 | P95 | 最大值 |
| --- | ---: | ---: | ---: |
| 原轮询 | 239.04 ms | 463.75 ms | 488.61 ms |
| 文件通知，第一次 | 1.05 ms | 1.39 ms | 1.53 ms |
| 文件通知，复测 | 1.18 ms | 1.54 ms | 1.93 ms |

默认使用专用目录的文件通知。窗口还没创建时留下的请求会在监听就绪后处理。监听初始化失败时使用轮询。复测命令为 `cargo test --locked --no-default-features --manifest-path src-tauri/Cargo.toml launch_request_latency -- --ignored --nocapture`。

## TCP 连接等待

[Core 接收循环](https://github.com/synra-rs/synra-core/commit/ecf38ef39d5df2ee945b49adfcb817998ae6d2ec)使用系统就绪通知。等待期间不持有宿主锁，退出信号会唤醒监听线程。仅在接收出错后等待 50 ms，等待可以被取消。新增测试覆盖排队连接、恢复阻塞读写、超时、多个等待者和先取消后注册。

在 Core 根目录运行 `cargo test --locked -p synra-core --lib listener::incoming::tests::accept_latency -- --ignored --nocapture`。用相同到达时间序列比较旧循环的 50 ms 睡眠与新循环。从本机客户端发起连接到接收端取到连接，每组 20 次，不包含协议握手和业务处理。

| 接收方式 | P50 | P95 | 最大值 |
| --- | ---: | ---: | ---: |
| 50 ms 轮询 | 24.206 ms | 46.720 ms | 49.303 ms |
| 就绪通知 | 0.451 ms | 0.541 ms | 0.584 ms |

## 热键回执

[真实插件包回环](https://github.com/synra-rs/synra-app/commit/b3b9e716a4157d3f11577603b8f2853051c62a20)使用两个独立应用状态、真实 Wasm、两条本机 TCP 连接。调试构建，预热一次后测 100 次，每次间隔至少 120 ms。平台拒绝模拟按键，100 次都收到预期拒绝，未观察到超时或重复读取。测试接收端自行轮询连接，生产监听器的调度不同。

| 从宿主入口起算，原测试工具 | P50 | P95 | P99 |
| --- | ---: | ---: | ---: |
| 发起端入队 | 0.96 ms | 1.42 ms | 1.90 ms |
| 接收端分发 | 16.49 ms | 16.89 ms | 17.07 ms |
| 发起端读到拒绝结果 | 33.91 ms | 35.01 ms | 35.58 ms |

[复测](https://github.com/synra-rs/synra-app/commit/84671233742cefe647b52427aed071a29a93c129)将测试工具的两次 1 ms 定时轮询替换为正式接收循环使用的就绪通知。100 次均为预期拒绝，未观察到超时或重复读取。原测试工具与原正式循环的等待方式不同，因此不能用两组热键数据计算正式版本的性能提升。

| 从宿主入口起算，使用就绪通知 | P50 | P95 | P99 |
| --- | ---: | ---: | ---: |
| 发起端入队 | 0.95 ms | 1.30 ms | 1.37 ms |
| 接收端分发 | 1.89 ms | 2.51 ms | 2.89 ms |
| 发起端读到拒绝结果 | 5.89 ms | 7.33 ms | 8.13 ms |

```powershell
$env:SYNRA_HOTKEY_PACKAGE = (Resolve-Path ../synra-plugin-hotkey/dist).Path
$env:SYNRA_HOTKEY_PROFILE = '1'
cargo test --locked --no-default-features --features hotkey-plugin-tests --manifest-path src-tauri/Cargo.toml official_hotkey --lib -- --nocapture
```

在[热键插件](https://github.com/synra-rs/synra-plugin-hotkey/commit/2c634ced335c0ab14fe8993de9953edc25c936f7)选在线电脑，展开「回执诊断」，点击「开始测量」。只执行原本就准备进行的操作。最后一次结果返回后结束。切换电脑自动结束。每轮记录前 100 次操作，按下提示与成功提示计到页面更新，成功回执计到点击端获取结果，错误、超时和未完成分别计数。不记录按键和设备 ID。
