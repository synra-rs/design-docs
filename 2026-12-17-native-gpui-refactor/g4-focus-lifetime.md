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
