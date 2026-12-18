# Windows 外部插件包入口 · 2026-12-18

[系统集成](./desktop-platform.md) · [P7](./p7-cutover.md) · [验收表](./verification.md)

## 入口与决策

在 `synra-native` 中运行。向默认资料打开包时可省略 `--profile <目录>`。

```powershell
cargo run --locked -p synra-desktop -- --profile D:\SynraProfiles\test "D:\插件包\示例 插件.synra"
```

- 首次启动时，`source.rs` 先解析参数，待处理路径随 `HostSlot` 保留到主窗创建。再次启动同一资料时，第二个进程不启动 Host，交接完成就退出。普通唤醒仍只使用事件。
- 实时主窗接收单文件拖放。多个文件或无效路径显示可关闭的错误。演示和快照模式无此入口。普通文件不会被发送到其他设备。
- 主窗先显示文件名与目录。忽略不会读取包。用户选择“查看并审核”后才进入插件管理页，走既有的异步审核、安装确认、授权和启用流程。申请配对、等待已有安装决策或正在选择文件时，不允许新请求替换当前决策。
- 受理回执只确认进入待处理流程。进程崩溃或关闭后不重放。若未收到回执，用户可在插件页手动导入。

## 约束与资源使用

| 位置 | 行为 |
| --- | --- |
| `opening.rs` | 本机盘符绝对路径，UTF-8 最多 8192 字节。拒绝显式 UNC、设备名、备用数据流、双向文本控制字符等。只做语法检查，不能据此证明底层卷在本机或路径没有经过重解析点。 |
| `resident/instance/pipe.rs` | 资料锁持有者创建本机命名管道，初版为 v1，[加入分享链接](./p7-share.md)后改为 v2，限制当前用户，禁用远程连接。两端核对账户与登录会话。接收端按长度读取，JSON 上限 20 KiB，复验 ID、时间和路径。成功或拒绝都返回状态与请求 ID。 |
| `resident/instance.rs` | 复用等待 Windows 事件的线程，空闲时无需周期轮询。客户端交接期限 3 秒，服务端单次读帧预算 250 毫秒。未收到完整帧不受理。日志不打印请求路径。 |
| `screen/opening.rs` | 显示唤醒可合并。打开请求按路径合并，队列上限 4，满时拒绝新项。每项自创建起保留 120 秒，只有队首持有一个定时任务。点击时复核队首 ID 和期限。过时点击不能操作下一项。 |

## 复测与证据

```powershell
cargo fmt -p synra-desktop --check
cargo clippy --locked -p synra-desktop --all-features --all-targets -- -D warnings
cargo test --locked -p synra-desktop --features smoke -- --test-threads=1
cargo build --locked -p synra-desktop --features smoke
.\scripts\lifecycle.ps1 -AllowMissingTray
```

Windows 调试构建、GPUI 0.3.0、临时回环资料。14 项测试通过，包括无效路径、过期点击、队列满时返回拒绝和建窗前交接。`cargo check --locked -p synra-desktop` 也通过。全量 `cargo fmt --all --check` 扩展到相邻 Core 工作区时发现已有格式差异，未批量改写。

1. 冷启动样例在建窗前注入不存在的路径。窗口可忽略请求，未进入审核。启动参数解析另有独立测试。
2. 两个真实子进程先后传入同一个带空格和中文的包。主窗只保留一项，旧按钮无效。确认后看到测试 Wasm 包的清单。通过 GPUI `FileDropEvent` 派发多文件和单文件事件，验证当前审核未被替换。放弃后无安装项，宿主代次保持不变。
3. 一次复测第 50 轮句柄、USER、GDI 从 551 / 18 / 39 升到 553 / 25 / 46，触发原阈值。随后连续三轮完整测试及最终复测在第 10、30、50 次均为 551 / 18 / 39。保留原阈值，单次波动原因待查。
4. Explorer 返回错误码 5，真实托盘跳过。系统文件关联、资源管理器双击与手工拖放、跨账户负例、其他操作系统均未在本项签收。`synra://share` 的分流与复测见[分享链接记录](./p7-share.md)。
