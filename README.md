# Synra 设计文档

这里维护 Synra 的架构契约、设计取舍和实施证据。
Synra 由原生应用、Rust 内核和独立插件协作，让一台设备上的操作在另一台设备完成。

**先看[当前实现状态](./2026-10-14-architecture-and-contracts/CURRENT-STATE.md)**，再进入对应专题。
面向用户和插件作者的操作文档位于 [synra-app.dev](https://synra-app.dev/zh/)。

## 按专题查找

| 起始日期 | 专题 | 主要内容 |
| --- | --- | --- |
| 2026-12-25 | [宿主与插件的能力边界](./2026-12-25-host-and-plugin-boundaries/README.md) | 设计提案。[能力对照](./2026-12-25-host-and-plugin-boundaries/capabilities.md)、文件归属、SDK 与验收 |
| 2026-12-24 | [插件快捷入口与文件接收](./2026-12-24-plugin-actions-and-inbox/README.md) | 首页收藏、收件箱、主动获取与阶段验证 |
| 2026-12-17 | [全原生重构](./2026-12-17-native-gpui-refactor/README.md) | [职责划分](./2026-12-17-native-gpui-refactor/roles.md)、GPUI、Android 与联合验收 |
| 2026-12-17 | [产品与性能调研](./2026-12-17-product-and-performance/README.md) | 产品定位、设备信任、交互与性能目标 |
| 2026-11-22 | [契约与策略收敛](./2026-11-22-contract-and-policy-refactor/README.md) | Core、JS 与旧版应用的协作方案 |
| 2026-11-15 | [跨端界面最佳实践](./2026-11-15-ui-best-practices/README.md) | 布局、反馈、图标和动效 |
| 2026-10-29 | [界面交互设计](./2026-10-29-ui-design/README.md) | 旧版界面研究、交互流程与[截图证据](./2026-10-29-ui-design/2026-10-29-evidence/README.md) |
| 2026-10-25 | [历史记录](./2026-10-25-history/README.md) | 开发过程、调查结论和当时的验证结果 |
| 2026-10-14 | [架构与契约](./2026-10-14-architecture-and-contracts/README.md) | 01–29 号文档、[路线图](./2026-10-14-architecture-and-contracts/19-roadmap.md)、[架构决策](./2026-10-14-architecture-and-contracts/20-adr.md) |

专题中的提案、目标和验收计划应与已验证的结果分开阅读。历史记录只说明当时的环境和版本。涉及 Tauri、WebView、synra-app 或 synra-js 的内容用于追溯旧版设计。

## 项目分工

| 仓库 | 作用 |
| --- | --- |
| [synra-core](https://github.com/synra-rs/synra-core) | Rust 内核、设备通信、插件运行时、SDK 与作者工具 |
| [synra](https://github.com/synra-rs/synra) | Windows GPUI、Android Compose、共享 Rust 宿主与跨仓库验证 |
| [基础插件](https://github.com/synra-rs/synra-plugin-synra) | 文字、剪贴板与文件交换 |
| [Hotkey](https://github.com/synra-rs/synra-plugin-hotkey) | 热键面板、请求去重和执行回执 |
| [docs](https://github.com/synra-rs/docs) | VitePress 官网、使用文档与 JSON Schema |
| [Starter](https://github.com/synra-rs/synra-plugin-starter) | 独立的宿主能力与诊断示例 |
| [Touchpad](https://github.com/synra-rs/synra-plugin-touchpad) | 独立的手机触摸板插件 |
| 本仓库 | 规范、决策、路线与历史证据 |

联调时并排检出 `synra`、`synra-core` 和四个 `synra-plugin-*` 仓库。应用通过相对路径引用 Core，各插件通过 Git 固定 SDK 提交。[版本表](https://github.com/synra-rs/synra/blob/main/scripts/native-revisions.ps1)记录宿主使用的组合。

## 维护方式

- 根目录只保留总索引和仓库配置。专题目录统一采用 `YYYY-MM-DD-english-topic`，英文小写，单词之间用短横线。专题首页统一命名为 `README.md`。
- 已有日期的专题保留原日期。给未标日期的目录补日期时，取目录内文件在本仓库首次提交的最早作者日期，包含子目录。后续增补、移动或改名保持日期稳定。
- 新专题在本页登记。编号文档按[文档维护约定](./2026-10-14-architecture-and-contracts/24-migration-map.md)更新，在[架构与契约索引](./2026-10-14-architecture-and-contracts/README.md)登记。
- 本仓库使用相对链接，跨仓库使用明确的 GitHub 链接。行为变化时同步更新源码所属仓库说明、当前状态和对外文档。新增验证记录写明日期、入口和边界。
