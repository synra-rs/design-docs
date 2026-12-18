# P2 插件额度、审计与保留期

2026-12-18 · 返回[桌面阶段](./p2-desktop.md)和[页面验收](./desktop-pages.md)。

## 用户操作

1. 在 Ctrl+3 的已安装列表中选择一个插件，打开「额度与审计」。无界面插件也有此入口。上方显示运行实例的内存上限、单次调用超时、宿主调用速率和额度计数。停用后只展示历史。
2. 查看最近的权限检查。列表按时间倒序，每页最多 12 条。时间使用 UTC。能力名表示这次检查涉及的权限，结果区分允许、拒绝、超出额度、限流、执行失败和未知。额度计数反映本次运行的预算使用情况，无法据此推断业务成功次数。
3. 使用上一页、下一页读取更多，刷新回到第一页。清空前先核对插件 ID。取消或 Esc 保留记录，再按 Esc 回到插件详情。确认清空仅影响当前资料中的这个插件 ID，不改变授权和运行状态。运行中的插件可以继续产生记录。
4. 在 Ctrl+4 进入「审计保留天数」，也可按 Ctrl+K 输入「审计保留天数」或 `audit retention` 后回车。默认 14 天，允许 1 到 3650 的整数。缩短时显示删除警告。Ctrl+S 保存。离页前可继续编辑、放弃并离开或保存并离开。安全模式下无法修改保留期。

宿主的审计记录与插件自己的私有数据分开保存。停用、撤权、升级和卸载后，记录仍按保留期清理。同一资料中重新安装相同 ID 可查到尚未过期的历史。若希望立刻清除，先停用插件，在详情中清空记录，再卸载。

## 宿主如何写入

[原生宿主](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/host/src/live/plugins/runtime.rs)接入 Core 已有的 `PluginSet::with_audit_sink`。能力检查由 Core 执行，插件不能写入审计结果或改变保留期。记录包括插件 ID、能力类别、结果、时间和可选耗时，不保存参数、输入内容、文件路径、对端名称或业务回执。未经过权限检查的只读环境查询不在这份列表中。

- [写入队列](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/host/src/live/plugins/audit.rs)最多容纳 1024 条。能力检查在运行时锁内只尝试入队。现有插件工作线程在收到命令或审计记录时唤醒，写入 SQLite。查询、清空和正常关停都会处理此前已入队的记录。
- 队列满、写入或清理失败时，本次运行只报告一次 `AuditLost` 诊断并标记结果可能不完整。已经执行的调用不会被改写成业务失败。进程异常终止时，排队中的记录可能丢失。
- 查询按插件 ID 在数据库内分页，多读一条判断下一页。[桌面请求](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/desktop/src/workspace/plugins/audit.rs)随详情关闭而取消等待，切换目标、插件修订号变化或进入安装审核时丢弃不再匹配的面板。已确认并提交的清理可能继续完成。
- 列表按页即时读取。翻页期间若又产生新记录，历史位置会移动。刷新可读取最新结果。界面没有订阅每次能力调用，避免高频事件反复触发 GPUI 全页更新。

## 保留设置

[保存与清理](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/host/src/live/plugins/audit/retention.rs)由插件工作线程串行执行。配置键为 `audit.retentionDays`。首次设置前使用 Core 的默认天数。如果已存值无法解析或越界，暂停自动清理，用户可在设置中重新输入。新值必须匹配编辑时的基线，写入后再次读取，按新的截止时间清理更早的记录。

清理发生在启动、成功保存以及距离上次检查超过一小时后工作线程再次处理活动时。没有为此创建周期唤醒线程。清理失败会通过诊断报告，保留设置和记录删除分两步提交。

[资料编辑器](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/desktop/src/workspace/settings/profile.rs)共用名称与保留期的草稿处理。未修改的字段自动跟随快照。已修改的字段保留输入并提示冲突，载入新值后才能继续保存。

## 回归证据

| 用例 | 核验内容 |
| --- | --- |
| [真实 Wasm](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/host/src/live/tests/plugins/roundtrip/audit.rs) | 连续读取设备、跨页、停用、重启、过期清理、过期修订号不能清空、其他插件记录保留 |
| [拒绝访问](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/host/src/live/tests/plugins/roundtrip/devices.rs) | 未授予可选的设备读取能力时，实际调用被拒绝并留下拒绝记录 |
| [保留设置](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/host/src/live/tests/plugins/retention.rs) | 越界和过期写入被拒绝、重启保留、不同资料隔离、损坏值停止清理 |
| [GPUI 插件管理](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/desktop/src/smoke/plugins/audit.rs) | Tab、Enter、Esc、额度读取、翻页、刷新、取消和确认清空 |
| [Windows 设置](https://github.com/synra-rs/synra/blob/031f82e09051aef25de3fdd8f13f45dd3573404f/crates/desktop/src/resident/checks/retention.rs) | 空闲草稿跟随、输入 0、编辑冲突、放弃、保存后跳转 |

GPUI 桌面与 [Android 原生界面](./p5-audit.md)共用 Rust 宿主的查询、清空和保留期设置。长时间高频写入对触控延迟和磁盘的影响，以及突然断电后的恢复仍待验证。
