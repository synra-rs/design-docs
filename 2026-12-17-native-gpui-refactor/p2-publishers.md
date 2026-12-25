# P2 · 发布者密钥与插件授权

[本地插件管理](./p2-desktop.md#d4-本地插件管理) · [设置](./desktop-pages.md) · [分发设计](../2026-10-14-architecture-and-contracts/16-plugin-distribution.md) · [阶段验收](./verification.md)

## 查看与变更

实时模式下按 Ctrl+4 → 发布者密钥。每页最多 5 条，显示当前资料记录的发布者 ID、签名指纹、用户决定和使用同一指纹的已安装插件 ID。卸载最后一个关联插件后仍可管理这条记录。插件详情与设置共用按钮和确认提示。

选择操作后核对指纹与影响范围，再明确确认。Esc 取消决定，再按一次回到设置。安全模式仅可查看。插件清单刷新后旧确认只保留取消入口，重新查看时以最新记录为准。

| 操作 | 影响 |
| --- | --- |
| 信任密钥 | 只记录该发布者和指纹的信任决定，不授予插件能力或运行许可，不开启插件 |
| 吊销密钥 | 停止使用相同指纹的已安装插件，结束相关远程指针会话并释放拖拽。后续启动和安装受阻，其他发布者名下的相同指纹也受影响 |
| 重置信任 | 清除此发布者的信任或吊销决定，保留见过的指纹。不会自动启用插件。其他记录仍吊销该指纹时，阻止策略继续生效 |
| 撤销权限 | 在插件详情中单独执行。停用并撤销该插件的运行许可和能力，不改发布者密钥记录 |

旧设置 `transfers.acceptFrom` 保存自动接收设备名单，和签名密钥无关。根据[原生接收约束](./core-refactor.md)，配对后仍须逐次确认附件。密钥信任也不改变远程控制审批。插件同步只携带包和签名，接收方独立决定信任、安装、授权与启用。

## 宿主与 GPUI 的边界

- [插件清单](https://github.com/synra-rs/synra/blob/ee1f0f451440df1573a041d2934df836be1d351f/crates/host/src/live/plugins/catalog.rs)直接读取本机发布者记录。清单中只投影发布者 ID、指纹和决定，避免将原始公钥带入界面。每次生成清单时分配新的 `publisher_request`，重启即使重复使用相同的数字版本，也不会复用旧确认请求。
- [插件管理线程](https://github.com/synra-rs/synra/blob/ee1f0f451440df1573a041d2934df836be1d351f/crates/host/src/live/plugins/management.rs)串行处理安装、启停和密钥决定。检查当前请求 ID、清单可用性和原有记录。[写入前](https://github.com/synra-rs/synra/blob/ee1f0f451440df1573a041d2934df836be1d351f/crates/host/src/live/plugins/publishers.rs)再次读取本机决定，拒绝错误指纹和从吊销直接跳到信任的操作。吊销落库后先停止相关控制会话、使页面失效并卸载实例，再依次持久化停用状态。
- [设置子页](https://github.com/synra-rs/synra/blob/ee1f0f451440df1573a041d2934df836be1d351f/crates/desktop/src/screen/settings/publishers.rs)使用已有的插件命令队列和快照订阅，渲染时不查数据库、不调用 Wasm。加载中、记录为空、读取失败、安全模式和确认过期各有独立状态。
- 首版沿用 Core 每个发布者 ID 一条记录的限制。未匹配记录的签名只显示指纹和提示。重置不会替换原有指纹，不提供密钥轮换入口。

## 拒绝启用后仍可卸载

移动端复测时发现，吊销发布者密钥后尝试启用插件，宿主先写入启用状态，加载失败再停用。界面仍显示停用，插件修订号却从 12 变为 14，导致先前审核过的卸载请求失效。

[修复](https://github.com/synra-rs/synra/commit/45bc086d86ed861317bc4ba42f60ba432e6a2637)让串行管理线程先检查安装记录和本机吊销指纹，命中即拒绝写入。保留加载阶段对实际包和授权的检查。移动回归等待宿主发布新快照，再核对插件修订号保持不变并使用原请求卸载。该用例和 4 项宿主发布者测试通过。

## 2026-12-18 实测

在原生应用工作区运行。Windows 窗口检查使用隔离资料与确定性的测试签名，测试密钥不用于发布。

```powershell
cargo test --locked -p synra-host --all-features -- publishers:: publisher_keys_are_visible revoking_the_signing_key --test-threads=1
cargo build --locked -p synra-desktop --features smoke
./scripts/lifecycle.ps1 -AllowMissingTray
```

| 检查 | 结果 |
| --- | --- |
| 宿主 | 签名损坏、指纹不符、清单变化和跨重启的旧确认均被拒绝。卸载后可吊销，重启后拒绝安装。重置后重新安装仍需独立授权。安全模式拒绝修改 |
| 影响范围 | 同一密钥签名的两个插件均停用。另测不同发布者 ID 使用相同指纹，吊销后不能通过另一条记录信任或重新启用 |
| 远程指针 | 双宿主回环建立会话并模拟按下左键，吊销后记录到释放和会话结束，后续帧被拒绝。使用输入记录器，未操作真实鼠标 |
| Windows GPUI | 键盘检查空列表、核对指纹、确认过期、取消、信任、卸载、吊销和重置。6 条记录通过前后翻页。英语小窗与中文常规窗口截图见 `target/lifecycle/publishers-en.png`、`publisher-stale.png`、`publishers-zh.png` |
| 待验 | [Android 密钥管理](./p5-publishers.md)已在模拟器验证。真机远程指针释放和跨设备密钥管理仍待验证。当前环境跳过 Explorer 托盘，密钥管理流程不依赖托盘 |
