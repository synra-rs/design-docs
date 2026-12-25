# P2 · 发现插件与首次安装

[桌面插件管理](./p2-desktop.md#d4-本地插件管理) · [来源设置与升级](./p2-updates.md) · [密钥决定](./p2-publishers.md) · [分发设计](../2026-10-14-architecture-and-contracts/16-plugin-distribution.md)

## 操作路径

1. 实时模式按 Ctrl+3，选择「发现插件」。在搜索框输入完整 ID，例如 `@acme/note`。配置了 npm 来源时也可以输入关键词，留空可浏览。按 Ctrl+F 聚焦发现页的查询框。按 Esc 返回[已安装列表](./p2-installed.md)，保留两边的查询。
2. 若没有来源，按 Enter 或「配置来源」进入来源编辑。Ctrl+S 成功后回到发现页，保留原查询。没有公共默认来源，保存设置不主动发送查询。
3. 按 Enter 或「搜索」才请求元数据。关键词会发送给配置的 npm 来源，完整 ID 也可能发送给静态来源。仅未安装过滤和按 ID 排序都在本机执行，翻页需另点「加载更多」。
4. 核对返回来源、插件 ID 和版本。已安装项显示状态，到 Ctrl+4 → 插件更新处理升级。未安装项可选「下载审核」。这一步会下载插件包。按 Esc 或点击「取消下载」可[撤回本次请求](./p2-updates.md#下载中取消)，结束后仍可从原结果重试。
5. 核对包内清单、来源、签名指纹和申请的权限。取消后保留查询结果。确认后插件保持停用，也没有运行许可。再审核权限、保存并允许运行、启用。零权限插件也要决定是否允许运行。

## 各层负责什么

| 环节 | 约束和失败行为 |
| --- | --- |
| [桌面查询状态](https://github.com/synra-rs/synra/blob/8dace8e4f07722fea42f9eed621d326abfdfb79c/crates/desktop/src/workspace/plugins/discovery.rs) | 查询最多 256 个 UTF-8 字节。输入法组合期间不提交。当前查询和来源必须匹配结果，点击下载时再校验当前结果对象。来源改变后撤回旧结果和待处理的界面回调。 |
| [宿主发现](https://github.com/synra-rs/synra/blob/8dace8e4f07722fea42f9eed621d326abfdfb79c/crates/host/src/live/plugins/discovery.rs) | 完整 ID 由 Core 校验。按配置顺序读取静态 JSON 或 npm 包元数据，选取 `latest`。关键词仅请求 npm 的 `/-/v1/search`，限定 `keywords:synra-plugin`。不根据搜索摘要认定发布者身份。 |
| [元数据与网络](https://github.com/synra-rs/synra/blob/8dace8e4f07722fea42f9eed621d326abfdfb79c/crates/host/src/live/plugins/check.rs) | 首次查询允许按配置顺序回退。网络失败、404、408、429、5xx 或无法解析的文档可继续下一来源。其他非成功状态停止。来源返回其他插件时拒绝。只允许 HTTPS 或明确配置的回环地址，不跟随重定向。 |
| [下载审核](https://github.com/synra-rs/synra/blob/8dace8e4f07722fea42f9eed621d326abfdfb79c/crates/host/src/live/plugins/download.rs) | 再次读取返回该行的来源，最新版本须与结果完全一致。检查包地址与来源同源、摘要、签名、包内 ID 和版本。若元数据带有内联清单，必须与包内清单一致。已有安装不能借此入口覆盖。 |
| [确认与取消](https://github.com/synra-rs/synra/blob/8dace8e4f07722fea42f9eed621d326abfdfb79c/crates/host/src/live/plugins/packages.rs) | 使用本次审核的请求 ID 和已校验内容。确认时检查来源、安装状态和密钥有效性。审核期间保存不同来源会使旧审核失效，改回原地址也不能恢复。取消后重新搜索和下载。 |

每次关键词查询最多读取 1 MiB，包元数据最多 8 MiB，插件归档最多 64 MiB。HTTP 等待在后台执行，不占用插件管理队列和资料库锁。搜索、手动检查更新和下载共用一个并发名额。

首版每页读 20 条原始记录，一次查询最多取 5 页。下一页锁定最初响应的 npm 来源。重复 ID、无效 ID 或无效版本会被过滤，翻页偏移仍按原始条数推进。按 ID 排序仅作用于已加载结果。需要定位特定包时直接输入完整 ID。

## 验收与待验

- [宿主回归](https://github.com/synra-rs/synra/blob/8dace8e4f07722fea42f9eed621d326abfdfb79c/crates/host/src/live/tests/plugins/updates/discovery.rs)使用本机回环服务，覆盖查询编码、跳过静态源、镜像回退、畸形结果过滤、分页去重、版本漂移、来源改回、首次安装和拒绝覆盖已有安装。
- [Windows 键盘回归](https://github.com/synra-rs/synra/blob/8dace8e4f07722fea42f9eed621d326abfdfb79c/crates/desktop/src/resident/checks/updates/discovery.rs)使用临时资料和签名 Wasm 包。在 860 × 620 窗口中依次输入查询、添加来源、保存返回、确认尚未联网、按 Enter 搜索、切换过滤、下载审核并确认。校验未授权且停用，最后卸载并清空来源。
- 从原生仓库运行 `cargo build --locked -p synra-desktop --features smoke` 和 `./scripts/lifecycle.ps1`。检查输出 `OK: discover` 以及 `target/lifecycle` 中的 `discover-empty.png`、`discover-en.png`、`discover-review.png`。无 Explorer 的环境可带 `-AllowMissingTray`，仍需在真实托盘环境复测。
- 目前使用受控的本机 npm 和静态源。公开来源的表现、读屏、长结果列表的滚动与焦点、真实输入法以及跨机使用仍需实测。移动端没有新增搜索请求。
