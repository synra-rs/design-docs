# P4 · Hotkey 原生桌面回环验证

2026-12-18，Windows x86_64，开发构建。见 [P4 计划](./p4-hotkey.md)和[验证矩阵](./verification.md)。

**桌面回环通过。** 两个隔离资料各自完成安装与授权，经真实发现、配对和回环连接运行同一份组件。控制端角色由测试宿主注入。接收端使用内存记录器，当时的生产桌面报告模拟按键不可用。后续 Windows 路径见[逐次确认与窗口核对](./p4-key-approval.md)。测试未向操作系统注入按键。

## 可复测版本

| 仓库 | 修订与作用 |
| --- | --- |
| Core | [网格、计划和本机平台](https://github.com/synra-rs/synra-core/commit/075a3c4a33451b6ae39491726d2109d62fd9447f)、[CLI 与独立插件固定的修订](https://github.com/synra-rs/synra-core/commit/d5b620937b511ee54af12a5117c8e1c3cd8e328a) |
| 桌面 | [GPUI、页面计时与回环夹具](https://github.com/synra-rs/synra/commit/458846cb1f119b50a423a6ed49cbe4bdee2deb3c) |
| Hotkey | [原生面板与接收端](https://github.com/synra-rs/synra-plugin-hotkey/commit/9a75e48f41c6a1a141c56d730efe1c80d7462dbc) |
| Starter | [同版 SDK 回归](https://github.com/synra-rs/synra-plugin-starter/commit/4b9f845a86277df12126978ca0dac727f16b065c) |

将 Core、Starter、Hotkey 分别放到桌面仓库相邻的 `synra-core`、`synra-plugin-starter`、`synra-plugin-hotkey`。安装仓库指定的 Rust 工具链和 `wasm32-unknown-unknown`。在桌面仓库用 PowerShell 7 运行。

```powershell
.\scripts\hotkey.ps1
.\scripts\starter.ps1
.\scripts\native-template.ps1
```

前两个脚本使用本地未签名包，传 `-HostOnly` 可跳过实窗。模板脚本使用独立的一次性测试签名。以下 SHA-256 用来识别本次输入，重新打包请记录新摘要。

| 产物 | 字节 | SHA-256 |
| --- | ---: | --- |
| Hotkey Wasm | 121923 | `6FC5AA7D97430369C93D09AC483554A14C96B0AE918DF399DAFE1B522CF65D7B` |
| Hotkey 包 | 58921 | `C222A2E9EA4867B3FAA7243A6EFFC074F78DC1CDCEBA0DF67D7A0476A5961C9A` |
| Starter Wasm | 147819 | `40D4B6098C7987E93AE344BD7A932153434D7D488A8D507C38246FA3082DCB14` |
| Starter 包 | 71030 | `B96A21EA140543C7B8F23895C5BC3CB7C30CE3768E880C82AD3CC32878EF5786` |

## 宿主与插件分工

- Core 只接受 2 到 5 列的按钮网格。节点 ID 与父子关系经过统一校验，重排保留按钮 ID。GPUI 用统一组件按行布局，末行留出空位。宿主没有内置 Hotkey 的快捷键目录。
- 插件按照 `env-host-kind` 选择角色。桌面根据激活参数 `platform` 映射 9 个固定动作，拒绝未知平台、任意按键文本和多余字段。对端消息不能指定本机平台。执行前检查订阅、回执发送、平台支持与授权。
- 控制端按设备、请求编号和动作匹配回执。每个按键最多一笔在途请求，先登记再入队。发送失败释放该槽。每次交互提交全部剩余期限，宿主每页只维持一个计时器，过期只读状态。提前收到回执后可能多读一次。
- 当前接收实例按来源与编号保留 60 秒内最多 256 条结果。同号同动作复用原决定，同号换动作拒绝，满时返回繁忙。停用、重启和超出时间窗后没有持久去重保证。
- 选择电脑只在当前页面有效。改选、离线和关页都会清空反馈，不能撤回已发送的操作。编辑模式两次点选移动按键，`board.v1` 只持久化顺序和列数。未授予写权限时提示仅在本页生效。

## 语义树对照

下面省略文案中的设备后缀。控制端选定目标、默认三列、复制已完成时，根节点与子节点顺序如下。

```text
Column 1
  Status 4     目标电脑 · Pocket
  Button 18    更换电脑   change
  Button 20    编辑布局   edit
  Grid 5       columns=3
    100 复制    101 剪切   102 粘贴
    103 撤销    104 重做   105 全选
    106 保存    107 查找   108 打开文件夹
  Text 200     Pocket · 复制 · 已执行
```

网格每项绑定 `send`。编辑时换成 `move`，出现保存按钮 21 和列数网格 32。等待中的按键及编辑按钮禁用。桌面接收端只有平台状态 2、可用性 3、收发权限 4 和停用说明 5。

## 执行证据

| 输入 | 观察和断言 |
| --- | --- |
| 两项并发 | 暂存已经通过宿主校验的消息，先放行粘贴回执。复制仍显示等待，再放行复制回执后两项各自完成 |
| 业务请求重复 | 在原插件执行期间为同一请求准备两份独立传输消息。复制重发获得相同结果，复制与粘贴合计只记录两次 |
| 两个回执被扣留 | 两次操作相隔 450 ms，各自从按下起计时 5 秒。第一个到期时第二个仍在等待，最后两项都提示核实对端，发送数仍为 2 |
| 重开后收到迟到结果 | 延迟第一笔出站请求，保证业务期限已过时回执仍可通过传输。旧回执及关页前请求的回执均被拒绝。当前同名新请求保持等待，直至对应回执到达 |
| 授权与平台 | 无平台、可用但未授权分别显示不同原因，记录数为 0。授权后一次成功，撤销再以无按键权限启用，记录数仍为 1 |
| GPUI | 键盘选目标、触发复制、自动显示结果、进入编辑、保存四列、卸载。截图位于 `target/render-hotkey/hotkey-*.png`。另用宿主测试重开并断言布局恢复但目标为空 |

一次完整脚本的日志摘录如下。8 次样本从宿主提交页面交互计到读回成功状态，中位数 11 ms。未计入 GPUI 绘制、真实键盘或跨设备网络，不能用作页面首次打开基准。

```text
Hotkey press to result in ms: [9, 9, 10, 11, 11, 12, 13, 15]
test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 75 filtered out
OK: Hotkey grid, one recorded shortcut, live reply, layout and cleanup
```

桌面工作区串行运行含外部组件的全部 91 项测试，79 项宿主测试均通过。Core 通过 3578 项，忽略 5 项，12 项守卫通过，构建矩阵通过 7 行、跳过 4 行。Hotkey、Starter、Touchpad 分别通过 11、19、25 项 Rust 测试、本机及 Wasm Clippy、Rust 1.88 与 CLI 验包。Starter 另通过 4 项宿主回环，原生模板重新生成并通过签名安装与实窗验证。

## 下一步

[P5](./p5-mobile.md) 仍需把同一个已签名包安装到 Android 真机与 Windows，接入缺包时的受控同步、授权状态检查和受控的真实系统执行。当前两个测试资料都预装了 Hotkey。未验证移动端、真实系统权限、物理断网、读屏和冷启动指标。Touchpad 的旧页面另行迁移。
