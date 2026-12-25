# P2 · 插件来源、后台策略与签名升级

[本机设置](./p2-desktop.md#d5-本机设置) · [分发设计](../2026-10-14-architecture-and-contracts/16-plugin-distribution.md) · [发布者密钥](./p2-publishers.md) · [阶段验收](./verification.md)

## 用户可见行为

实时模式下按 Ctrl+4 → 插件更新。手动检查时会把选定的插件 ID 发送给已配置的来源。查询元数据、下载审核和确认安装是三次独立操作。安全模式只读。

1. 打开「编辑来源」，按优先级用空格分隔多个地址。npm 使用站点根地址，静态索引使用 `static:` 前缀和目录地址。例如 `https://registry.example.org static:https://cdn.example.org/plugins`。仅显式指定的回环来源允许 HTTP。地址不能携带凭据、查询或片段。
2. Ctrl+S 保存。清空后保存会移除 `plugins.registry`，不会自动连到公共注册表。整组输入与规范化后的文本均限制在 4096 个 UTF-8 字节以内。任一项无效就保留原配置，提示从 1 开始的错误位置。
3. 有未保存修改时，返回设置、按 Esc 或切换页面会提供保存、放弃和继续编辑。确认期间按 Esc 保留草稿并恢复输入焦点。保存失败保留目标页面。收到新快照时，未改动的输入跟随宿主，已修改的输入保留原文并禁止覆盖外部变更。
4. 选择「检查更新」。上次成功结果与当前安装版本和来源绑定，重启后仍可查看。来源声明有新版本时显示目标版本。若附带清单，还会列出新增的能力名称。没有权限提示可能是因为未附带清单。检查失败不会把旧记录改成「已经是最新版」。
5. 已停用且签名有效的插件显示「下载并审核」。运行中的插件先到 Ctrl+3 停用。未签名的旧版本继续使用[本地包](./p2-desktop.md#d4-本地插件管理)升级。密钥吊销后不能继续升级。
6. 桌面切到插件页，下载和验证成功后显示目标版本、当前版本、实际来源、发布者、签名指纹与包内能力。取消会丢弃候选包并保留原授权。确认后原版本被替换，新版本保持停用，必须重新审核权限并启用。
7. 审核期间重新检查、切换来源或吊销密钥时，失效的审核只保留取消入口。即使新检查仍返回同一版本，旧决定也不会自动转移。取消后用最新结果重新下载。

## 从已安装详情检查更新

Ctrl+3 → 已安装 → 选择插件 → 插件更新。此入口只显示选中插件的版本和上次检查结果，不发起手动请求。明确选择「检查更新」才查询该插件。按 Esc 或「返回插件」回到原列表。检查期间插件被重载、替换、撤权或移除，旧入口失效，返回后重新选择。

- 全部插件共用来源。编辑页说明当前后台策略。更改全局策略仍在 Ctrl+4 的更新设置中进行。后台检查独立调度，不随详情页关闭。
- [检查页面](https://github.com/synra-rs/synra/blob/76484d0901ad74ba9f204af20e7bb672401412a6/crates/desktop/src/workspace/updates/manual.rs)持有本次请求。点击「取消检查」或离开更新页会尝试撤回结果。已发出的请求无法收回，正在阻塞的网络读取仍受原超时约束。取消后可能短暂显示「正在取消」，此时再次检查需要等待原任务释放。
- [宿主](https://github.com/synra-rs/synra/blob/76484d0901ad74ba9f204af20e7bb672401412a6/crates/host/src/live/plugins/check.rs)在写入前核对修订号，用[同一个请求标记](https://github.com/synra-rs/synra/blob/76484d0901ad74ba9f204af20e7bb672401412a6/crates/host/src/live/plugins/download/ticket.rs)决定是取消还是接收结果。取消先成功时不写入新结果，原检查记录仍可用。宿主已接收结果时，离页不能撤销已受理的写入。换源和版本变化仍受存储层独立校验。
- [结果列表](https://github.com/synra-rs/synra/blob/76484d0901ad74ba9f204af20e7bb672401412a6/crates/desktop/src/screen/settings/updates/results.rs)按插件 ID 查询选中项。全局设置复用同一视图，顺序匹配已排序的检查结果，避免每次渲染重新构造全量映射。

2026-12-18 在 Windows 执行[双宿主验证](./g4-plugin-windows.md#在原生应用仓库复现)。[回环来源](https://github.com/synra-rs/synra/blob/76484d0901ad74ba9f204af20e7bb672401412a6/crates/desktop/src/smoke/plugins/updates.rs)在取消和离页后才发送响应。验证进入页面不主动请求、只查询所选 ID、取消、错误索引、成功重试、返回原详情。测试插件未签名，显示本地升级提示。该路径没有下载安装。截图包括 `installed-updates.png`、`check-cancelled.png`、`check-failed.png` 和 `check-result.png`。

以下 6 项宿主定向测试通过，覆盖取消后旧记录保留、手动与后台检查竞争、来源切换以及请求期间关闭资料等场景。

```powershell
cargo test --frozen -p synra-host --features registry --lib -- manual_check a_slow_registry a_pending_http_request cancelling_an_upgrade --test-threads=1
```

## 桌面后台策略

选择后立即写入当前资料的 `plugins.auto_update` 并从宿主回读。桌面宿主直接执行策略，无须另启守护进程。配置来源即允许按当前策略向来源发送已安装插件 ID。只想手动检查时先选「关闭」。默认来源为空，安全模式跳过后台任务。

[GPUI 计时任务](https://github.com/synra-rs/synra/blob/96b2e2ac94048439a1d7e9786bd761552ffe9aca/crates/desktop/src/live/host_slot.rs)随资料运行。首次插件列表就绪后开始一轮，每轮结束再等待 5 分钟。隐藏到托盘时继续，重开窗口不重复创建，退出时取消。每轮使用 [Core 调度](https://github.com/synra-rs/synra-core/blob/4814702035a095b9fa9b7fc7831f334679821265/crates/synra-core/src/plugin_updates.rs)选择到期插件。手动和后台检查成功后通常 24 小时内不再查询同一版本和来源。保存新来源后等下轮判断，也可立即手动查询。

| 选择 | 配置值 | 桌面行为 |
| --- | --- | --- |
| 关闭 | `never` | 跳过后台检查，仍可手动查询 |
| 仅通知 | `notify-only` | 默认选项。仅获取元数据，设置入口显示「插件有更新」，不下载包体 |
| 自动小版本 | `auto-minor` | 允许通过安全审核的补丁和次版本更新 |
| 自动全部 | `auto-all` | 允许的版本范围扩展到主版本。发布者信任、签名、吊销和能力审核仍适用 |

### 自动升级

1. [宿主调度](https://github.com/synra-rs/synra/blob/96b2e2ac94048439a1d7e9786bd761552ffe9aca/crates/host/src/live/plugins/scheduled.rs)按插件顺序检查，同一资料只允许一轮。手动检查和下载优先。有待审核的候选包时跳过后台任务。中途关闭、换源或修改插件后，旧请求不能继续切换镜像、写回结果或安装。
2. 自动策略仅为已信任发布者且元数据未声明新增权限的插件尝试下载。下载与手动审核复用同源检查、大小限制、摘要和签名验证。[Core 准入](https://github.com/synra-rs/synra-core/commit/4814702035a095b9fa9b7fc7831f334679821265)比较已安装清单与数据库原文，核对原签名指纹、实际包内权限与更新幅度。即使来源未提供清单也不能静默扩大授权。
3. [实例替换](https://github.com/synra-rs/synra/blob/96b2e2ac94048439a1d7e9786bd761552ffe9aca/crates/host/src/live/plugins/scheduled/replacement.rs)由插件管理线程串行处理。更新运行中的插件时，先迁移、关闭旧页面和指针会话，再停用旧组件。提交前再次核对策略、吊销、授权与检查序号。按实际提交的版本和授权恢复运行，写入失败时尝试重新运行旧版。原先停用的插件不自动启动。
4. 同一候选自动安装失败，前两次分别在 30、60 分钟后到期，第三次后回到日常检查。取消、策略变化或新检查取代旧检查时不为旧任务追加重试。索引请求失败保留上次成功记录，下轮仍到期时再试。

## 职责与并发

- [GPUI 编辑器](https://github.com/synra-rs/synra/blob/b66444071d85593cd2da3f9f20f8c0f148559a12/crates/desktop/src/workspace/updates.rs)使用统一的 `TextField`、焦点和离开确认机制。清空来源是有效操作，组合输入和超限输入不能当作清空。无效草稿在发命令前被拒绝，不产生插件运行失败事件。
- [宿主配置](https://github.com/synra-rs/synra/blob/b66444071d85593cd2da3f9f20f8c0f148559a12/crates/host/src/live/plugins/updates.rs)复用 `synra-registry` 解析和规范化来源。插件管理线程串行写入，保存前对比原始配置基线。切换策略与保存来源相互独立。渲染期间只读取快照。
- [检查任务](https://github.com/synra-rs/synra/blob/b66444071d85593cd2da3f9f20f8c0f148559a12/crates/host/src/live/plugins/check.rs)由桌面启用 `synra-host/registry`。同一宿主的手动检查与下载共用互斥锁，繁忙时立即返回。调用方在后台执行网络请求，不持有数据库锁、插件管理线程或资料租约。`synra-fetch` 只允许目标主机，关闭重定向，每份索引最多 8 MiB。
- npm 查询路径为 `/@acme%2Fnote`，静态目录下为 `/@acme/note.json`。请求失败、响应无法解析、404、408、429 或 5xx 时可按序尝试下一个来源。可解析文档的包名或候选清单身份不符时终止，不用其他来源掩盖错误。版本判断使用 `Packument::latest_upgrade`。
- 每次请求前重新检查来源及插件状态。返回后由插件线程核对插件修订，存储层按安装版本、来源原文和请求序号决定是否写入。关机后仍在等待的 HTTP 响应不能写回。离开页面不保证中断已经发出的网络请求。

## 从手动候选到安装

1. [下载任务](https://github.com/synra-rs/synra/blob/b66444071d85593cd2da3f9f20f8c0f148559a12/crates/host/src/live/plugins/download.rs)核对插件修订、已停用状态、密钥、检查序号和目标版本。重新获取元数据，只接受仍指向该版本的最新记录。首次检查保留版本与权限提示，下载时以新取回的摘要为准。签名及包内清单决定实际审核内容。
2. npm 包通过来源的同源规则解析。静态包以索引文件为基准解析相对地址。两种格式均拒绝跨协议、跨主机或跨端口下载，不跟随重定向。包体上限 64 MiB。镜像回退仅用于查找元数据，包下载失败或摘要不符后终止。
3. [Core 解包](https://github.com/synra-rs/synra-core/blob/ecd22c4ba69975d45d710bfa33ed9d84364bacd6/crates/synra-core/src/install/package.rs)先校验压缩字节的 SRI 摘要，再在独立临时目录解包。[签名审核](https://github.com/synra-rs/synra-core/blob/ecd22c4ba69975d45d710bfa33ed9d84364bacd6/crates/synra-core/src/install/review.rs)沿用本地包验证和替换逻辑，额外拒绝未签名的注册表包。升级必须提高版本且保持发布者 ID 和指纹。宿主核对所选插件、版本及可选的内嵌清单，拒绝声明与实际内容不一致的包。
4. [安装确认](https://github.com/synra-rs/synra/blob/b66444071d85593cd2da3f9f20f8c0f148559a12/crates/host/src/live/plugins/packages.rs)只接受对应审核请求，并再次确认检查记录有效。Core 保留已审核字节，用户确认前不写入安装目录。注册表安装在 `source.json` 保存来源站点或目录与类型，避免记录临时路径或下载查询参数。成功、拒绝与取消后回收临时文件。

## 2026-12-18 验证

在原生仓库中执行下列命令。测试只使用临时资料和本机回环 HTTP 服务。

```powershell
cargo test --locked -p synra-host --all-features plugins::updates -- --test-threads=1
cargo build --locked -p synra-desktop --features smoke
./scripts/lifecycle.ps1 -AllowMissingTray
```

- [宿主用例](https://github.com/synra-rs/synra/blob/b66444071d85593cd2da3f9f20f8c0f148559a12/crates/host/src/live/tests/plugins/updates.rs)覆盖四种策略与来源重启回读、拒绝过期草稿、镜像回退、1.9.0 到 1.10.0 的比较、权限差异、错包和错清单、响应途中换源及关机后重新打开资料。
- [Windows 键盘用例](https://github.com/synra-rs/synra/blob/b66444071d85593cd2da3f9f20f8c0f148559a12/crates/desktop/src/resident/checks/updates.rs)在 860 × 620 英文窗口中完成外部变更、草稿冲突、错误来源定位、关闭后台策略后手动查询、清空并离开。先检查已安装的 1.0.0，下载并审核 1.2.0，再次检查使审核失效，取消后仍是 1.0.0。重新下载并确认后，1.2.0 处于待授权状态，`device:list` 未授予。截图见 `target/lifecycle/` 下的 `updates-en.png`、`upgrade-en.png`、`upgrade-stale.png` 和 `upgraded-en.png`。
- [签名升级回归](https://github.com/synra-rs/synra/blob/b66444071d85593cd2da3f9f20f8c0f148559a12/crates/host/src/live/tests/plugins/updates/download.rs)使用真实的签名组件和临时 npm、静态 HTTP 来源。覆盖取消、重新授权、重放确认、下载期间换源、审核后换源、缺少或损坏摘要、无效签名、错误插件和版本、同一主机不同端口。重启后回读真实来源。
- [后台更新回归](https://github.com/synra-rs/synra/commit/96b2e2ac94048439a1d7e9786bd761552ffe9aca)使用 GPUI 虚拟时钟、临时资料和回环来源。覆盖计时任务唯一性和退出、关闭后不访问备用源、手动检查优先、仅通知跨重启、运行中升级、未声明的新增权限、提交失败恢复和重试。外部 HTTPS 镜像、代理环境及 Android 管理界面待验证。

```powershell
cargo test --frozen -p synra-host --features registry --lib -- 'plugins::updates::' download::ticket --test-threads=2
cargo test --frozen -p synra-desktop --features smoke -- host_slot::tests --test-threads=1
```

## 下载中取消

[App 1f9b177](https://github.com/synra-rs/synra/commit/1f9b177c5635868f141c341b63f1dfd98db88b7f) 的[首次安装](./p2-discovery.md)与升级使用同一流程。插件页显示正在下载的插件 ID，点击「取消下载」或按 Esc 后等待任务退出。切换页面保留下载，销毁工作区撤回请求。若已经进入安装审核，使用审核页的取消操作。

1. [Core aa74399](https://github.com/synra-rs/synra-core/commit/aa743999c81cbfbffdda1125d6e5b27f4cf2ca12) 在网络请求前和读取响应的各块之间检查取消。已有的单次阻塞调用仍须返回或超时，解包和编译中的取消在阶段交界处生效。等待期间保留并发名额，避免重复操作堆积。
2. 每次下载都持有独立的 `DownloadTicket`。插件工作线程接纳审核和前台撤回只有一个可以成功。下载中取消不会新增安装审核，也不改变旧版本或授权。重试使用新票据。
3. 本次定向测试通过。Core 的 14 项覆盖读取上限、取消和重试等行为，宿主的 14 项覆盖首次安装读取元数据时取消、升级包请求途中取消、来源变化、关机和签名校验等场景。GPUI 测试窗口验证 Esc、旧回调隔离和销毁窗口。未重跑完整 Windows 生命周期或外部网络测试。

第一条命令在 Core 仓库运行，后两条在应用仓库运行。

```powershell
cargo test --locked -p synra-fetch --lib -- tests::limits tests::response_shapes
cargo test --locked -p synra-host --features registry --lib -- plugins::updates:: download::ticket
cargo test --locked -p synra-desktop --features smoke -- escape_and_window_close_withdraw
```

## 安装中断恢复

[Core 6097a67](https://github.com/synra-rs/synra-core/commit/6097a67aef9a5d276c56b12f293ee9f0024f0466) 在启动时处理安装目录和 SQLite 记录之间的中断。[原生宿主 38b473a](https://github.com/synra-rs/synra/commit/38b473a6cc37f1614020e88daa87140bccbdbb8b) 持有资料锁，先核对再加载。守护进程在清理孤立目录之前处理。恢复不新增权限，也不改变[安全模式](./p2-recovery.md)。

| 中断位置 | 下次启动的处理 |
| --- | --- |
| 首次安装目录已经就位，数据库还没有记录 | 与 `.install-staging/install-*.json` 中的清单逐字核对。匹配才隔离未提交目录，允许重新选包审核。遇到不一致保留现场，目录发现不会替它建档 |
| 首次安装已入库，临时清单还在 | 只清理临时清单，保留正式目录 |
| 升级时旧目录已移走，或新目录刚就位 | 用已提交的清单及 Wasm 摘要核对旧版备份。必要时先隔离尚未提交的同 ID 目录，再恢复旧版 |
| 升级已入库，备份还在 | 核对正式目录与当前记录，匹配才移除同一插件的备份。若无法确认，保留备份并报告失败 |

卸载期间被中断的目录按[卸载与重启恢复](./p2-installed.md#卸载与重启恢复)处理。数据库是否已提交删除决定恢复方向。

隔离目录位于资料目录下的 `.install-staging/uncommitted-*/package`，不参与插件扫描，保留供排查。没有自动清理这些隔离文件。重试不会覆盖或删除待恢复的备份。

在临时资料中先复现旧实现重试时删掉唯一组件的故障，再验证修复。Core 13 项安装与校验测试、宿主 4 项启动与安全模式测试通过。重启用例验证授权版本按原身份恢复，首次安装重试仍需授权。另测了备份损坏和无关记录损坏。守护进程通过编译检查。以上测试通过构造中断现场验证。

[Core 718cd3b](https://github.com/synra-rs/synra-core/commit/718cd3b70acf391b8cdd2232b149d4ebb5fde4a1) 新增磁盘 SQLite 与真实子进程回归。首次安装在新目录就位、事务提交后分别强制结束进程。升级在旧目录移走、新目录就位和事务提交后三处强制结束。每次重启后连续恢复两遍，核对版本、组件摘要、发布者记录和授权状态。

测试复现了首次安装已提交却缺失发布者的故障。现在安装、升级和签名目录发现共用版本写入。版本、签名密钥的首次记录与授权变更在同一事务内提交。首次出现的密钥仅记为已见，已有决定不变。若写入密钥失败，首次安装与升级均回滚。[原生应用 d6b720b](https://github.com/synra-rs/synra/commit/d6b720bcbb81c2dc76a7049e7847c9fb8f42f042) 已同步 Core 版本。

本轮验证通过存储 15 项、Core 32 项、宿主 30 项和 GPUI 2 项定向测试。写入权限拒绝和部分写入后磁盘已满由仅测试构建启用的故障注入复现，验证清除残缺文件并允许原包重试。进程强制终止不涵盖突然断电。真实限额卷、受限账户仍待验证。

```powershell
# Core
cargo test --locked -p synra-core --lib -- install::tests::recovery install::tests::installation install::contract_tests::native_view plugin::tests::outcomes::both_hosts
cargo test --frozen -p synra-store --lib -- sqlite::versions:: sqlite::replacement:: sqlite::publishers::
cargo test --frozen -p synra-core --lib -- install::automatic::tests:: install::tests::recovery install::tests::installation plugin::tests::discovery plugin::tests::outcomes::both_hosts --test-threads=2
# 原生应用
cargo test --frozen -p synra-host --features registry --lib -- plugins::updates:: plugins::recovery:: plugins::publishers:: download::ticket --test-threads=2
```
