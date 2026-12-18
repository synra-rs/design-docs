# P4 · 原生插件单行输入验证

2026-12-18，Windows x86_64，开发构建。使用 [桌面宿主](https://github.com/synra-rs/synra/commit/5ce3cf963d0a14c42082161e819f038cf59b6b5e)、[Starter](https://github.com/synra-rs/synra-plugin-starter/commit/b9d0d17d86f5420994479f8b7a6a5d961e81da74) 和 [Core](https://github.com/synra-rs/synra-core/commit/0f607e32c49602efb533e722543a567878f49c1a)。沿用[上一轮双端诊断](./p4-starter-verification.md)的本机隔离资料和设备授权边界。

## 分工与协议

- 插件声明 `ViewNode::edit_text(id, label, binding, max_bytes)`。每页最多 8 个输入框，每个允许 1 至 4,096 个 UTF-8 字节。后续 Starter 将[剪贴板文本](./p4-clipboard-verification.md)收紧到 1,024 字节。绑定必须在清单中声明，标签同样参与控件树文本预算。
- 宿主复用设备搜索使用的 `TextField`，区分实时搜索与显式提交。插件收不到按键、组合文本、选区、撤销历史或被拒绝的粘贴内容。宿主按钮统一显示“提交给插件”。
- 页面只向插件提交当前字段。宿主检查会话、树修订、节点和输入类型，拒绝空白、控制字符、换行和超限内容。类型和长度均符合要求才消费交互。业务校验仍由插件处理，例如拒绝本地文件链接。
- `Interaction.input` 区分 `Press`、`Attachment` 和 `Submitted`，替换旧的可选附件字段。现存组件重新构建。CLI 模板引用 [SDK 8ddd489](https://github.com/synra-rs/synra-core/commit/8ddd489fae07f26e04220c748295f6011df08f9c)，三个独立插件固定到 Core 0f607e3，两者使用相同的 WIT。
- 提交不增加任何权限。Starter 自行选择远端、校验链接、关联请求和处理反馈。宿主不解释链接含义，不将草稿写入调试输出，也不会代替插件调用系统能力。

## 复测

将仓库按[桌面说明](https://github.com/synra-rs/synra/blob/5ce3cf963d0a14c42082161e819f038cf59b6b5e/README.md)放在同级目录。使用 PowerShell 7 在桌面仓库执行。

```powershell
.\scripts\roundtrip.ps1 -GuestOnly
.\scripts\native-template.ps1
.\scripts\starter.ps1
```

| 场景 | 已观察的结果 |
| --- | --- |
| GPUI 输入法接口 | 注入组合文本并按 Enter，草稿不可提交。提交含中文和表情的地址后按 UTF-16 选区替换正确 |
| 输入限制 | 超出 2,048 字节的编辑整次拒绝，取消组词仍不能发送旧值。重新编辑后可以提交 |
| 状态协调 | 刷新同一控件保留草稿，输入阶段对端事件计数不变。按 Tab 和 Enter 显式提交后对端计数增加一次，输入框清空。更换电脑后旧字段消失 |
| 宿主边界 | 过期修订、重复提交、普通按钮带值、输入框空按、空白、换行和超限 UTF-8 均被拒绝 |
| 双端回环 | 页面 8 组请求，后台 6 组请求，两端分别断言投递 14 次。自定义链接和剪贴板文本均返回能力未开放 |
| 模板和文件 | 重新生成的原生模板通过签名、安装、拒绝和授权设备权限、交互和卸载。原附件确认与取消路径仍通过 |

## 验证产物

- 本地截图位于 `target/render-starter/starter-links.png` 和 `starter-submitted.png`。输入通过 GPUI 接口注入，未改动用户系统剪贴板。
- 本次 `plugin.wasm` 为 144,173 字节，11 个导入均有声明。SHA-256 为 `2CAF22B67D63948CCCC83B78101B178753CE4089D239DD798C1D76643F2C8ED8`。
- 未签名测试包 `starter.synra` 为 69,429 字节。SHA-256 为 `CD312FB8C0AD4757A21F1B3102314988A1F6258911986785B7FF349D9E7CACEA`。没有发布包。
- Core 工作区 3,576 项通过、5 项忽略。真实 Rust 客户组件另跑宿主 2 项和 CLI 4 项。桌面工作区 82 项通过。Starter、Hotkey、Touchpad 分别通过 17、4、25 项 Rust 测试、Wasm 与本机 Clippy、Rust 1.88 检查和 CLI 验包。

## 未签收项

系统拼音候选框、实际剪贴板粘贴、读屏、物理双机仍需实测。对端未实际打开链接或写入剪贴板。后续已验证[回执期限与迟到处理](./p4-response-verification.md)。接收端确认见[链接](./p4-link-verification.md)和[剪贴板](./p4-clipboard-verification.md)。Hotkey 业务回环另行验收。
