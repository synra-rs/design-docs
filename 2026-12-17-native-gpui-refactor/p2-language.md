# P2 · 桌面语言与插件上下文

[桌面应用](./p2-desktop.md) · [设置](./p2-name.md) · [外观](./p2-theme.md) · [运行诊断](./p2-diagnostics.md) · [插件协议](./p3-plugin-protocol.md)

2026-12-18，Windows x64。实时模式下按 Ctrl+4 进入设置，可在“跟随系统”“简体中文”和“English”之间切换。语言名称使用各自的写法，避免用户切错语言后找不到返回入口。

## 生效规则

| 优先级 | 来源 | 结果 |
| --- | --- | --- |
| 1 | 环境变量 `SYNRA_LOCALE` | 仅接受 `system`、`zh-CN`、`en`。启动覆盖时显示来源，禁用语言选择按钮，不改已保存值。非法值在启动前报错 |
| 2 | 当前资料 SQLite 的 `ui.locale` | 写入成功后才更新宿主及窗口。切换资料互不影响。缺失或无法识别的偏好回退至跟随系统 |
| 3 | 跟随系统 | 进程启动时按系统首选语言顺序匹配 `zh` 和 `en`。中文使用简体，均未匹配时用英语。系统语言变更后重启生效 |

- 本机名称、对端名称、文件名、路径、插件声明和用户输入随原数据展示。语言切换不更改配对关系、权限、已启用状态或插件数据。
- 演示与只读快照使用进程语言，不写入资料。普通无窗口调用方未传入系统语言时默认中文。Android 仍沿用已有显示方式。
- 资料读取完成前的启动画面按进程语言显示。设置写入失败时仍显示原来的有效语言，并提供失败提示。新的主窗沿用现有 GPUI 应用与宿主实例。

## 实现与边界

1. `crates/host/src/live/locale.rs` 区分保存的模式 `Locale` 与实际语言 `Language`。`StartupPreferences` 在恢复插件之前传入系统语言、系统深浅色与启动覆盖。外观和语言共用一次配置读取。修改偏好与退出串行，数据库工作在后台执行。
2. `crates/desktop/src/language.rs` 只更新当前 GPUI 应用的语言。静态标签由 `Language::text` 选择，带参数的两种格式串均由 Rust 编译器校验。各视图使用原有组件和交互。输入框只更新标签，保留输入、撤销栈和焦点。短窗口收紧设置页上下间距，内容超出仍可滚动。
3. 已有插件在下一次调用 `env_locale` 时可读到生效值。新打开的插件通过 `ViewCall::Open` 获得同一语言以及实际深浅色。切换语言不会销毁 Wasm 实例。只在打开时读取上下文的插件要重新打开页面。宿主不会改写插件提交的文字，也没有新增语言变更推送协议。
4. 日志保存结构化事件，显示、检索、复制和导出按选定语言生成，英文检索忽略 ASCII 大小写。导出开始时固定语言与筛选结果。日志里不加入第三方原始错误。部分底层启动、网络和插件错误仍可能显示中文或系统原文。
5. Windows 托盘在有效语言变化时替换菜单，保留图标与快捷键。有新菜单后才撤下旧路由，旧事件 ID 不能执行新操作。未能初始化托盘时继续使用关窗退出路径。

## 复验

在原生仓库的独立 PowerShell 会话运行。生命周期脚本使用固定中文系统语言的临时资料，避免依赖运行机器的设置。独立模板检查使用一次性签名密钥，脚本结束时清除临时工程与密钥。

```powershell
cargo test --locked -p synra-host --all-features --lib locale_tests
cargo test --locked -p synra-desktop --features smoke diagnostics
cargo build --locked -p synra-desktop --features smoke
./scripts/lifecycle.ps1 -AllowMissingTray
$env:SYNRA_LOCALE = 'en'
$env:SYNRA_THEME = 'light'
./scripts/native-template.ps1
```

| 场景 | 验证结果 |
| --- | --- |
| 启动与持久化 | 覆盖模式只读。只读数据库模拟写入失败，界面读取值与插件查询保留旧值。解除覆盖后重启恢复偏好，回到跟随系统后读取新系统值 |
| 英文设置与诊断 | 在设置页通过 Tab 与 Enter 切到英文，860 × 620 检查诊断入口和日志级别。导出测试校验中英文事件、级别与过滤结果 |
| 编辑中切换 | 保留未提交设备名、输入焦点与宿主会话。窗口显示与隐藏循环 50 次后仍可唤醒。真实 Explorer 托盘注册被系统拒绝，未验实体菜单切换 |
| 插件环境 | 实际 Wasm 组件在启用时读取并写入 `en`。重新生成的双语模板在英文浅色环境显示 `desktop · Light · en`，拒绝与授予设备权限两条路径均验证计数和刷新 |
| 其他插件 | 英文宿主下完成 Starter、Hotkey 回环操作和插件同步。它们的自有中文内容仍取决于插件实现 |

截图由脚本写入 `target/lifecycle/settings-en.png`、`target/lifecycle/diagnostics-en.png` 和 `target/render-template/template-paired.png`。最小尺寸仅验设置与诊断，本次未覆盖所有页面的窄窗排版、运行期系统语言通知或所有第三方插件的翻译。
