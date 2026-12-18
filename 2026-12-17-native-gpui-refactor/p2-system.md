# P2 · Windows 系统入口与登录启动

[桌面设置](./p2-desktop.md) · [平台集成](./desktop-platform.md) · [安装与卸载](./p7-cutover.md) · [验收表](./verification.md)

## 使用范围

Windows 实时模式按 Ctrl+4，打开“系统入口”。Tab 和 Enter 可以完成操作，Esc 返回设置。界面随桌面切换中英文。演示和快照窗口不提供系统注册入口。

- 登录启动属于当前 Windows 用户，多个 Synra 资料共用。安装默认不注册，必须由用户在设置页主动操作。启动命令只包含当前可执行文件的带引号绝对路径，打开默认资料。临时参数、配对数据、插件包路径和调试开关不进入启动命令。
- 托盘和 Ctrl+Shift+Space 仅在进程运行时注册。快捷键失败不影响通信，释放占用后可重试。已注册时重复请求不会重复创建管理器。托盘恢复成功才允许关窗留在后台，失败时显示关窗退出提示。
- [文件接收提醒](./p2-receipts.md)按资料管理，投递依赖托盘。关闭提醒不改变审批行为。
- 系统入口由桌面宿主管理。Core、插件 SDK 和插件权限清单无需增加系统注册接口。插件不能代用户更改启动项。

## 如何判断状态

桌面适配器读取当前用户 `Software\Microsoft\Windows\CurrentVersion\Run` 的 64 位视图，值名为 `Synra.Native.Desktop`。依照 [Microsoft 的 Run 说明](https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys)，实现按含引号最多 260 个 UTF-16 代码单元检查命令长度。

| 观察结果 | 界面和可执行操作 |
| --- | --- |
| 没有此项 | 显示未注册，可注册 |
| `REG_SZ` 和当前命令的字节完全一致 | 显示已注册，可移除 |
| 同名值指向旧目录、带启动参数、类型或内容不同 | 显示冲突，保留原值。先核对旧安装，再从原安装移除 |
| 无权读取或程序路径不支持 | 显示错误和处理建议，隐藏变更按钮 |
| 写入失败或回读不符合目标 | 显示最新读数和未确认提示，允许刷新 |

进入页面或手动刷新时查询。GPUI 后台任务串行执行同一工作区的请求，离开子页仍保留在途任务。写入前重新读取并核对，完成后独立回读。多进程同时改动仍存在读写间隙，回读只能确认读取瞬间的状态。

注册成功也可能被 Windows 禁用。页面提供[启动应用设置](https://learn.microsoft.com/en-us/windows/apps/develop/launch/launch-settings)入口 `ms-settings:startupapps`，由用户核对系统许可。应用不写 Windows 内部的禁用标记。

## 安装包如何处理

卸载器通过 [RegGetValueW](https://learn.microsoft.com/en-us/windows/win32/api/winreg/nf-winreg-reggetvaluew) 读取同一视图，不扩展环境变量。核对类型、带引号的安装路径和含结尾零的字节数后，只删除本次安装的值。保留同名异值，不清空 Run 键。权限错误会提示重试。

源码索引见[桌面注册适配器](https://github.com/synra-rs/synra/blob/36947b2e5912c822f4352384725c0ccbe557ddd2/crates/desktop/src/resident/login.rs)、[GPUI 请求管理](https://github.com/synra-rs/synra/blob/36947b2e5912c822f4352384725c0ccbe557ddd2/crates/desktop/src/workspace/system.rs)和[卸载判断](https://github.com/synra-rs/synra/blob/36947b2e5912c822f4352384725c0ccbe557ddd2/packaging/windows/login.nsh)。

## 2026-12-18 Windows x64 复测

从原生应用仓库运行，打包依赖见[预览包说明](https://github.com/synra-rs/synra/blob/36947b2e5912c822f4352384725c0ccbe557ddd2/packaging/windows/README.md)。

```powershell
cargo test --locked -p synra-desktop --features smoke resident::login -- --nocapture --test-threads=1
cargo build --locked -p synra-desktop --features smoke
./scripts/lifecycle.ps1 -AllowMissingTray
./scripts/windows-package.ps1 -TestInstall
```

| 检查 | 本次结果 |
| --- | --- |
| 适配器 | 5 项测试通过。内存测试覆盖中文、空格、路径变化、不同类型与参数、写入被拒和写入后状态未变。随机 HKCU 测试子键创建被拒，验证了拒绝和空读数，真实写入成功分支跳过 |
| GPUI 页面 | 内存启动项通过键盘注册、退出、重新进入、回读和移除。截图保存在 `target/lifecycle/system-en.png` |
| 快捷键与托盘 | Windows 快捷键冲突时重试失败，释放测试占用后注册成功，重复注册保持成功。Explorer 返回错误码 5，真实托盘跳过 |
| 窗口生命周期 | 第 10、30、50 次隐藏恢复均为 779 个进程句柄、44 个 USER 对象、68 个 GDI 对象。无托盘关窗时仍等待宿主停止 |
| 隔离安装 | 安装、启动演示、拒绝覆盖他人目录、文件占用、更新和卸载均通过。测试卸载器执行同一归属判断，覆盖正确值、错误类型、多余字节、同长度异名程序和额外参数。没有访问真实 Run 键 |

## 仍需在可还原的 Windows 环境验收

1. 用标准用户安装并确认默认未注册，主动注册后注销再登录，核对只打开默认资料。通过系统设置禁用，复核页面仍只承诺已注册。
2. 核对写入受限、同名项变更、移动路径和升级后的行为。分别卸载匹配与不匹配的安装，检查其他启动项和用户资料完整。
3. 在有 Explorer 托盘权限的桌面运行不带 `-AllowMissingTray` 的脚本。实际按下唤醒快捷键，检查托盘菜单、语言切换、Explorer 重启、重试及退出后的快捷键释放。
