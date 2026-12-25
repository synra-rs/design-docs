# 历史记录

[设计文档首页](../README.md) · [架构与契约](../2026-10-14-architecture-and-contracts/README.md) · [文档维护](../2026-10-14-architecture-and-contracts/24-migration-map.md)

本目录保存开发过程和调查证据。按记录日期从新到旧排列，沿用原编号的调查笔记放在最后。各篇的实现判断、源码行号和测试数量只适用于当时的版本。

## 2026-11-27

- [2026-11-27 实现快照](./2026-11-27-implementation.md)

## 2026-11-04

- [文档与 README 校准](./2026-11-04-documentation-refresh.md)　七个仓库、当前事实入口、双语官网内容及阅读检查
- [输入会话与移动端返回](./2026-11-04-touchpad-input.md)　插件页面、双端授权、Windows 接收适配与验证边界

## 2026-11-03

- [设备发现与可达性](./2026-11-03-lan-discovery.md)　UDP 回程、动态监听端点与在线状态
- [弹层生命周期](./2026-11-03-overlay-lifecycle.md)　同级工作流、Portal 与展示恢复
- [权限页崩溃修复](./2026-11-03-plugin-permission-crash.md)　可省略字段与真实数据形态
- [界面流程重构](./2026-11-03-ui-refactor.md)　插件管理、权限、安装、查找和统一控件
- [零权限插件确认](./2026-11-03-zero-permission-approval.md)　明确允许运行与空能力决定

## 2026-10-29

- [设备管理与确认流程](./2026-10-29-device-management.md)
- [宿主界面与插件功能分离](./2026-10-29-host-ui-boundary.md)
- [界面层级与多语言](./2026-10-29-interface-locales.md)
- [配对步骤与状态恢复](./2026-10-29-pairing-flow.md)
- [插件调用记录与清空流程](./2026-10-29-plugin-audit-flow.md)
- [插件定位与权限/注册表流程](./2026-10-29-plugin-management-flow.md)
- [插件页复核](./2026-10-29-plugin-page-refinements.md)
- [插件同步与管理命令互斥](./2026-10-29-plugin-sync-flow.md)
- [扫描取消与任务归属](./2026-10-29-scan-lifecycle.md)
- [接收回应与记住偏好的原生实现](./2026-10-29-transfer-consent.md)
- [全局接收确认的前端反馈与恢复](./2026-10-29-transfer-prompt.md)
- [第一批宿主界面基础整理](./2026-10-29-ui-foundation.md)

## 2026-10-28

- [主程序独立滚动布局](./2026-10-28-application-layout.md)
- [Starter 真实桌面窗口验收](./2026-10-28-desktop-smoke.md)
- [插件窗口与 IPC 修复](./2026-10-28-plugin-window-repairs.md)
- [认证远端插件事件接收](./2026-10-28-remote-plugin-events.md)
- [可延后复核的认证请求上下文](./2026-10-28-request-authority.md)
- [插件阶段签名提交与固定版本同步](./2026-10-28-signed-plugin-phase.md)
- [Starter 本机诊断 UI 联调](./2026-10-28-starter-local-ui.md)
- [Starter 的目标电脑选择](./2026-10-28-starter-targets.md)
- [插件页面的持久授权代次](./2026-10-28-ui-authority.md)

## 2026-10-27

- [组件契约收敛](./2026-10-27-component-contract.md)　CLI 与原生入口共用实际组件检查，删除实现布尔值并移除纯 UI 模板
- [Hybrid 安装包与实际 ZIP 验证](./2026-10-27-hybrid-packages.md)
- [本地插件事件服务](./2026-10-27-local-plugin-events.md)

## 2026-10-26

- [应用首次配对](./2026-10-26-app-first-pairing.md)　应用显式邀请与应答导入、共享任务快照、导航恢复与状态竞态
- [应用身份修复](./2026-10-26-app-identity-repair.md)　设置页指纹确认、共享类型与维护报告、失败后复核及清理重试
- [认证业务入口](./2026-10-26-authenticated-peer.md)　TLS 与 Hello 身份复核、固定授权代次的业务链路、预取帧保留与撤销检查，以及整帧总超时
- [CLI 二进制验证](./2026-10-26-cli-verification.md)　实际 artifact、完整 WIT ABI、导入声明覆盖、输入与 UI 遍历边界，以及真实 SDK Guest 命令验证
- [有界桌面命令 IO 与剪贴板输入](./2026-10-26-command-io.md)
- [共享设备认证通道](./2026-10-26-device-authentication.md)　设备凭据、mTLS、证书固定校验与资源上限，以及 API 守卫误报修复
- [本机设备凭据持久化](./2026-10-26-device-credentials.md)　Windows 原生密钥后端、公开登记日志、并发登记与失败恢复，以及初次身份创建竞态修复
- [Wasm 与插件页面的错误详情](./2026-10-26-error-details.md)
- [完整事件身份](./2026-10-26-event-identity.md)　完整包 owner、具体事件授权、模式和长度边界，以及跨发布者与包名前缀冒充拒绝
- [生产首次配对入口](./2026-10-26-first-pairing.md)
- [宿主认证接入](./2026-10-26-host-authentication.md)　原生凭据启动、Host 锁外认证、两个宿主业务入口迁移与撤销验证，以及应用传输流程缺口调查
- [显式身份修复](./2026-10-26-identity-repair.md)　原子撤销与新钥登记、跨进程写入互斥、有界旧密钥清理及原生重启验证
- [本地与远程意图的完整结果](./2026-10-26-intent-outcomes.md)
- [受限配对同意交换](./2026-10-26-pairing-consent.md)　带外完整证书邀请、独立 ALPN、标准 TLS 会话绑定及取消、超时与重放验证
- [对端凭据持久绑定](./2026-10-26-peer-trust.md)　双方持久化回执、任务日志与独立授权代次、撤销和重启拒绝路径，以及 SQLite 提交同步修正
- [平台动作分发与剪贴板返回值](./2026-10-26-platform-values.md)
- [公开登记与身份元数据丢失恢复](./2026-10-26-registration-recovery.md)
- [Rust 作者链路](./2026-10-26-rust-authoring.md)　SDK 真实导出、无 WASI 构建、CLI 组件输出、实际导入检查与失败重建
- [日志级别范围授权](./2026-10-26-scoped-log.md)　支持级别的导入可用性、逐次授权、真实 void WIT 越权 trap 与审计
- [网络范围授权](./2026-10-26-scoped-network.md)　域名与方法授权、通配顺序、逐跳 HTTP、真实 Wasm 及两个宿主的缓存撤销验证
- [设备目标与跨插件动作的窄范围授权](./2026-10-26-scoped-targets.md)
- [SDK 独立资源](./2026-10-26-sdk-resources.md)　包内 WIT、全部生成物只读门禁与隔离源码依赖的真实构建及装载
- [固定开发工具链与独立 MSRV 验证](./2026-10-26-toolchains.md)
- [共享完整发送流程](./2026-10-26-transfer-workflow.md)
- [未发布阶段的 API 约定](./2026-10-26-unpublished-api.md)
- [Wasm 双向 ABI](./2026-10-26-wasm-abi.md)　真实 Guest 返回、WIT Host 绑定、初始化预算与闸门边界验证

## 2026-10-25

- [自动更新重试与扫描测试稳定性](./2026-10-25-update-retries.md)　共享排期、真实下载失败与重启验证，以及扫描测试竞态修复

## 早期调查与开发记录

- [能力旧观察](./capability-observations.md)　原 10 §8 的源码调查与实现清单，仅作历史快照
- [开发记录](./development-log.md)　原路线图 §8.6–§8.241，保留原编号
- [插件生命周期观察](./lifecycle-observations.md)　原生命周期文档开头的调查及更正
- [Rust 构建旧观察](./rust-authoring-observations.md)　原构建方案与纯度调查，仅作历史快照
- [SDK 旧观察](./sdk-observations.md)　原实现清单与第 180 轮调查，仅作历史快照
- [Wasm 旧调查](./wasm-abi-observations.md)　ABI 修复前的实现清单与测试归因原文，仅作历史快照

当前设计见[文档入口](../README.md)，本轮后续工作见 [19 §0.2](../2026-10-14-architecture-and-contracts/19-roadmap.md)，
决策理由见 [20 ADR](../2026-10-14-architecture-and-contracts/20-adr.md)，维护规则见 [24](../2026-10-14-architecture-and-contracts/24-migration-map.md)。
新记录按主题或日期单独归档，并链接到对应规范与任务，不继续追加到规范正文或路线图。
