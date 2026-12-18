# P2 · 已安装插件的搜索和键盘导航

[桌面页面](./desktop-pages.md) · [插件管理](./p2-desktop.md#d4-本地插件管理) · [发现与首次安装](./p2-discovery.md) · [来源与升级](./p2-updates.md)

## 在本机定位插件

实时模式下按 Ctrl+3 进入插件页。已安装和发现是两个入口，沿用原桌面插件页的分类含义。已安装列表读本机插件清单，搜索不访问注册表，也不启动插件。

1. 按 Ctrl+F 聚焦当前入口的搜索框。已安装列表可输入名称、完整 ID 或其中一段、发布者 ID、清单描述。最多输入 256 个 UTF-8 字节。忽略首尾空白和大小写，按连续子串匹配。
2. 选择「全部」「待授权」或「运行中」。待授权表示本机尚未授予该版本运行许可，运行中表示实例已在宿主中激活。已授权但停用的插件在「全部」中可见。过滤条件与搜索词同时生效。
3. 在搜索框或列表中按 ↑↓ 循环切换匹配项。Enter 把焦点移入列表，Tab 进入右侧详情的操作。选择只改变当前详情，不会启用插件、授权、发送消息或执行插件按钮。
4. 在列表中按 Esc 返回搜索框。输入框有文字时按 Esc 清空文字，保留状态筛选。再按 Esc 清除筛选。没有匹配结果时也可点击「清除筛选」。输入法组合期间窗口不接管 Enter 和切页快捷键。
5. 打开发现页后，Ctrl+F 聚焦远程查询框。按 Esc 或点击「返回已安装」回到本地搜索框，两处查询分别保留。切换到其他主页面再回来也保留筛选。显式确认安装或从设置进入签名升级时，清除本地筛选并定位目标 ID。

## 数据变化时的选择规则

| 场景 | 行为 |
| --- | --- |
| 首次读取或用户主动改变条件 | 如果当前 ID 仍可见就继续选中，否则可以显示首个匹配项。 |
| 列表重排、标题相同 | 以完整 ID 识别插件，行内同时显示标题、ID 和状态。 |
| 宿主刷新时卸载当前项，或状态变化使其离开结果 | 清除当前详情，保留输入和筛选。旧行点击和此时的 Enter 都不能打开相邻项。使用方向键或点击重新选择。 |
| 授权、更新、撤销或卸载 | 界面请求携带插件 ID 和权限修订号。宿主再次校验，拒绝过期请求。包审核另有一次性请求 ID。 |

[Host 清单投影](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/host/src/live/plugins/catalog.rs)提供描述与当前权限状态。[桌面订阅](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/live.rs)比较共享的插件目录快照，同一目录下的设备和传输更新不会重建搜索索引。[索引模型](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/model/installed.rs)保存规范化的检索文本和匹配行索引，查询改变时扫描本地集合。[列表视图](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/screen/plugins/installed.rs)通过 GPUI 的 `uniform_list` 按可见范围构建行，使用统一的列表焦点和滚动句柄。[交互层](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/workspace/installed.rs)处理输入、组合状态、快捷键、滚动和点击时的身份复核。

## 验收记录

- `cargo test --locked -p synra-desktop --all-features model::installed` 覆盖大小写、中文检索、空结果、循环选择、刷新重排、状态变化和删除后重新选择。
- Windows 使用 `cargo build --locked -p synra-desktop --features smoke` 和 `./scripts/lifecycle.ps1`。[键盘回归](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/resident/checks/installed.rs)在临时资料安装两个标题同为 Notes 的签名包，模拟输入法组合，检查筛选、发现页往返、刷新、卸载与旧点击。860 × 620 窗口截图保存在 `target/lifecycle/installed-filter.png`、`installed-empty.png` 和 `installed-removed.png`。无 Explorer 时可添加 `-AllowMissingTray`，托盘功能另验。
- [插件回环测试](https://github.com/synra-rs/synra/blob/945297564fb61156409319cd10f260f9ea4791c5/crates/desktop/src/smoke/plugins.rs)通过实际 Tab 导航到列表焦点，再从详情区依次定位控件。Starter、Hotkey、往返示例和独立 CLI 模板都走此路径。Hotkey 在模拟系统接口上记录按键，不向真实前台应用发送快捷键。
- 真实系统输入法、读屏软件和超大插件目录下的延迟还需实测。这里验证的是插件页内的搜索，从其他页面定位插件的验证见[窗口级全局搜索](./p2-search.md)。
