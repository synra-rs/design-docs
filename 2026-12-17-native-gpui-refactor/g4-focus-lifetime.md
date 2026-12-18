# G4 · 插件按钮焦点与窗口回收

[渲染器](./desktop-plugin-renderer.md) · [独立插件窗](./g4-plugin-windows.md) · [输入框与页面撤权](./p4-page-lifetime.md)

2026-12-18，Windows，GPUI 0.3.0。对应 [G4 首组用例](./desktop-plugin-renderer.md#5-第一组必须通过的渲染测试)。测试分别使用可控的 GPUI 事件、两个真实 Wasm 实例，以及隐藏的 Windows 回环窗口。以下均为功能验证。

## 焦点和一次按键的有效期

普通按钮在同一个插件窗内按节点 ID 取回焦点句柄。只要仍然启用且绑定不变，改变文案、插入其他节点、从列移到网格都保留焦点。节点消失、改绑、禁用或被替换成文字时撤掉原句柄。原控件处于焦点时，窗口把焦点放回根节点，用户再按 Tab 选择目标。

[控件状态](https://github.com/synra-rs/synra/blob/346698e49397178b6b17c8cb535a1732bef1d06c/crates/desktop/src/renderer/action.rs)存储在 GPUI 所属视图下，用独立的元素 ID 区分相邻发布。页面未更新的普通重绘允许一次按下和松开正常配对。同一节点发布新页面后，旧的按下不能与新页面的松开配对。提交最终仍须通过宿主对当前发布凭据的核验。

异步读取期间保留原按钮的焦点，但移除点击监听并跳过 Tab 停靠点。此时移动焦点，读取结束不会自动抢回。文件选择和编辑框提交仍需单独确认目标或提交内容，不能把前一个操作延续到新确认页。

## 验证结果

| 条目 | 方法和证据 |
| --- | --- |
| 1 · 单次触发 | [按键测试](https://github.com/synra-rs/synra/blob/346698e49397178b6b17c8cb535a1732bef1d06c/crates/desktop/src/renderer/action/tests.rs)在等待期间再次按 Enter，调用记录仍只有一个节点。隐藏实窗记录操作前的焦点句柄，真实 Wasm 计数器从 0 变为 1，截图后原句柄仍聚焦 |
| 2 · 重排与替换 | 相同节点换文案、插入按钮并移到网格后，下一次 Enter 仍命中原 ID。换绑、禁用、替换为文字后弱焦点句柄失效，重放松开事件不增加调用。另测按下、发布完全相同的树、松开，未产生点击 |
| 3 · 合并刷新 | [刷新测试](https://github.com/synra-rs/synra/blob/939fe3592fb573ae226c17555857f783b8ccae8f/crates/desktop/src/live/surface_tests/updates.rs)在桌面接收结果前暂停，期间真实交互令计数变为 1，连续三次刷新提示保持在途读取数为 1。放行后读取总数为 2，旧结果不能覆盖新计数。再阻塞一次并撤权，第 3 份结果没有交付。测试消除计时等待，产品仍按 100 ms 合并提示 |
| 4 · 同版本重装 | [宿主测试](https://github.com/synra-rs/synra/blob/939fe3592fb573ae226c17555857f783b8ccae8f/crates/host/src/live/tests/plugins/roundtrip/views.rs)发起读取后撤权，卸载并从同一包重新安装。先确认新安装默认未授权、未启用。再次授权打开后，旧读取、旧点击和旧订阅无效。最后释放旧页面，新页面按钮仍可使用 |
| 5 · 多窗与释放 | [窗口测试](https://github.com/synra-rs/synra/blob/939fe3592fb573ae226c17555857f783b8ccae8f/crates/desktop/src/live/surface_tests/lifecycle.rs)在同一临时宿主安装两个 ID 的同一 Wasm 组件，保留第二窗，第一窗循环 50 次。交替通过页面关闭和 GPUI 直接移除。每轮都核对主窗与第二窗仍存在、旧根实体和焦点弱句柄释放、登记只剩第二窗、第二窗按钮凭据仍有效。订阅数相对初始值依次为 +2、+1，关闭最后一个插件窗后回到初始值 |

## 长页面键盘导航

2026-12-19，[桌面修复](https://github.com/synra-rs/synra/commit/7a5aac8571a106ef790e03f9ec141958cb004622)。用四组输入框和提交按钮复现了两个问题。内容区只有 140 个逻辑像素高时，Tab 已聚焦第三个输入框，滚动偏移仍为 0。把测试容器换成独立插件窗使用的纵向弹性布局后，连手动滚动都无法到达页尾。原因是内容根节点被压到一屏高，超出部分被裁掉。

- 内容树保留自然高度，外层滚动，标题和关闭按钮固定。每个插件窗口独立保存滚动位置。
- [焦点定位](https://github.com/synra-rs/synra/blob/7a5aac8571a106ef790e03f9ec141958cb004622/crates/desktop/src/renderer/viewport.rs)仅在焦点切换时读取目标实际边界。已经完整可见就不移动。滚动前复核焦点和原偏移，避免干扰刚发生的手动滚动。
- 普通按钮保持原有的绑定规则。文件选择还核对接收设备，提交按钮还核对输入框标签和长度上限。更换控件类型或绑定时释放焦点。刷新前按下的 Enter 不能触发新发布中的操作。

启用 GPUI 泄漏检测，单次调度运行 8 项定向测试通过。新增[网格与接收方切换](https://github.com/synra-rs/synra/blob/7a5aac8571a106ef790e03f9ec141958cb004622/crates/desktop/src/renderer/action/tests/navigation.rs)和[表单测试](https://github.com/synra-rs/synra/blob/7a5aac8571a106ef790e03f9ec141958cb004622/crates/desktop/src/renderer/editors/tests/keyboard.rs)覆盖 360 × 140 内容区。16 个网格按钮从第一行遍历到最后一行，再反向回到顶部。跨输入框与提交按钮移动焦点后，手动滚回顶部并刷新，滚动位置保持不变。文件按钮指向另一台设备后，焦点回到根节点。

```powershell
$env:ITERATIONS = 1
cargo test --frozen -p synra-desktop --features smoke,gpui/leak-detection -- renderer::action:: renderer::editors::tests::keyboard renderer::editors::tests::scrolling --test-threads=1
```

这里的尺寸是测试平台的内容区。Windows 实窗回环使用 1040 × 720，真实输入法与多屏仍需另验。

## 主窗口设置与插件审核

2026-12-19，主窗口与插件窗共用[滚动定位](https://github.com/synra-rs/synra/blob/fb9f40cf0a10b598eded781c3e448fe22ce61732/crates/desktop/src/viewport.rs)。设置、系统入口、插件更新、发布者密钥和插件授权页按行定位，尽量让按钮与说明同时可见。键盘经过权限项时只移动焦点。换包、从安装审核进入授权或切换设置子页时重新定位，避免从上一份内容的页尾开始阅读。

- 在设置页和插件管理页用 Page Down、Page Up 翻阅，Home、End 到达首尾。输入框、已安装插件列表和运行诊断各自处理键盘输入。配对、设备操作与事件详情的确认逻辑保持独立。
- [设置回归](https://github.com/synra-rs/synra/blob/fb9f40cf0a10b598eded781c3e448fe22ce61732/crates/desktop/src/workspace/gpui_regression/accessibility.rs)将 GPUI 测试窗口缩至 860 × 620。从页首用 Tab 到达选择程序按钮，再用 Shift+Tab 回到发布者密钥。对比控件边界和视口，检查手动滚动后重绘不抢位置。
- [插件包回归](https://github.com/synra-rs/synra/blob/fb9f40cf0a10b598eded781c3e448fe22ce61732/crates/desktop/src/live/surface_tests/packages/keyboard.rs)用隔离宿主加载声明十项能力的测试包。翻到末尾时未安装，显式执行测试安装后从顶部开始，Tab 使末项完整可见，授权草稿仍为空。

Windows 下列 11 项定向测试通过。未模拟真实读屏器或多屏缩放。

```powershell
$env:ITERATIONS = 1
cargo test --frozen -p synra-desktop --features smoke,gpui/leak-detection -- gpui_regression::accessibility surface_tests::packages renderer::action::tests::navigation renderer::editors::tests::keyboard --test-threads=1
```

## 复测与范围

在原生仓库的 PowerShell 7 中运行。需要已缓存桌面和宿主依赖。已有与当前 SDK 匹配的测试组件时，可省略第一条命令。

```powershell
./scripts/roundtrip.ps1 -GuestOnly
./scripts/windows-plugin-tests.ps1
```

[定向检查脚本](https://github.com/synra-rs/synra/blob/5545b7cb2c1b40df5cf0598256900bb205c77e0a/scripts/windows-plugin-tests.ps1)启用 GPUI 泄漏检测并将调度器迭代数设为 1，避免将内部 50 次循环再乘以全局迭代数，退出时恢复原环境。本机运行桌面 11 项、宿主 5 项通过。桌面用例包含故意持有实体的负对照，确认检测器确实能识别遗漏释放。脚本要求关键用例输出成功，筛选为空会报错。

[Windows 工作流](https://github.com/synra-rs/synra/blob/5545b7cb2c1b40df5cf0598256900bb205c77e0a/.github/workflows/windows.yml)在匹配路径的 PR 和手动运行中先构建测试组件，再执行同一脚本。本次仅在本地执行脚本，未手动触发远端打包。

实窗路径按[双宿主命令](./g4-plugin-windows.md#在原生应用仓库复现)运行，重点检查 `view-clicked.png` 中的计数和按钮焦点。Starter 验证输入法组合和草稿，Hotkey 仅向模拟接收端提交。

50 次循环使用 GPUI 测试窗口。除启用泄漏检测的专项运行外，还在普通构建下核对了显式弱引用、订阅数和窗口列表。仍需单独测可见桌面的系统焦点、多屏、原生句柄数量及进程内存，也未在本轮强制打断底层 Wasm 调用。
