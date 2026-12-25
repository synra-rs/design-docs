# 架构与契约

[设计文档首页](../README.md) · [当前实现状态](./CURRENT-STATE.md) · [历史记录](../2026-10-25-history/README.md)

本目录收录 01–29 号设计文档。编号用于跨文档引用，查找时可以按下面的主题直接进入对应章节。目录日期取自首批文件在本仓库的首次提交，早期草案的版本日期见[维护记录](./24-migration-map.md)。

| 主题 | 文档 |
| --- | --- |
| 产品与架构 | [01 项目章程](./01-charter.md)、[02 领域与流程](./02-domain-and-flows.md)、[03 架构基线](./03-architecture-baseline.md)、[05 系统架构](./05-system-architecture.md) |
| 通信与核心 | [04 线协议](./04-wire-protocol.md)、[06 Workspace](./06-workspace-layout.md)、[07 核心](./07-core-kernel.md)、[08 IPC 与前端](./08-ipc-and-frontend.md) |
| 插件运行 | [09 插件系统](./09-plugin-system.md)、[10 能力](./10-capability-and-sandbox.md)、[12 Wasm](./12-wasm-host.md)、[14 生命周期](./14-plugin-lifecycle.md) |
| 插件开发与分发 | [13 作者流程](./13-plugin-authoring.md)、[15 SDK](./15-plugin-sdk.md)、[16 分发](./16-plugin-distribution.md)、[29 独立插件](./29-official-plugins.md) |
| 历史界面与 JS | [23 客户端库](./23-client-library.md)、[25 JS 仓库](./25-js-monorepo.md)、[28 App UI](./28-app-ui.md)、[UI 设计](../2026-10-29-ui-design/README.md) |
| 质量与运维 | [11 设计原则](./11-design-principles.md)、[17 存储与配置](./17-storage-and-config.md)、[18 可观测性](./18-observability.md)、[21 测试](./21-testing-strategy.md)、[26 开发契约](./26-core-stability-and-perf.md) |
| 决策与计划 | [19 路线图](./19-roadmap.md)、[20 ADR](./20-adr.md)、[22 风险](./22-risks.md)、[24 文档维护](./24-migration-map.md)、[27 官网](./27-website.md) |

## 阅读提示

- 了解原生宿主与插件的分工，先看[原生架构](../2026-12-17-native-gpui-refactor/README.md)和[下一阶段提案](../2026-12-25-host-and-plugin-boundaries/README.md)。
- 查询为什么调整过设计，先看[架构决策](./20-adr.md)，再按对应日期查找历史记录。
- 涉及 Tauri、WebView、synra-app 或 synra-js 的旧章节保留当时的设计背景。核对实现时请同时查看状态记录的日期与实际源码。
