# 目标架构与迁移映射

[总览](./README.md) · [依赖依据](./references.md) · [进入 P0](./p0-feasibility.md)

## 1. 两条互相独立的边界

```mermaid
flowchart TD
    D[GPUI 窗口与系统集成] --> H[synra-host]
    A[Android Compose] --> F[mobile-ffi]
    I[iOS SwiftUI] --> F
    F --> H
    H --> R[可选视图校验与会话]
    H --> E[获准的动作与事件分发]
    E --> W
    H --> K[Core / Store / Network]
    R --> W[Plugin Host / Wasmtime]
    W -->|调用 WIT 导出| G[不受信任的 plugin.wasm]
    G -->|受限 WIT 导入| B[绑定插件身份的宿主能力]
    B --> K
```

**应用边界**由受信任的 GPUI 和移动壳调用。传递快照、领域事件、结构化错误和用户决定。只有这条边界可以安装插件、批准授权或确认控制。

**插件边界**由组件的 WIT 导入导出、实时授权和执行预算共同约束。插件不能取得完整 Host、数据库、文件路径、设备凭证、窗口句柄或可调用任意宿主命令的字符串接口。原生控件展示的数据仍按不受信任输入处理。

### 跨设备调用的责任链

```mermaid
sequenceDiagram
    participant P as 发起端插件
    participant A as 本机 Synra
    participant B as 对端 Synra
    participant Q as 接收端插件
    P->>A: 选定目标、事件、参数和请求 ID
    A->>A: 校验设备关系、作用域与配额
    A-->>P: 已排队或本地拒绝
    A->>B: 定向发送并关联追踪 ID
    B->>B: 校验来源、事件声明、插件状态和接收授权
    B->>Q: 交付获准事件
    Q->>B: 按业务规则申请受控系统操作
    B-->>Q: 平台执行结果或拒绝
    Q->>B: 生成业务回执
    B-->>A: 发送关联回执
    A-->>P: 交付给原请求所属插件
```

图中是需要业务回执的事件型插件示例，省略失败和超时分支。插件处理事件不依赖任何视图。受控输入等需要特定时序的能力由 Host 维护专用会话；手势到命令的解释仍在插件。一次调用中的角色可互换，移动端、桌面端、发起方和接收方不能写成固定等式。详见[角色与反馈语义](./roles.md)。

## 2. 独立的原生 App 工作区

在独立仓库 `git@github.com:synra-rs/synra.git` 的根目录维护 Cargo workspace 和锁文件。原 App 不作为构建依赖。Core 沿用相邻目录 `../synra-core`。下表中的 App 均指新仓库。移动端目录和 WIT 集成是后续目标。

| 归属 | 建议单元 | 接收的现有实现 | 禁止依赖 |
| --- | --- | --- | --- |
| Core | 既有 core、store、platform、ipc 等 | 设备、传输、信任、持久化、DTO 与错误 | UI 工具包和平台窗口 |
| Core | plugin-api、plugin-sdk、plugin-host、plugin-ui | WIT、组件执行、有限视图模型、校验和会话登记 | GPUI、Compose、SwiftUI |
| App | `synra-host` | AppState、命令实现、事件投递、后台生命周期、插件宿主适配 | Tauri、窗口句柄、前端注入产物 |
| App | `synra-ui` | 官方 GPUI 上的主题、状态标签、按钮、输入框及后续共用控件 | 插件业务、数据存储 |
| App 临时原型 | `synra-plugin-view` | P3b 将组件描述、预算校验和测试迁入 Core 的 `synra-plugin-ui`，随后删除此包 | GPUI、系统命令、第三方控件代码 |
| App | `synra-desktop` | GPUI 启动、状态投影、页面、插件渲染、系统集成 | 第三方插件 Rust 源码、直接 SQLite 查询 |
| App | `mobile-ffi` | 句柄、DTO 转换、订阅、取消、分发 | GPUI、重复的业务规则 |
| App | `android/`、`ios/` | 清单、原生入口、授权和平台组件 | WebView、独立维护的插件授权表 |
| 独立插件 | Starter、Hotkey、Touchpad | 动作、业务状态和 UI 描述 | App、平台 SDK 和裸 OS 调用 |

`synra-ipc` 中的命令名、DTO、错误和事件不必成批删除。先按读写方梳理，保留跨端数据契约。Web 专属调用表在最后一个使用者退出后移除。不要把 App 的设备卡片、导航或弹窗规则下沉到网络内核。

## 3. 从旧路径逐项接手

以下路径相对 `synra-rust-app/`。每行先写行为测试，再移动职责。原目录留到 P7 仅供对照。

| 当前入口 | 新归属和保留行为 | 验收 |
| --- | --- | --- |
| `src-tauri/src/shell/{builder,startup,runtime}.rs` | Host 初始化、取消和退出；原生入口提供资料目录、崩溃记录与唤醒 | 初始化失败只清理已启动资源，二次启动聚焦原实例 |
| `state/types.rs`、`listener/`、`discovery/` | Host 独占身份、事件总线、监听、扫描和控制器 | 无窗口仍可接收，重启后端口释放 |
| `events.rs`、`src/app/events.ts`、`src/ipc/sequence.ts` | 后台维护、主事件订阅、快照恢复、插件事件过滤 | 暂停 UI 后仍回收过期上传与实例 |
| `commands/devices/`、`commands/pairing/` | 复用设备卡片构造和配对状态机 | 扫描结果和已配对设备不重复，失败可重试 |
| `commands/intent*/`、`transfer_desk/`、`commands/transfers/` | 通用任务、审批、进度和恢复 | 传输中关闭页面，重开可见终态 |
| `commands/plugins/`、`registry/`、`sync_plan/`、`sync_run/` | 管理、来源校验、双端检查与逐端确认 | 拒绝远端安装或授权不会默认为同意 |
| `plugin_window.rs`、`commands/plugin_ui/` | 会话、动作所有权、失焦收尾、配额和上传迁出后移除网页 | 禁用再启用也无法恢复旧视图权力 |
| `src/ipc/injection/`、`shell/wrappers/plugin_ui.rs` | 逐方法登记替代入口，尤其检查对端状态、同步提示、订阅和文件传输 | 不遗失仅存在于包装层的限流与取消 |
| `src/debug/`、`src/messages/`、`synra-js/packages/theme` | 原生日志列表、语言资源、语义颜色和间距 | 检索、复制、脱敏、暗色、混合语言 |
| `src-tauri/gen/android/` | 新原生工程接手启动、返回、文件选择、深链和生命周期 | 内容 URI、旋转、切后台、进程重建 |

表中省略的 Rust 子路径以 `src-tauri/src/` 为根。Core 的 `synra-plugin-ui` 同时服务于普通插件解包、Web 资源处理和会话管理。保留通用归档检查，改造会话，移除 Web 专属逻辑。具体边界见 [Core 重构清单](./core-refactor.md)。

## 4. 决策与修改纪律

- 一个应用进程只有一个 Host。共享业务状态经快照和事件投影到各窗口，窗口自己拥有焦点、滚动和导航。设备目标只归对应插件会话。
- 同一轮仅改变一个变量。协议重构不捎带重写网络、重新选择数据库或调整输入发包节奏。跨端协议变更另记双方提交。
- 每个改动单元附测试、风险和撤回点。未发布允许同步修改所有调用方。回退用冻结的独立构建与对应测试资料，避免让旧二进制打开新格式数据。
- 手写源文件含空行和注释最多 300 行。按功能拆出模型、视图、平台适配与独立测试，保留已有调用入口。测试按场景组织。生成绑定和锁文件照各仓库规则维护。
- 最终桌面交付是原生进程和 GPU 绘制的控件。GPUI 控件需要自行验证平台交互、文本输入和辅助技术。插件业务仍在 Wasm 内执行。
