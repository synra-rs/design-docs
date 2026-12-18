# P5 · Android 插件额度、审计与保留期

2026-12-18 · [插件管理与原生面板](./p5-plugins-verification.md) · [共享宿主的审计规则](./p2-audit.md)

## 操作与范围

- 在「插件」列表选择任一已安装项的「额度与审计」。运行时显示内存和单次调用上限、每秒允许的宿主调用数、额度放行与拒绝次数。停用后仍可查历史。额度放行只表示通过预算检查，业务结果由插件另行展示。
- 历史按 UTC 倒序显示，每页最多 12 条。可查看能力、结果、时间及可选耗时。宿主不记录调用参数、文件路径或业务回执。出现记录不完整的提示时，不能用空列表判断插件从未调用过能力。
- 翻页按当前数据重新查询。期间出现新记录可能使行的位置变化，刷新将回到第一页。确认清空前核对插件 ID。清空覆盖本资料下该 ID 的所有页，插件仍可产生新记录。希望彻底移除时，先停用，再清空，最后卸载。
- 在插件列表点「审计保留期」修改整个资料的期限。默认 14 天，允许 1 至 3650 天。缩短时会提示永久删除。保存触发清理，之后调长无法恢复已删除的数据。保留期损坏时自动清理暂停，可直接填入合法值修复。

## 实现边界

1. [移动绑定](https://github.com/synra-rs/synra/blob/49d7989926c9345f8ca7d0541ab651cf15426b1c/crates/mobile-ffi/src/audit.rs)只在用户请求时返回一页及额度。插件目录只增加保留天数，首页快照不携带历史。查询和清空均校验会话及插件修订号。宿主执行 SQLite 读写，插件没有读写审计的接口。
2. [页面控制器](https://github.com/synra-rs/synra/blob/49d7989926c9345f8ca7d0541ab651cf15426b1c/android/app/src/main/kotlin/com/synra/app/AuditController.kt)在 IO 线程调用绑定。关闭页时取消等待，过期响应不能覆盖新页面。离开前台撤销尚未提交的清空确认。已提交的清空仍可能完成，出错后刷新核对。
3. [审计页](https://github.com/synra-rs/synra/blob/49d7989926c9345f8ca7d0541ab651cf15426b1c/android/app/src/main/kotlin/com/synra/app/PluginAudit.kt)按页渲染列表。撤权、停用、升级等操作可能使当前插件标识失效，需从列表重新打开。桌面和手机各自维护本机资料，传输插件包不会复制审计历史。
4. [保留期对话框](https://github.com/synra-rs/synra/blob/49d7989926c9345f8ca7d0541ab651cf15426b1c/android/app/src/main/kotlin/com/synra/app/RetentionDialog.kt)保留未保存的输入，取消时可继续编辑或放弃。若期限已被其他操作修改，须载入当前设置再编辑。保存前绑定校验会话和原值，工作线程再次核对数据库原值，避免覆盖更新。

## 回归记录

按 [Android 构建和签名测试包步骤](https://github.com/synra-rs/synra/blob/49d7989926c9345f8ca7d0541ab651cf15426b1c/android/README.md)准备 Hotkey、Touchpad 和回环组件，并在独立模拟器中安装调试包及测试包。测试包必须包含 Hotkey 样例，传入 `requireHotkey true` 可防止因缺包跳过测试。

| 验证入口 | 本次结果 |
| --- | --- |
| [Rust 移动宿主测试](https://github.com/synra-rs/synra/blob/49d7989926c9345f8ca7d0541ab651cf15426b1c/crates/mobile-ffi/src/tests/audit.rs) | 拒绝越界期限、过期原值和跨会话写入，重启保留设置。真实 Hotkey 产生多页记录，验证停用后旧标识无法清空、当前标识仍可查询与清空 |
| [Compose 仪器测试](https://github.com/synra-rs/synra/blob/49d7989926c9345f8ca7d0541ab651cf15426b1c/android/app/src/androidTest/kotlin/com/synra/app/AuditTest.kt) | Android 15、API 35、x86_64。独立资料中安装并启用签名 Hotkey，验证翻页、刷新、Activity 重建使确认失效、取消与确认清空、超长粘贴禁用保存、编辑冲突、放弃和保存后回读 |
| 同次回归 | AuditTest、PluginTest、HostTest、AttachmentTest 共 6 项通过。Android Lint 无错误，7 条依赖升级提示 |
| 构建 | Debug 与未签名 Release 均检查 arm64-v8a 和 x86_64 的原生库。测试样例仅进入测试 APK |

本轮模拟器运行调试包。尚需验证实体机、低版本系统、进程被回收、优化包交互和高频审计下的触控延迟。Activity 重建仅覆盖页面重建和进程宿主复用。
