# P4 · Starter 双端诊断与原生页面

[重构总览](./README.md) · [P4 计划](./p4-hotkey.md) · [CLI 模板](./p4-template-verification.md)

2026-12-18，Windows x86_64。本轮验证独立 [Starter](https://github.com/synra-rs/synra-plugin-starter/commit/d70c60b7362115041661a1ff5f2e623bb2dccf66) 在 [Synra 原生宿主](https://github.com/synra-rs/synra/commit/0bc525550914fcec83a5f911f3c0ccb0b7a5801a) 中的运行情况。SDK 与 CLI 同用 [Core bc5c46b](https://github.com/synra-rs/synra-core/commit/bc5c46b87a19c4d15e763906828cc159efff4100)。限本机双资料回环，P4 尚未签收。

## 分工与实现

宿主维护设备列表、配对、运行授权、消息投递、页面生命期和 GPUI 控件。Starter 自行决定显示哪些电脑、如何选择、发什么请求、如何匹配业务回执。生产代码没有 Starter 路由。测试只在宿主测试模块和桌面 `smoke` 功能中读取外部插件包。

- 插件移除了 Vue、JavaScript、主题依赖和 UI 归档。`runtime.view.entry` 为 `starter`。WIT 的页面、生命周期、动作入口共用一个有状态 Wasm 实例。清单列举动作，激活时无需调用动态注册。
- `src/view/devices.rs` 每页最多六台电脑。只允许手动选择在线电脑。按钮显示设备 ID 尾部八位，业务传递完整 UUID。刷新不会按列表位置替换目标。失去目标后清空选择和结果。
- `src/view/render.rs` 生成共享控件树。入口含本机诊断和设备选择，选中后展示目标、回执与操作。链接和剪贴板分两组。宿主标题与关闭、刷新控件始终位于客体树外。
- `src/actions/tickets.rs` 每个实例最多保留 32 笔请求。满额后淘汰最早的后台请求。页面请求用 `view/<页面>/<修订>`，后台调用者必须生成独立请求 ID。表项同时验证来源设备、插件身份与待处理 ID。只接受首条有效响应，结果只能消费一次。
- 页面同时等待一笔请求。停止等待、更换电脑、离开页面或撤权会让原结果失效。停止等待无法撤回已发出的消息。对端回执和可选设备变更事件会唤醒可见页面，控件树通过授权后的新快照更新。

## 逐项验证

下表每个跨设备动作均经过真实组件、TCP 回环和接收端后台入口。两端启用 `device:send:*` 及 `event:subscribe:_plugin.@synra-plugin/starter.*`。测试只授予设备与事件权限，系统权限全部关闭。

| 功能 | 额外权限或条件 | Windows 实测结果 |
| --- | --- | --- |
| 本机诊断 `debug` | 无 | 拒绝全部能力仍可激活，显示 Starter、SDK、WIT、宿主、语言和主题，设备行不可用 |
| 选择电脑与移除 | `device:list`，自动更新另需 `event:subscribe:_synra.device.changed` | 手动选中 Pocket，解除配对后目标与动作消失 |
| 远端诊断 `starter.inspect` | 接收端启用同一插件 | 接收端无需打开页面，返回 Starter 0.2.6、SDK 0.2.0、宿主类型 desktop |
| 打开链接 | 接收端 `platform:open-url` | 本轮两个预设链接均返回 `unavailable`。后续[网址核对与回执](./p4-link-verification.md)已覆盖授权路径 |
| 写剪贴板 | 接收端 `platform:write-clipboard` | 本轮返回 `unavailable`。后续[接收端核对与回执](./p4-clipboard-verification.md)已覆盖授权路径 |
| 获取所选文本 | 已接入 [Windows 选区服务](./iterations.md#windows-选区分享) | 只分享接收方逐次预览并确认的文本，不申请整块剪贴板读取权限 |
| 列举与打开应用 | 接收端 `platform:open-path` 及允许列表 | 本轮均返回 `unavailable`。后续[本机登记和启动回执](./p4-app-verification.md)已覆盖授权路径，真实进程启动待验 |
| `starter.response-poll` | 先前的后台请求 | 区分入队、待处理、成功和失败。重复查询已消费的回执被拒绝 |

实际前台测试驱动 6 组请求。关闭页面后又经动作入口发起 6 组后台请求。两端分别断言 12 次业务事件交付，随后再测试解绑。无窗口接收与页面更新均使用真实组件。

## 复测与产物

相邻目录放置上述三个仓库。在桌面仓库使用 PowerShell 7 执行下列命令。

```powershell
.\scripts\starter.ps1
```

传入 `-HostOnly` 可跳过 GPUI。脚本使用本地未签名包，在临时资料中自动授权。应用内使用键盘打开插件、选择目标、检查版本、查看拒绝提示、进入链接菜单并换回选择页。测试通过管理接口撤权和卸载。文件选框及人工授权操作未纳入本次验证。

- Starter 16 项 Rust 测试通过。格式、主机与 Wasm Clippy、Rust 1.88、CLI 验包和公开清单 Schema 检查通过。
- 桌面工作区格式、Clippy 和全部 81 项测试通过，含 70 项宿主测试。移除未使用的读剪贴板声明后，重新执行插件测试、两项 Starter 宿主测试和实窗测试。
- CLI 验证了 11 个实际宿主导入。`plugin.wasm` 为 142,193 字节，SHA-256 为 `B0C606673B0F39F53C2887353E336FC6903DA85200F0E977A76775B1AB09901B`。
- `dist/starter.synra` 只有 `manifest.json` 和 `plugin.wasm`。包为 68,822 字节，SHA-256 为 `A848703FD52DC8025C5CB490753B180E778E7229A3C83D0DE89BB8C57EE271BA`。本次没有发布包。
- 本地截图保存在桌面仓库的 `target/render-starter/`，包括 `starter-review.png`、`starter-computers.png`、`starter-result.png`、`starter-unavailable.png` 和 `starter-links.png`。

## 尚未覆盖

1. 此版只提供固定链接和示例文本。后续已通过[单行输入验证](./p4-text-entry-verification.md)补齐自定义链接与文本。系统输入法候选窗及物理设备仍需实测。
2. 此版需要主动停止等待。后续已加入[一次性刷新和回执期限](./p4-response-verification.md)。仍需验证真实断线和对端执行后回执丢失。
3. 系统能力开放前必须明确接收方的确认与作用范围。分别验证链接、应用允许列表、选区与剪贴板，记录拒绝、取消和成功时的实际执行次数。
4. 仍需实体跨机、移动端、签名安装、无障碍、性能分布及 Hotkey 回环。旧 Web 页面中的开发说明已移入仓库文档。
