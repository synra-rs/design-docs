# P2 · 设备管理与配对

按 Ctrl+2 进入设备页。局域网发现、扫描、配对、解除配对与屏蔽由宿主处理，空白资料无需安装插件。插件通过获准的设备接口读取可用目标，不能替用户确认配对。移动端入口和测试见 [Android 本机设置与设备管理](./p5-devices.md)。

## 从发现到配对

1. 两台设备分别启动 Synra。测试时使用可信局域网，在设备页点击「扫描设备」。新版宿主复用当前发现线程，在 Core 的 `SCAN_PASSIVE` 时段内提高查询频率，当前为 1.2 秒。
2. 点击「取消扫描」结束本轮额外查询。后台发现、已在途的回复和设备记录都会保留。无回复时本轮也会结束。启动失败和取消失败分别提示，检查当前按钮后可重试。所有广播尝试都失败时提示「未能发送扫描广播，请检查网络后重试」。只要有一次本机发送成功，即使没有回复也按期结束。结束不保证对方在线或已收到查询。
3. 从「附近」选择设备，点击「发起配对」。双方核对六位数字，接收方确认、拒绝或拒绝并屏蔽，发起方在等待期间可撤回。配对码供人工核对。当前连接仍使用明文，配对记录不提供密码学身份验证。
4. 已配对设备可解除配对，本机会中断相关传输并移除本地关系。另一台设备仍保留自己的记录，重新配对前也需移除。解除屏蔽后对方可重新发起请求，仍需双方核对。配对和插件权限分别管理。

## Windows 设备链接

1. 在来源电脑按 Ctrl+4，选择「复制本机设备链接」。格式为 `synra://device?id=<设备 UUID>`。只把链接交给预期的接收人。命令行和剪贴板可能保留这个标识。
2. 在另一台 Windows 电脑打开链接。主窗先显示 ID，可点「忽略」。首次快照未到或已有待处理的审核时先等待。指向本机时不提供配对或扫描。
3. 未列出设备时点「扫描查找」，请求一次普通局域网扫描。读库失败可单独重试。发现后点「查看设备」，清除筛选并按 ID 定位。链接不包含地址，也不能证明身份，配对仍需双方核对。
4. Windows 协议关联使用默认资料。若要用独立资料，在原生 App 仓库从 PowerShell 执行下列命令。输入来源电脑复制的链接。再次运行相同命令会交给已有窗口。预览包请用随附说明中的路径。

```powershell
$link = Read-Host '输入设备链接'
& .\target\release\synra-desktop.exe --profile "$env:LOCALAPPDATA\SynraLinkTest" "$link"
```

[链接校验](https://github.com/synra-rs/synra/blob/f2f344adbb1acd54206552580583b9c2d1887012/crates/desktop/src/opening/device.rs)只接受规范小写 UUID。拒绝全零 ID、额外参数、片段和编码变体。设备链接、[分享文本](./p7-share.md)和[插件包](./p7-launch.md)共用 4 个待处理位置。同一设备在队列中只保留一次。120 秒过期后旧按钮失效。

[GPUI 双宿主测试](https://github.com/synra-rs/synra/blob/f2f344adbb1acd54206552580583b9c2d1887012/crates/desktop/src/screen/opening/device/tests.rs)覆盖首次快照、读库失败、主动扫描、按 ID 定位、旧点击和晚到的配对提示。[多进程复测](https://github.com/synra-rs/synra/blob/f2f344adbb1acd54206552580583b9c2d1887012/crates/desktop/src/resident/checks/packages.rs)在已有插件安装审核时传入设备链接。实窗保留审核，未自动切页、扫描或配对。运行 `cargo test --locked -p synra-desktop --features smoke -- opening:: --test-threads=1`，再按 [P7](./p7-launch.md) 运行生命周期脚本。系统注册和实际剪贴板另验。

## 一次配对的边界

依据 [ADR-025](../2026-10-14-architecture-and-contracts/20-adr.md) 和 [线协议 §7.2.1](../2026-10-14-architecture-and-contracts/04-wire-protocol.md)。Hello 交换双方声明的设备 ID 和能力。拨号时 ID 与所选目标不一致，或把连接交给另一份本机身份时，Core 拒绝建立会话。ID 相同也无法证明对方身份。只在可信网络中核对两台屏幕并测试非敏感内容。

| 时机 | 宿主行为 |
| --- | --- |
| 开始等待 | 发起侧从创建请求起计时，接收侧从收到有效请求起计时，各自最多两分钟。握手不会为发起侧重新计时。界面操作携带本机请求 ID，旧按钮不能批准新的请求。 |
| 收到请求 | 一条短连接只处理一次问答。请求中的设备 ID 必须与 Hello 一致。带 `replyTo` 的请求不弹窗。未做决定时只允许发起方发无载荷的撤回消息，其他额外消息会终止本次配对。 |
| 收到答复 | `PAIR_RESPONSE` 不带 `replyTo`。只有明确的布尔值 `false` 表示对方拒绝。缺少决定、答复方向错误或带 `replyTo` 时，发起侧报告答复格式错误，不写入配对记录。 |
| 问答结束 | 关闭连接，后续通信重新拨号。双方分别写入自己的数据库，发送答复和两端写入无法原子完成。若一端保存失败，核对两端状态，解除残留关系后再配对。插件权限单独审批。 |

2026-12-18 在 Windows 验证 [Core 回环用例](https://github.com/synra-rs/synra-core/blob/3e28bad1058ae95ed32232c1d384060476526994/crates/synra-core/src/host/tests/pairing.rs)和[原生宿主](https://github.com/synra-rs/synra/commit/689a14709c7687793c9cddb794a86d621f638e70)。异常请求未触发提示，异常答复未写库。GPUI 双宿主实窗通过发现、核码、确认、拒绝、屏蔽、解除关系和重新配对。1040 × 720 的接收面板可同时看到完整 ID、配对码、明文提示和三个操作按钮。

## 分组与选中项

「全部」包含每个设备 ID 对应的一张卡。其余分组按下表从上到下判断，命中即停止。

| 分组 | 条件 | 操作 |
| --- | --- | --- |
| 已屏蔽 | 有屏蔽记录 | 查看、解除屏蔽 |
| 已配对 | 有配对记录 | 查看、解除配对，暂时离线仍保留 |
| 附近 | 未配对且有近期可用地址 | 查看、发起配对 |
| 曾见 | 留有发现记录，近期无可用地址 | 查看、重新扫描 |

Ctrl+F 在当前筛选中搜索名称、平台或设备 ID。Ctrl+K [全局搜索](./p2-search.md)可跨筛选定位设备。演示和只读快照没有实时发现服务，「附近」和「曾见」合并显示为「未配对」。

设备列表获得焦点时，Home 和 End 跳到首尾，Page Up 和 Page Down 按视口内的完整行数移动。搜索框中继续使用原编辑按键。详见[设备列表滚动与键盘实测](./p2-device-list.md)。

列表重排以设备 ID 保留选择。刷新使目标离开当前筛选或被移除时，清空详情。用户主动切换筛选或修改查询时，若原目标不匹配，则选中首个结果。焦点原来在详情操作时，回到列表，空列表则回到搜索框。之后即使出现同名设备，也需要用户重新选择。

## 当前设备的操作反馈

详情直接读取当前筛选结果中的设备卡片。切换设备无需另一次详情查询。设备资料读取失败时，界面会移除旧卡片和待确认操作。点击「重试读取」只重新读取本机资料，不触发局域网扫描。

发起配对、解除配对和解除屏蔽的结果只属于发起操作时的选择。切换目标、移除记录或筛选掉原设备时，清除这次请求的界面反馈。之后即使重新选中同一 ID，迟到的结果也不能覆盖新提示。单纯重排保留反馈。用户重试时清除前次错误。已经交给宿主的操作仍由宿主处理，列表最终以宿主快照为准。

[原生 App dcccf85](https://github.com/synra-rs/synra/commit/dcccf8511ec2c9dd5f5e107be1e4d2d7c90c54dc) 在 Windows 验证 [R06](./gpui-regression.md)。模型测试覆盖 A 切换到 B、A 的成功或失败迟到、B 重试、重排和删除。GPUI 测试使用真实回环宿主、固定的两张样例卡和可控命令结果，验证旧点击无法提交，B 的失败只显示在当前设备页。双宿主实窗另测真实配对和撤回。

```powershell
cargo test --locked -p synra-desktop --features smoke -- model::tests live::command::tests
```

## 确认与失效

- 解除配对、解除屏蔽分别展示设备名、完整 ID 和后果。默认聚焦「取消」。直接按 Enter 或按 Esc 关闭，Tab 与 Shift+Tab 在两个操作间循环。弹窗打开时不允许通过快捷键切页、打开搜索或切换设备。
- 每次打开都生成新的确认标识。提交时复核页面选择与快照，后台执行前再核对当前宿主实例、设备 ID、显示名和关系。[共享宿主](https://github.com/synra-rs/synra/blob/f8784b04abd60ff429d5f18fea42795bfacab72e/crates/host/src/live/actions.rs)执行解除操作时检查待处理配对，再持数据库锁按 ID 复核记录的显示名与屏蔽状态。任一不符时保留原记录，要求重新核对。见[两端复测](./p5-devices.md#解除操作的二次复核)。收到新的配对请求或远程指针会话时，旧弹窗失效。若其他控件已经接管焦点，旧弹窗退出时不重新聚焦。
- 每次手动扫描有独立请求 ID。取消只接受当前 ID，旧请求不能终止新一轮。发现线程每轮检查截止时间，结束时保留期间到达的配对等新提示。设备记录和近期可用地址集合分别复用，只有近期地址变化时无需重建名称索引。

## 实现与复测

| 路径 | 验证方法与范围 |
| --- | --- |
| [Core 广播结果](https://github.com/synra-rs/synra-core/blob/9dbaa07e53434adb4b739a6371748c7e43248054/crates/synra-core/src/worker/tests/ticks.rs) | 以无效端口使查询编码失败，再恢复合法端口。验证本轮出现一次成功即可恢复，以及上一轮的结果不影响下一轮。未关闭网卡 |
| [扫描状态](https://github.com/synra-rs/synra/blob/ceb07d1b3e29897431fba3e4d9c2ccb9e92e0935/crates/host/src/live/scan.rs)与[宿主投影](https://github.com/synra-rs/synra/blob/c2ddcbba8ce94b737e1bef7cdca883f40c98688e/crates/host/src/live/projection.rs) | `cargo test --locked -p synra-host --lib -- visible_scan failed_broadcasts` 核验失败后可重试、旧结果不覆盖新扫描或配对提示、旧请求被拒、重复取消、安静网络到期、再次发现与停机清理 |
| [分组与选择](https://github.com/synra-rs/synra/blob/c2ddcbba8ce94b737e1bef7cdca883f40c98688e/crates/desktop/src/model.rs) | `cargo test --locked -p synra-desktop --all-features model::tests` 覆盖分组互斥、设备记录不变时近期地址变化、同一 ID 重排与清空后重新填充 |
| [弹窗](https://github.com/synra-rs/synra/blob/c2ddcbba8ce94b737e1bef7cdca883f40c98688e/crates/desktop/src/screen/device_dialog.rs)与[决策处理](https://github.com/synra-rs/synra/blob/c2ddcbba8ce94b737e1bef7cdca883f40c98688e/crates/desktop/src/workspace/device.rs) | [GPUI 键盘测试](https://github.com/synra-rs/synra/blob/c2ddcbba8ce94b737e1bef7cdca883f40c98688e/crates/desktop/src/smoke/device.rs)验证默认取消、焦点循环、旧点击、解除屏蔽、解除配对、撤回及重新配对。通过重放捕获的配对请求，在窗口内验证旧弹窗让出焦点 |
| [搜索到设备](https://github.com/synra-rs/synra/blob/c2ddcbba8ce94b737e1bef7cdca883f40c98688e/crates/desktop/src/smoke/pairing.rs) | 两个本机宿主通过 UDP 发现并核对配对码。宿主会保留曾见记录，因此在窗口模型内注入同名替换与空列表，验证退出详情时的焦点和选择 |

在应用仓库按 README 准备测试包，以 `smoke` 特性运行 `--smoke-pair`。本轮实测 Windows 中文浅色和英文深色界面，检查了 `blocked.png`、`unblock.png`、`forget.png` 等临时截图。跨机器网络、系统拒绝 UDP 广播、系统读屏以及浏览器通过注册协议调起设备链接仍待验收。
