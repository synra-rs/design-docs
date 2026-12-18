# P2 · 文件接收提醒

[系统入口](./p2-system.md) · [设置页](./desktop-pages.md) · [桌面平台](./desktop-platform.md) · [验收表](./verification.md)

Windows 实时模式按 Ctrl+4 → 系统入口 → 文件接收提醒。默认开启，按当前资料保存。通知只说明文件已保存，用户可在首页查看接收记录。通知不含文件名、路径、设备名和插件数据，不自动打开内容。

## 什么时候提醒

| 事件 | 窗口与通知 |
| --- | --- |
| 配对或附件请求等待确认 | 隐藏时唤醒主窗，保留原有确认和超时规则。静音期间也生效 |
| 普通文件通过校验并成功保存 | 启用提醒且托盘可用时提交一次系统提醒，保持主窗原有可见性 |
| 传输中、拒绝、取消、过期、校验或[保存失败](./p3a-file-verification.md#保存和回执顺序) | 不提交完成提醒，首页保留任务状态 |
| 接收到同步的插件包 | 保留插件包审核流程，不发普通文件提醒 |
| 重启、返回页面、恢复托盘或重新启用 | 不补发历史提醒 |

## 职责和并发

1. [宿主偏好](https://github.com/synra-rs/synra/blob/647bbb0ea2aee0f3638ab719f9bbcfe40c4117df/crates/host/src/live/transfers/alerts.rs)与主题、语言共享启动时的一次配置读取。`transfers.notifyOnReceive` 缺省为真。桌面后台任务发起写入，写入成功后宿主才发布新值。失败时保留旧值，设置页允许重试。插件没有变更此项的宿主接口。
2. [接收记录](https://github.com/synra-rs/synra/blob/647bbb0ea2aee0f3638ab719f9bbcfe40c4117df/crates/host/src/live/transfers/desk.rs)在同一把锁下更新任务终态和最近一次可提醒的本地请求编号。普通文件只有在验证并移入收件目录后才生成标记。静音清除标记，静音期间的任务只进入接收记录。
3. [GPUI 工作区](https://github.com/synra-rs/synra/blob/647bbb0ea2aee0f3638ab719f9bbcfe40c4117df/crates/desktop/src/workspace/receipts.rs)使用首份快照作为基线。同一宿主代次中，较新快照的标记变化才触发处理。慢订阅者可跳过中间进度，不需要遍历历史。最多一个后台投递任务，密集完成的文件可能共用一次提醒。首页逐项保留最近 32 条结束记录。
4. [Windows 适配器](https://github.com/synra-rs/synra/blob/647bbb0ea2aee0f3638ab719f9bbcfe40c4117df/crates/desktop/src/resident/receipts.rs)复用已有托盘图标，安装路径和资料目录共同确定 GUID。注册、可用性探测和提醒均使用同一标识。按 [NOTIFYICONDATAW 说明](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/ns-shellapi-notifyicondataw)设置 `NIF_GUID`、`NIF_INFO` 和 `NIIF_RESPECT_QUIET_TIME`，通过 [Shell_NotifyIconW](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shell_notifyiconw) 提交。系统可能抑制弹窗。无托盘时页面提示等待托盘，提交失败时提示上次提醒失败，均不影响文件保存。

## 2026-12-18 Windows x64 复测

从原生应用根目录串行执行。插件包回环依赖 `fixtures/roundtrip` 的 Wasm 测试产物。

```powershell
cargo test --locked -p synra-host --all-features live::tests::transfers -- --test-threads=1
cargo test --locked -p synra-desktop --features smoke resident::receipts
cargo build --locked -p synra-desktop --features smoke
./scripts/lifecycle.ps1 -AllowMissingTray
```

- 双宿主回环覆盖拒绝、损坏块、零字节文件、静音保存、再次开启、不补发、连续接收和跨资料重启。只读数据库写入失败时，下一次真实接收仍按旧偏好产生标记，恢复写权限后可重试。另在插件同步联调中核对包接收不产生普通文件标记。
- 设置页通过键盘关闭再打开提醒。主窗隐藏时，配对和附件请求仍然唤醒审批。两次回环接收分别产生零次、一次模拟投递，保存后主窗仍然隐藏。测试只构造 Windows 消息，不弹真实通知。
- 在 `target/lifecycle` 检查英文 `system-en.png` 和中文 `system-alerts.png`。第 10、30、50 次隐藏恢复均为 783 个进程句柄、45 个 USER 对象和 68 个 GDI 对象。
- 当前环境无法确认 Explorer 托盘，脚本明确跳过。待在交互式 Windows 桌面运行不带 `-AllowMissingTray` 的脚本，再用正常构建手动接收文件，核对系统静音、同时打开两个资料、托盘重建、提醒内容和窗口焦点。其他平台的系统通知另行验收。
