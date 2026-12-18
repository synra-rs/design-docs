# G4 · 独立插件窗口验证

[原生渲染器](./desktop-plugin-renderer.md) · [首页收藏](./p2-home.md) · [已安装列表](./p2-installed.md) · [窗口回归](./gpui-regression.md)

2026-12-18，Windows，GPUI 0.3.0。[原生应用提交](https://github.com/synra-rs/synra/commit/a1b9cea5be70c24ddfedc0f778783c4c3bf673cd)。使用两份临时资料、回环网络和隐藏的 GPUI 窗口。旧版主窗内嵌页面的记录保留为历史结果。

## 拆分后的职责

| 归属 | 持有的状态 | 释放或更新时机 |
| --- | --- | --- |
| [主窗](https://github.com/synra-rs/synra/blob/a1b9cea5be70c24ddfedc0f778783c4c3bf673cd/crates/desktop/src/workspace/plugins/surface.rs) | 当前选择、管理命令、等待打开的任务 | 离开当前详情会撤回未完成的请求。收到首份页面时复核选择、插件修订与有效会话 |
| [应用级登记](https://github.com/synra-rs/synra/blob/a1b9cea5be70c24ddfedc0f778783c4c3bf673cd/crates/desktop/src/guest/registry.rs) | 宿主代次、插件 ID、修订和窗口句柄的弱引用 | 同一代次和 ID 只预留一次。重复请求复用已有窗口。打开失败释放预留，真实关闭按窗口 ID 清理，旧通知不会删除替代窗口 |
| [插件窗](https://github.com/synra-rs/synra/blob/a1b9cea5be70c24ddfedc0f778783c4c3bf673cd/crates/desktop/src/guest.rs) | 独立的控件、页面会话、草稿、确认与订阅 | 绑定失效、宿主换代或订阅结束时撤掉页面并关闭窗口。关窗不停止获准的后台事件 |
| [宿主](https://github.com/synra-rs/synra/blob/a1b9cea5be70c24ddfedc0f778783c4c3bf673cd/crates/host/src/live/plugins/views/mod.rs) | 插件实例、权限、交互凭据及前台控制 | 失焦暂停交互，恢复须重新读取。撤权立即使旧页面和待确认操作失效 |

主窗和插件窗共享一个运行中的宿主。插件窗接收快照时只追踪自身绑定、设备与待确认操作，设备变化只在确认界面触发相应重绘。插件内容仍由自身的页面订阅驱动。配对提示、接收提醒和更新调度留在主窗。首页、窗口校验和更新任务共用按 ID 二分查找的目录接口。

普通失焦会遮住内容、撤销旧控件、清空草稿与确认。系统选取文件是一个特例。打开选取框前宿主已消费单次交互并停止前台输入。选好文件仍须在窗口内确认目标和文件。关闭、撤权、过期或目标失效后不能发送。Esc 优先取消确认，再关闭插件窗。

## 本轮复测

| 范围 | 观测 |
| --- | --- |
| [GPUI 定向测试](https://github.com/synra-rs/synra/blob/a1b9cea5be70c24ddfedc0f778783c4c3bf673cd/crates/desktop/src/live/surface_tests.rs) | 8 项通过，含登记隔离、无页面插件、首帧前取消、重复点击、直接移除窗口、设置和宿主生命周期。模拟平台窗口直接移除后，即使仍有旧登记引用也能再次预留 |
| [往返组件](https://github.com/synra-rs/synra/blob/a1b9cea5be70c24ddfedc0f778783c4c3bf673cd/crates/desktop/src/smoke/plugins/surface.rs) | 首页与详情都打开独立窗口。点击后计数为 1，重复打开窗口 ID 不变。切换主窗可见状态不重置计数。暂停后树清空，恢复后计数仍为 1，旧按钮失效。Esc 后旧句柄不可读，再开计数为 0 |
| 文件和同步 | 宿主另跑 3 个文件定向用例。回环实窗验证取消、旧确认失效、发送后逐字节比对、缺包重试和只收包不安装。解除配对后目标从页面消失 |
| Starter | 组合输入、拒绝非法粘贴、旧提交失效、切换设备、收到对端答复与无应答超时恢复 |
| Hotkey | 选择目标、编辑布局、执行后收到回执。模拟接收端只记录一次按键。主窗撤权后，卸载前验证插件窗口登记消失且旧句柄不可读 |

## 在原生应用仓库复现

准备好匹配当前 SDK 的组件和两个独立仓库的本地包。缺少往返组件时运行 `./scripts/roundtrip.ps1 -GuestOnly`。在新的 PowerShell 会话执行，省略 Starter 或 Hotkey 环境变量会跳过相应样例。

```powershell
$env:SYNRA_ROUNDTRIP_WASM = (Resolve-Path fixtures/roundtrip/dist/plugin.wasm).Path
cargo test --frozen -p synra-desktop --features smoke -- live::surface_tests live::settings_tests host_slot::tests guest::registry --include-ignored --test-threads=1
cargo test --frozen -p synra-host -- roundtrip::files::views --ignored --test-threads=1

$env:SYNRA_STARTER_PACKAGE = (Resolve-Path ../synra-plugin-starter/dist/starter.synra).Path
$env:SYNRA_HOTKEY_PACKAGE = (Resolve-Path ../synra-plugin-hotkey/dist/hotkey.synra).Path
$env:SYNRA_SMOKE_DIR = "$PWD\target\guest-windows"
cargo run --frozen -p synra-desktop --features smoke -- --smoke-pair
```

对照截图 `view-detail.png`、`view-clicked.png`、`view-file.png`、`view-closed.png` 和 `hotkey-board.png`。隐藏窗口先等待布局就绪，键盘与截图跟随当前插件窗，关闭后切回主窗。

后续复测在同一流程中加入[插件停用、设备离线和改名](./p3b-sync-verification.md#桌面端何时取消确认)。确认失效时释放对应计划或文件选择，不能通过恢复原状态继续发送。

## Hotkey 窗口分段计时

2026-12-19，[计时代码](https://github.com/synra-rs/synra/blob/d4ee5a9ef11d422fb302bc96bcba504b07e4f123/crates/desktop/src/guest/timing.rs)只编入 `smoke` 构建。按上文双宿主命令提供 Hotkey 0.1.1 即可复现。每次预留插件窗时创建独立计时记录，不保留窗口和控件。日志中的时间单位为微秒。

| 同一进程内的操作 | 页面已校验 | 窗口已创建 | 首次有效绘制 | 选择电脑的按钮响应 |
| --- | ---: | ---: | ---: | ---: |
| 启用后首次打开 | 6.551 ms | 24.417 ms | 104.233 ms | 0.888 ms |
| 关闭后重新打开 | 10.018 ms | 25.724 ms | 102.377 ms | 0.906 ms |

前三列是从预留窗口算起的累计耗时。首个有效绘制要求窗口处于活动状态、会话仍然有效、已经有校验后的树，并执行非空内容区的 GPUI 绘制回调。占位页、错误信息、等待确认页和失焦遮罩不计入。最后一列单独计算，从前台提交按钮到收到页面更新，不含测试驱动的 Tab 遍历或后续绘制。只有测试确认页面出现预期设备才输出数据。

[Hotkey 流程](https://github.com/synra-rs/synra/blob/d4ee5a9ef11d422fb302bc96bcba504b07e4f123/crates/desktop/src/smoke/plugins/hotkey.rs)核对重开时切换了窗口 ID。两次选择设备后按键记录均为空。随后明确请求一次复制，模拟接收方只记录一次。Windows 隐藏调试窗口，插件已启用，首开和重开各一次。未测冷安装、屏幕呈现、真实按键或 Release P95。不能据此判断达标。

## 未覆盖

- 隐藏实窗通过测试触发激活和失焦回调，不会抢占真实桌面焦点。仍需验证系统前置、最小化恢复、多屏、真实输入法和多个不同插件窗同时操作。
- 首轮文件选取注入临时路径，后续已测[Windows 系统文件对话框](./p3b-file-verification.md)。主窗可见状态通过回调切换，托盘与插件窗同时使用另验。
- 首轮没有重建独立 CLI 模板。后续已补[按钮焦点、同版本重装与双插件 50 次开关窗](./g4-focus-lifetime.md)，仅在 GPUI 测试平台循环。首帧、交互延迟和系统资源回收仍按 [G4 清单](./desktop-plugin-renderer.md)验收。
