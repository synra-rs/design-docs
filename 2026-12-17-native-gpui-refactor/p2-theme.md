# P2 · 桌面主题与原生插件外观

[桌面应用](./p2-desktop.md) · [组件与视觉规范](./desktop-components.md) · [运行诊断](./p2-diagnostics.md) · [阶段验收](./verification.md)

2026-12-18，在 Windows x64 使用 GPUI 0.3.0 验证。浅色与深色使用相同控件、尺寸和布局，插件声明语义组件，由宿主决定颜色。

## 用户路径与优先级

- 在实时资料中按 Ctrl+4，在“外观”中选择“跟随系统”“浅色”或“深色”。未保存过偏好的资料延续深色默认值。后台写入成功后切换，写入失败显示错误并保留上次选择。
- 进程环境变量 `SYNRA_THEME` 可设为 `system`、`light` 或 `dark`。启动覆盖优先，设置页显示来源并锁定选择。退出后移除覆盖再启动，会恢复原偏好。非法值在启动前报错。已运行的实例不会因再次启动而变更偏好。
- 本机资料的 SQLite `ui.theme` 仅保存模式。跟随系统时以当前 GPUI 窗口外观确定颜色，系统切换不会重写偏好。初次启动时，如果没有覆盖，加载资料前的等待画面使用默认深色。
- 演示和只读快照可以用环境变量查看外观，均不写资料。Windows 生命周期测试固定以独立资料的默认值起步。

## 实现边界

| 位置 | 职责 |
| --- | --- |
| `crates/ui/src/palette.rs` | 深浅两套语义值，覆盖背景、文字、状态、交互、选区和插画。用对比度测试约束字色与背景组合。 |
| `crates/desktop/src/workspace/appearance.rs` | 保存 GPUI 外观订阅，主窗重建时重新绑定。有效主题变化时更新全局外观并请求窗口重绘，保留页面、设备选择、草稿和宿主。 |
| `crates/host/src/live/theme.rs` | 读取与保存配置，启动覆盖不落盘。写入与退出串行，系统外观只保存在运行态。恢复插件前确定初始值。 |
| `crates/desktop/src/renderer.rs` | 递归渲染使用同一套宿主配色。插件不能传入自定义色值、样式或脚本。 |
| `crates/host/src/live/plugins/` | 打开视图时传递当前深色标志，后续 `dark_mode` 查询返回最新结果。已有视图的原生组件随宿主重绘。没有为仅在打开时读取标志的插件增加主动通知。 |

系统标题栏和托盘图标沿用平台与品牌设计。移动端外观、操作系统高对比度模式、真实外观切换通知、全套读屏与窄窗验收仍须分别记录。

## 复验

以下命令在原生应用目录执行。示例中的环境变量仅用于当前 PowerShell 进程，建议使用独立测试终端。Windows 回环用例使用临时资料与输入记录器。

```powershell
cargo test --locked -p synra-ui --lib
cargo test --locked -p synra-host --all-features --lib -- theme_tests
cargo build --locked -p synra-desktop --features smoke
./scripts/lifecycle.ps1 -AllowMissingTray
$env:SYNRA_THEME = 'system'
$env:SYNRA_SMOKE_DIR = "$PWD/target/theme-system"
./target/debug/synra-desktop.exe --demo 10000
$env:SYNRA_THEME = 'light'
$env:SYNRA_SMOKE_DIR = "$PWD/target/theme-light"
$env:SYNRA_STARTER_PACKAGE = (Resolve-Path ../synra-plugin-starter/dist/starter.synra).Path
$env:SYNRA_HOTKEY_PACKAGE = (Resolve-Path ../synra-plugin-hotkey/dist/hotkey.synra).Path
./target/debug/synra-desktop.exe --smoke-pair
```

| 场景 | 结果 |
| --- | --- |
| 共享控件 | 对比度测试覆盖正文、辅助文字、警告、错误、状态和主按钮，选定文字组合阈值为 4.5。输入焦点边框与输入背景阈值为 3。 |
| 宿主与插件 | 重启恢复浅色和系统模式。覆盖下拒绝写入。只读数据库写入失败后保持原外观，恢复写入后其他配置保留。插件宿主查询跟随系统变化。 |
| 生命周期 | 在名称编辑过程中切换外观，核对背景像素、草稿、焦点和宿主代次。直接向外观处理函数输入深浅模式，没有更改操作系统设置。真实托盘仍因 Explorer 拒绝访问跳过。 |
| 设备列表 | 1 万条演示数据，中文检索后分别模拟深浅切换。两次重绘后匹配数量和选中 ID 一致。继续执行清空、键盘导航和插件预览回归。 |
| 双宿主 | 浅色模式运行 Starter 与 Hotkey，包括输入、回执、超时和布局保存。深色模式用 `SYNRA_ROUNDTRIP_WASM` 指向 `fixtures/roundtrip/dist/plugin.wasm`，清除两个独立包变量后运行相同配对命令，覆盖文件授权、页面关闭重开和解除配对。 |
| Windows 预览包 | 本地未签名 Release 通过隔离安装、演示窗口启动、占用保护、更新及卸载。安装包 SHA-256 为 `3760091C7F197EA39BF5CFBCA548DD63CAC1C5F9AA2E2FF62ACE67C9B555B1A7`。 |

截图由测试生成，保存在 `target/lifecycle/settings-light.png`、`target/lifecycle/settings-dark.png`、`target/theme-system/search-light.png`、`target/theme-light/starter-result.png` 和 `target/theme-light/hotkey-board.png` 等位置。
