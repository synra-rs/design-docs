# P2 · 窗口级全局搜索

在实时主窗中，用户可从任意主页面定位设备、已安装插件、页面或设置。查询只读取本机已有的宿主快照，不向设备或插件市场发请求。需要从来源查找新包时，进入[发现插件](./p2-discovery.md)。

## 键盘和鼠标

1. 点击顶栏「搜索」，或按 Ctrl+K（macOS 用 ⌘K）。焦点在文本输入框外时也可按 `/`。设备搜索、插件输入和来源编辑中的斜杠可正常输入。演示与只读快照模式保留原有设备搜索。
2. 留空时列出页面与可用设置。输入文字后依次匹配已安装插件、设备、页面和设置。查询上限为 256 个 UTF-8 字节，忽略首尾空白和大小写。中文界面也可输入 `diagnostics`，英文界面也可输入「运行诊断」。
3. 用 ↑↓ 或 Tab、Shift+Tab 循环选择，Enter 或点击结果前往。Ctrl+Backspace 或「清空」清除查询。Esc 或点击遮罩关闭并尽量恢复之前的焦点。输入法组合期间由输入框处理按键。
4. 插件列表加载失败时，页面、设备与设置仍可搜索。按 F5 或点击「重试」重新读取本机插件目录。重试成功后若原选择已失效，先重新选中，再按 Enter。

## 跳转结果

| 目标 | 匹配依据 | 进入后的状态 |
| --- | --- | --- |
| 设备 | 名称、平台、设备 ID | 清除设备页的本地查询与筛选，滚动到对应设备。显示在线、离线或屏蔽状态，配对仍需明确操作 |
| 插件 | 名称、ID、发布者、描述 | 显示 ID 和版本以区分同名插件。进入[已安装列表](./p2-installed.md)，清除该列表的筛选并选中目标。不会自动运行插件 |
| 页面 | 首页、设备、插件、本机设置的中英文名称 | 切换主页面并聚焦页面入口 |
| 设置 | 本机名称、主题与语言、发布者密钥、插件更新与来源、[审计保留天数](./p2-audit.md)、运行诊断、Windows 系统入口 | 打开对应编辑器、子页或设置主页。启动参数指定设备名时隐藏改名入口，系统入口仅在具备对应控制器时列出 |

名称、审计保留天数或来源有未保存修改时，沿用设置的保存、放弃和继续编辑流程。选择继续编辑会取消跳转。保存成功或放弃后重新检查目的地。保存失败时保留草稿。目标已消失或版本已更换时提示重新搜索，不自动打开同名结果。

## 实现边界

- [搜索模型](https://github.com/synra-rs/synra/blob/10b9f4f15924d8fe8396c0dac20db9225f38ccae/crates/desktop/src/model/search.rs)只描述导航目标，复用设备和已安装插件的检索字段。页面内的筛选不影响全局查找。[结果视图](https://github.com/synra-rs/synra/blob/10b9f4f15924d8fe8396c0dac20db9225f38ccae/crates/desktop/src/screen/search.rs)用 GPUI 的 `uniform_list` 构建可见行，设备和插件的源行号只供绘制。
- [窗口状态](https://github.com/synra-rs/synra/blob/10b9f4f15924d8fe8396c0dac20db9225f38ccae/crates/desktop/src/workspace/search.rs)在打开、输入改变和[快照刷新](https://github.com/synra-rs/synra/blob/10b9f4f15924d8fe8396c0dac20db9225f38ccae/crates/desktop/src/live.rs)时更新结果代次。结果绘制前按下的 Enter 立即作废。关闭后重开相同查询也不会接受旧点击。同一查询下按稳定身份保留选择，目标消失后清空选择。
- [跳转逻辑](https://github.com/synra-rs/synra/blob/10b9f4f15924d8fe8396c0dac20db9225f38ccae/crates/desktop/src/workspace/search/route.rs)重新读取宿主快照，核对宿主实例和设备 ID、状态或插件版本标识。设备最近发现时间和传输进度变化不阻止导航。已有配对邀请、远程指针会话、授权或安装审核等交互时限制打开搜索。收到配对邀请时关闭面板，已转移给新提示的焦点不再回退。
- 搜索功能归桌面宿主，沿用共享输入组件、主题和语言。无需新增 Core 接口、插件权限或 Wasm 导出。

## R05 复测记录

1. 在原生应用仓库运行 `cargo test --locked -p synra-desktop --all-features model::search`，覆盖双语、无结果、循环切换、同名设备重排和删除。
2. Windows 运行 `cargo build --locked -p synra-desktop --features smoke`，再运行 `./scripts/lifecycle.ps1`。[窗口测试](https://github.com/synra-rs/synra/blob/10b9f4f15924d8fe8396c0dac20db9225f38ccae/crates/desktop/src/resident/checks/search.rs)使用临时资料和两个名为 Notes 的签名包。验证旧点击、输入法组合、焦点恢复和放弃草稿。仅对窗口中的插件快照注入加载失败，再从真实宿主重试。[卸载测试](https://github.com/synra-rs/synra/blob/10b9f4f15924d8fe8396c0dac20db9225f38ccae/crates/desktop/src/resident/checks/installed.rs)在面板打开时移除所选插件。[保存测试](https://github.com/synra-rs/synra/blob/10b9f4f15924d8fe8396c0dac20db9225f38ccae/crates/desktop/src/resident/checks/updates.rs)确认保存来源后自动进入发布者密钥页。
3. 在 `target/lifecycle` 下查看 `global-search.png`、`global-plugins.png`、`global-retry.png`。本轮检查了 860 × 620 的深色窗口。当前环境使用 `-AllowMissingTray`，Explorer 托盘注册未验证。
4. 按原生仓库 README 准备回环测试包后运行 `cargo run --locked -p synra-desktop --features smoke -- --smoke-pair`。[配对测试](https://github.com/synra-rs/synra/blob/10b9f4f15924d8fe8396c0dac20db9225f38ccae/crates/desktop/src/smoke/pairing.rs)通过两个本机宿主发现对方，过滤掉设备后再从全局搜索定位。新结果绘制前按 Enter 无效。收到配对请求后面板关闭，核对配对码并单独确认才完成配对。

本轮使用 GPUI 输入接口模拟组合输入。真实系统输入法、读屏软件、跨机网络、macOS 快捷键和大目录下的输入延迟仍需实测。
