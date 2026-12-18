# P3b 原生页面协议与角色校验

2026-12-18 · Windows x86_64 MSVC · [插件协议](./p3-plugin-protocol.md) · [首次实窗](./p3b-wasm-verification.md)

## 开发与升级

宿主保留通讯、配对、设备管理、权限和系统操作。插件返回有限的语义控件，渲染、焦点、输入和生命周期由原生宿主接管。插件无需链接 GPUI。

- 后台插件省略 `runtime.view`。有页面时必须在该对象中写入整数 `protocol: 1` 和入口 `entry`。未声明版本或版本未知时拒绝清单。
- 基础控件为列、文字、状态和普通按钮。扩展控件在 `components.desktop` 和 `components.mobile` 中分别声明。省略的角色只有基础控件。重复值、未知角色或未知控件均拒绝。
- 列出该角色所有可达的控件，包括配对、切换菜单或收到消息后才出现的控件。声明不授予通讯、输入注入、文件访问或其他系统权限。
- 已有原生包须更新清单，使用新 CLI 重打包。原签名不能复用。单纯的清单改动不改变 WIT。开发阶段不保留旧清单兼容路径。
- 这轮只声明必需控件。尚无可选控件的降级协商。将来新增控件时需要同时修改 Core 枚举、树校验、各端支持表、清单 Schema 和双端回归用例。

| 插件 | 桌面扩展 | 移动扩展 | 触发路径 |
| --- | --- | --- | --- |
| Starter | `editText` | `editText` | 打开链接或剪贴板菜单 |
| Hotkey | 无 | `grid` | 手机控制端显示按键面板 |
| Touchpad | 无 | `gestureSurface` | 手机经用户同意后采集触控 |
| Roundtrip | `selectFile` | `selectFile` | 有在线对端时出现文件入口 |

## 执行边界

1. 宿主在审核、重建目录和开窗时读取本机角色。角色与 SDK 中的 `env-host-kind` 同源，不接受插件或远端指定。桌面缺少手势采集时仍能接收插件消息。
2. 已知但本机缺少的必需控件会使页面不可用。桌面在安装审核和已安装详情中展示控件名。开放页面前独立复查，防止绕过界面。后台动作仍走安装、授权、启用检查。
3. 开窗成功后固定该页可用的控件集合。每帧沿用同一集合，在树校验的遍历中检查声明、绑定、结构和预算。拒绝非法树时停止输入并注销页面，旧按钮不可重放。已有会话不会随角色变化扩大权限。
4. 首轮回环发现测试宿主可能在启动后切换为控制端。缓存启动角色会让 Hotkey 的网格被误判为桌面控件。已移除该缓存并固定回归用例。

## 本轮验证

| 范围 | 证据 |
| --- | --- |
| Core | 24 项定向测试通过，覆盖清单、模板、安装和控件校验。相关 crate 的 Clippy 通过 |
| Windows | `scripts/roundtrip.ps1 -GuestOnly` 构建、校验和打包。随后 `scripts/windows-plugin-tests.ps1` 通过 12 项桌面、12 项宿主测试 |
| 新增的 5 项真实组件用例 | 缺组件时仍可调用获授权动作、移动声明不能启用桌面控件、上线后非法控件使页面失效、启动后切换角色、移动手势不阻断桌面窗口 |
| 独立插件 | 三仓库均完成格式、Clippy、插件测试、构建、验证及本地打包。Starter 和 Hotkey 各 4 项回环通过，Touchpad 通过 15 项手势及指针测试、1 项移动绑定测试和 6 项回环 |
| GPUI | 隐藏实窗 `--smoke-pair` 载入 Starter、Hotkey 和 Roundtrip，验证文本组合与提交、网格按键回执、文件确认、撤权、重载和重开 |
| 开发者资料 | 中英文 20 对页面结构一致，Schema 正反例、摘要同步、公开内容与类型检查通过 |

双宿主回环使用隔离目录、模拟手机角色和记录式键盘输出。没有验证 Android 真机、真实键盘注入、正式签名或跨机网络质量。开发包未发布。

## 可复现版本

- [Core、CLI 与插件依赖](https://github.com/synra-rs/synra-core/commit/c24169f9c5aa957c11d43c832669438cdfcfb2d8)
- [宿主及五项回归用例](https://github.com/synra-rs/synra/commit/01d39291535b5e7854602d3721b17f55defa27f4)
- [Starter](https://github.com/synra-rs/synra-plugin-starter/commit/70258aa062f55338be987108f00475d3845a02cd)、[Hotkey](https://github.com/synra-rs/synra-plugin-hotkey/commit/a630154b8126b08b42583316b5af723e350b84bd)、[Touchpad](https://github.com/synra-rs/synra-plugin-touchpad/commit/b2e120aca73abd180718356ba9d39f148549357b)
- [中英文指南与清单 Schema](https://github.com/synra-rs/docs/commit/ceb799d033b0a1b9d4c2d0e3e76c0be423b26001)
