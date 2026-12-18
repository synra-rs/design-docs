# P2 · 插件来源、后台策略与手动检查

[本机设置](./p2-desktop.md#d5-本机设置) · [分发设计](../16-plugin-distribution.md) · [发布者密钥](./p2-publishers.md) · [阶段验收](./verification.md)

## 用户可见行为

实时模式下按 Ctrl+4 → 插件更新。桌面端目前只在用户点选某个已安装插件后查询元数据，不下载、替换或执行插件。检查时会把该插件的 ID 发送给配置的来源。安全模式只读。

1. 打开「编辑来源」，按优先级用空格分隔多个地址。npm 使用站点根地址，静态索引使用 `static:` 前缀和目录地址。例如 `https://registry.example.org static:https://cdn.example.org/plugins`。仅显式指定的回环来源允许 HTTP。地址不能携带凭据、查询或片段。
2. Ctrl+S 保存。清空后保存会移除 `plugins.registry`，不会自动连到公共注册表。整组输入与规范化后的文本均限制在 4096 个 UTF-8 字节以内。任一项无效就保留原配置，提示从 1 开始的错误位置。
3. 有未保存修改时，返回设置、按 Esc 或切换页面会提供保存、放弃和继续编辑。确认期间按 Esc 保留草稿并恢复输入焦点。保存失败保留目标页面。收到新快照时，未改动的输入跟随宿主，已修改的输入保留原文并禁止覆盖外部变更。
4. 选择「检查更新」。上次成功结果与当前安装版本和来源绑定，重启后仍可查看。来源声明有新版本时显示目标版本。若附带清单，还会列出新增的能力名称。没有权限提示可能是因为未附带清单。检查失败不会把旧记录改成「已经是最新版」。

## 保存的后台策略

选择后立即写入当前资料的 `plugins.auto_update` 并从宿主回读。原生桌面不启动守护进程。后续用同一资料运行 [Core 守护进程](https://github.com/synra-rs/synra-core/blob/f2c668ba7b9a692ade93b3db45b9be57b267b501/apps/synra-daemon/src/runtime/updates/mod.rs) 时，该策略会影响实际后台行为。手动检查成功的时间也参与 [Core 调度](https://github.com/synra-rs/synra-core/blob/f2c668ba7b9a692ade93b3db45b9be57b267b501/crates/synra-core/src/plugin_updates.rs)。

| 选择 | 配置值 | 守护进程行为 |
| --- | --- | --- |
| 关闭 | `never` | 跳过后台检查，仍可手动查询 |
| 仅通知 | `notify-only` | 默认选项，检查后保留可用更新 |
| 自动小版本 | `auto-minor` | 允许通过安全审核的补丁和次版本更新 |
| 自动全部 | `auto-all` | 允许的版本范围扩展到主版本。发布者信任、签名、吊销和能力审核仍适用 |

## 职责与并发

- [GPUI 编辑器](https://github.com/synra-rs/synra/blob/b36c3f3e7193483b7c3af139a82c7047c09913f0/crates/desktop/src/workspace/updates.rs)使用统一的 `TextField`、焦点和离开确认机制。清空来源是有效操作，组合输入和超限输入不能当作清空。无效草稿在发命令前被拒绝，不产生插件运行失败事件。
- [宿主配置](https://github.com/synra-rs/synra/blob/b36c3f3e7193483b7c3af139a82c7047c09913f0/crates/host/src/live/plugins/updates.rs)复用 `synra-registry` 解析和规范化来源。插件管理线程串行写入，保存前对比原始配置基线。切换策略与保存来源相互独立。渲染期间只读取快照。
- [检查任务](https://github.com/synra-rs/synra/blob/b36c3f3e7193483b7c3af139a82c7047c09913f0/crates/host/src/live/plugins/check.rs)由桌面启用 `synra-host/registry`。同一宿主只允许一次在途检查。调用方在后台执行网络请求，不持有数据库锁、插件管理线程或资料租约。`synra-fetch` 只允许目标主机，关闭重定向，每份响应最多 8 MiB。
- npm 查询路径为 `/@acme%2Fnote`，静态目录下为 `/@acme/note.json`。请求失败、响应无法解析、404、408、429 或 5xx 时可按序尝试下一个来源。可解析文档的包名或候选清单身份不符时终止，不用其他来源掩盖错误。版本判断使用 `Packument::latest_upgrade`。
- 每次请求前重新检查来源及插件状态。返回后由插件线程核对插件修订，存储层按安装版本、来源原文和请求序号决定是否写入。关机后仍在等待的 HTTP 响应不能写回。离开页面不保证中断已经发出的网络请求。

## 2026-12-18 验证

在原生仓库中执行下列命令。测试只使用临时资料和本机回环 HTTP 服务。

```powershell
cargo test --locked -p synra-host --all-features plugins::updates -- --test-threads=1
cargo build --locked -p synra-desktop --features smoke
./scripts/lifecycle.ps1 -AllowMissingTray
```

- [宿主用例](https://github.com/synra-rs/synra/blob/b36c3f3e7193483b7c3af139a82c7047c09913f0/crates/host/src/live/tests/plugins/updates.rs)覆盖四种策略与来源重启回读、拒绝过期草稿、镜像回退、1.9.0 到 1.10.0 的比较、权限差异、错包和错清单、响应途中换源及关机后重新打开资料。
- [Windows 键盘用例](https://github.com/synra-rs/synra/blob/b36c3f3e7193483b7c3af139a82c7047c09913f0/crates/desktop/src/resident/checks/updates.rs)在 860 × 620 英文窗口中完成外部变更、草稿冲突、错误来源定位、关闭后台策略后手动查询、清空并离开。已安装的 1.0.0 保持未授权且停用，页面显示 1.2.0。截图保存在 `target/lifecycle/updates-en.png`、`sources-conflict.png`、`sources-error.png`。
- 后续工作包括桌面后台调度、发现与搜索、下载、完整性与签名校验、审核和更新失败恢复。接入前继续通过[本地包流程](./p2-desktop.md#d4-本地插件管理)升级。外部 HTTPS 镜像、真实代理和 Android 管理界面仍待验证。
