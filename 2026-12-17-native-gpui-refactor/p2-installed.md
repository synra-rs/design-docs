# P2 · 已安装插件的搜索和键盘导航

[桌面页面](./desktop-pages.md) · [插件管理](./p2-desktop.md#d4-本地插件管理) · [发现与首次安装](./p2-discovery.md) · [来源与升级](./p2-updates.md)

## 在本机定位插件

实时模式下按 Ctrl+3 进入插件页。已安装和发现是两个入口，沿用原桌面插件页的分类含义。已安装列表读本机插件清单，搜索不访问注册表，也不启动插件。

1. 按 Ctrl+F 聚焦当前入口的搜索框。已安装列表可输入名称、完整 ID 或其中一段、发布者 ID、清单描述。最多输入 256 个 UTF-8 字节。忽略首尾空白和大小写，按连续子串匹配。
2. 选择「全部」「待授权」或「运行中」。待授权表示本机尚未授予该版本运行许可，运行中表示实例已在宿主中激活。已授权但停用的插件在「全部」中可见。过滤条件与搜索词同时生效。
3. 在搜索框或列表中按 ↑↓ 循环切换匹配项。Enter 把焦点移入列表，Tab 进入右侧详情的操作。选择只改变当前详情，不会启用插件、授权、发送消息或执行插件按钮。
4. 在列表中按 Esc 返回搜索框。输入框有文字时按 Esc 清空文字，保留状态筛选。再按 Esc 清除筛选。没有匹配结果时也可点击「清除筛选」。输入法组合期间窗口不接管 Enter 和切页快捷键。
5. 打开发现页后，Ctrl+F 聚焦远程查询框。按 Esc 或点击「返回已安装」回到本地搜索框，两处查询分别保留。切换到其他主页面再回来也保留筛选。从设置进入签名升级时会定位升级目标。首次安装只在宿主确认成功且新目录包含该插件后清除本地筛选并定位详情。

## 安装审核与启停确认

- 桌面安装或升级审核中按 Esc，宿主收到对应请求的取消决定。已过期的审核仍可取消。按住 Esc 不会连续撤销后续请求。若正在远程控制，Esc 优先停止控制。文件选择器打开时由系统处理取消。
- [提交安装](https://github.com/synra-rs/synra/commit/43dfdd134bb4e520bc1b2e3b77abf2358c0fbb15)后，命令回执与插件目录更新可能先后抵达。成功回执先到时隐藏原确认按钮直至目录不再显示这次审核，防止重复提交。取消或写入失败保留发现页和搜索条件。升级失败后可核对当前版本，处理冲突后重新选包。
- 启用前先审核权限。即使没有额外能力，也要明确允许运行。点击「启用」或「停用」后再次确认，可点「取消」或按 Esc 返回。启用后下次常规启动可以自动加载。停用会关闭插件窗口和控制会话，保留授权及本地数据。需要撤销运行许可时选择「撤销权限」。点击最终确认后不再提供中途取消。
- [桌面回归](https://github.com/synra-rs/synra/blob/e92712c4e70e6e7e05c28b5c8dae832951728325/crates/desktop/src/live/surface_tests/packages.rs)使用真实宿主、临时资料和 GPUI 测试窗口。未签名包覆盖零能力授权、Esc、旧请求、首次写入和升级目录冲突、恢复重试。损坏已安装的 Wasm 后启用失败，保持停用与原授权。还原后重新启用，过期的停用请求不会停止新实例。
- [签名包回归](https://github.com/synra-rs/synra/blob/e92712c4e70e6e7e05c28b5c8dae832951728325/crates/desktop/src/live/surface_tests/packages/registry.rs)从本机 HTTP 测试源发现插件。首次包体与摘要不符，第二次进入审核后取消，第三次从同一结果重新下载并安装。核对签名指纹后通过键盘授权、启用，发布者信任仍为未决定。两组共 4 个用例，可运行 `cargo test --frozen -p synra-desktop --features smoke -- live::surface_tests::packages:: --test-threads=1`。真实系统选择器和外部注册表另验。

## 数据变化时的选择规则

| 场景 | 行为 |
| --- | --- |
| 首次读取或用户主动改变条件 | 如果当前 ID 仍可见就继续选中，否则可以显示首个匹配项。 |
| 列表重排、标题相同 | 以完整 ID 识别插件，行内同时显示标题、ID 和状态。 |
| 宿主刷新时卸载当前项，或状态变化使其离开结果 | 清除当前详情，保留输入和筛选。旧行点击和此时的 Enter 都不能打开相邻项。使用方向键或点击重新选择。 |
| 授权、重载、更新、撤销或卸载 | 界面请求携带插件 ID 和权限修订号。宿主再次校验，拒绝过期请求。包审核另有一次性请求 ID。 |

[Host 清单投影](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/host/src/live/plugins/catalog.rs)提供描述与当前权限状态。[桌面订阅](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/live.rs)比较共享的插件目录快照，同一目录下的设备和传输更新不会重建搜索索引。[索引模型](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/model/installed.rs)保存规范化的检索文本和匹配行索引，查询改变时扫描本地集合。[列表视图](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/screen/plugins/installed.rs)通过 GPUI 的 `uniform_list` 按可见范围构建行，使用统一的列表焦点和滚动句柄。[交互层](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/workspace/installed.rs)处理输入、组合状态、快捷键、滚动和点击时的身份复核。

在详情中选择[插件更新](./p2-updates.md#从已安装详情检查更新)可单独查看该插件的上次检查结果。按 Esc 返回原列表和筛选。重载只读取已安装文件，更新会核对来源提供的版本。

## 重载已启用插件

在「插件 → 已安装」选择已授权且已启用的插件，点击「重载」。[确认区](https://github.com/synra-rs/synra/blob/72a25099751eedfedbc14e18e58c2fb43bafa724/crates/desktop/src/screen/plugins/decisions.rs)提示未保存的内容会丢失。直接按 Enter 不会执行，Esc 或「取消」保留当前会话。安全模式下禁用重载。已停用的插件仍需走启用流程。

[宿主](https://github.com/synra-rs/synra/blob/72a25099751eedfedbc14e18e58c2fb43bafa724/crates/host/src/live/plugins/runtime.rs)先核对插件 ID 和授权修订号。在排除并发派发的情况下推进修订号，写入失败保留原会话。写入成功后释放旧页面和实例，结束该插件的指针控制，再通过与冷启动相同的 Core 入口校验本地清单、授权、组件摘要和吊销状态。过程不访问更新源，不改变安装版本，不自动重开窗口。

| 情况 | 可见结果 |
| --- | --- |
| 成功 | 显示「插件已重载」，保留本地数据、授权与收藏。重新打开时创建新会话，旧点击和迟到的读取结果失效。 |
| 组件摘要不符 | 显示加载失败，旧实例不可调用。在「全部」中可看到错误。恢复已审核的原文件后可重试，不接受新文件替换已批准的版本。 |
| 版本已吊销 | Core 会停用该版本。重载不能绕过吊销，也不会重新授权。 |
| 确认期间发生其他管理操作 | 所选插件修订变化时关闭过期确认。延迟送达的旧命令仍由宿主拒绝。 |

**2026-12-18 定向验证**。在原生应用仓库构建真实 SDK 测试组件，运行 [Windows 定向脚本](https://github.com/synra-rs/synra/blob/72a25099751eedfedbc14e18e58c2fb43bafa724/scripts/windows-plugin-tests.ps1)，桌面 12 项和宿主 7 项通过。另用 `cargo test --frozen -p synra-host recovery_preserves_consent` 检查安全模式。无需全量测试。

- [宿主测试](https://github.com/synra-rs/synra/blob/72a25099751eedfedbc14e18e58c2fb43bafa724/crates/host/src/live/tests/plugins/roundtrip/views.rs)同时打开两个插件，重载其中一个，另一个原有按钮仍可操作。另测篡改组件、拒绝加载、恢复和重试。
- [GPUI 测试](https://github.com/synra-rs/synra/blob/72a25099751eedfedbc14e18e58c2fb43bafa724/crates/desktop/src/live/surface_tests/lifecycle.rs)在首次轮询前排入变更，验证旧窗和订阅释放、过期确认失效及重新打开。确定性调度器不接收外部 Wasm 线程唤醒。
- [双宿主运行](./g4-plugin-windows.md#在原生应用仓库复现)使用 Windows 隐藏原生窗口。[窗口用例](https://github.com/synra-rs/synra/blob/72a25099751eedfedbc14e18e58c2fb43bafa724/crates/desktop/src/smoke/plugins/surface.rs)在完成绘制后从主窗重载，验证独立插件窗通过订阅关闭。随后用键盘验证取消和确认，检查 `reload-confirm.png` 和 `reloaded.png`。可见桌面的系统焦点仍需实测。

## 卸载与重启恢复

先停用，再在插件详情中选择「卸载」。直接按 Enter 不会确认。按 Esc 或点击「取消」，原安装、授权与收藏不变。明确确认会删除该插件的安装记录、权限和本地数据。发布者信任记录保留，审计历史按宿主的保留策略清理。

[Core 的卸载操作](https://github.com/synra-rs/synra-core/blob/bfd9e7de77489d004eca15243af0f31127be2e11/crates/synra-core/src/install/recovery/removal.rs)在资料独占期间检查停用状态和目录归属，将安装目录移到同一资料下的 `.install-staging/removing-<规范化插件名>`，再删除数据库记录。[启动恢复](https://github.com/synra-rs/synra-core/blob/bfd9e7de77489d004eca15243af0f31127be2e11/crates/synra-core/src/install/recovery.rs)在加载插件前处理未完成的目录。

| 中断位置或异常 | 处理方式 |
| --- | --- |
| 目录已移走，但数据库仍有安装记录 | 检查包归属后移回空缺的原位置。原授权、停用状态和插件数据保留。 |
| 数据库已提交删除，暂存副本尚在 | 验证暂存目录与清单身份后清理，不恢复已卸载的插件。未处理完时阻止同 ID 重装。 |
| 原位置已有其他内容、目录是链接或暂存包身份无法核对 | 保留现场，不覆盖目录，不自动删除无法确认归属的文件。冲突可能需要人工排查。 |
| 卸载提交后文件或收藏清理失败 | [宿主](https://github.com/synra-rs/synra/blob/249830fd743617fcc22da39f30004972a32e2849/crates/host/src/live/plugins/packages.rs)区分卸载失败与已卸载后清理失败。下次启动会尝试处理可识别的暂存副本。新装同 ID 插件会先移除旧收藏。 |

### 2026-12-18 卸载验证

- [Core 定向测试](https://github.com/synra-rs/synra-core/blob/bfd9e7de77489d004eca15243af0f31127be2e11/crates/synra-core/src/install/tests/removal.rs)覆盖提交两侧、路径冲突、包归属不符、拒绝卸载启用项及重试。[真实子进程测试](https://github.com/synra-rs/synra-core/blob/bfd9e7de77489d004eca15243af0f31127be2e11/crates/synra-core/src/install/automatic/tests/interruption.rs)在两处强制结束使用磁盘 SQLite 的测试进程。连续恢复两次，核对安装版本、组件摘要、授权、本地数据及发布者信任。
- [宿主重启测试](https://github.com/synra-rs/synra/blob/249830fd743617fcc22da39f30004972a32e2849/crates/host/src/live/tests/plugins/recovery.rs)构造卸载未提交的现场。重启后仍为已授权且停用。模拟目录占用时分别核对中英文提示，清除测试占用后可重试。
- [Windows 双宿主用例](https://github.com/synra-rs/synra/blob/249830fd743617fcc22da39f30004972a32e2849/crates/desktop/src/smoke/plugins/home.rs)从已停用的收藏进入插件详情，走键盘取消、冲突、重试和确认路径。卸载后旧收藏点击失效。仅使用临时资料与隐藏窗口，未对用户插件执行卸载。

```powershell
# Core 仓库
cargo test --frozen -p synra-core --lib -- install::tests::removal install::tests::recovery interrupted_uninstall --test-threads=1
# 原生应用仓库
cargo test --frozen -p synra-host --lib interrupted_uninstall
```

## 插件页面重复打开

[原生应用 62e83a8](https://github.com/synra-rs/synra/commit/62e83a817e3718486b9ce2840bcfb4151998506b) 的首页收藏和插件详情共用同一个打开入口。切换焦点、释放编辑状态之前，先核对当前页面、所选插件修订、运行状态和页面声明。打开请求在途时不重复排队。已有会话时，迟到的点击不重建页面。首帧到达时再核对选择和会话，离开页面会撤回加载请求。无界面插件继续在后台处理获准的事件。

上面是主窗内嵌版本的历史验证。当前实现已移至[独立插件窗](./g4-plugin-windows.md)。主窗保留插件详情和管理操作，关闭插件窗后可以从原位置重开。再次打开已有插件会请求系统激活该窗。下列结果对应改造前的提交。

在原生应用仓库使用已构建的 SDK 组件。缺少组件时先运行 `./scripts/roundtrip.ps1 -GuestOnly`。

```powershell
$env:SYNRA_ROUNDTRIP_WASM = (Resolve-Path fixtures/roundtrip/dist/plugin.wasm).Path
cargo test --frozen -p synra-desktop --features smoke -- live::surface_tests live::settings_tests --include-ignored --test-threads=1
cargo test --frozen -p synra-host --features registry --lib -- plugins::roundtrip::views:: --include-ignored --test-threads=1
```

- GPUI 共 5 项通过，含 3 项共用测试窗口的设置回归。真实 Wasm 计数器点击一次后，将已返回的页面交给测试工作区。重复打开不会重置计数，原控件仍可用。另测首帧前连续打开后离页、旧点击和无界面插件。
- 宿主 4 项通过。真实插件线程独立验证拒绝重复会话、撤权、组件陷阱、无效绑定与旧回调。GPUI 确定性调度器不接受插件线程跨线程唤醒，因此两层分别验证。

## 验收记录

- `cargo test --locked -p synra-desktop --all-features model::installed` 覆盖大小写、中文检索、空结果、循环选择、刷新重排、状态变化和删除后重新选择。
- Windows 使用 `cargo build --locked -p synra-desktop --features smoke` 和 `./scripts/lifecycle.ps1`。[键盘回归](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/resident/checks/installed.rs)在临时资料安装两个标题同为 Notes 的签名包，模拟输入法组合，检查筛选、发现页往返、刷新、卸载与旧点击。860 × 620 窗口截图保存在 `target/lifecycle/installed-filter.png`、`installed-empty.png` 和 `installed-removed.png`。无 Explorer 时可添加 `-AllowMissingTray`，托盘功能另验。
- [插件回环测试](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/smoke/plugins.rs)通过实际 Tab 导航到列表焦点，再从详情区依次定位控件。Starter、Hotkey、往返示例和独立 CLI 模板都走此路径。Hotkey 在模拟系统接口上记录按键，不向真实前台应用发送快捷键。
- 真实系统输入法、读屏软件和超大插件目录下的延迟还需实测。这里验证的是插件页内的搜索，从其他页面定位插件的验证见[窗口级全局搜索](./p2-search.md)。
