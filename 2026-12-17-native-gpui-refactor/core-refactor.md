# Core 仓库重构与跨仓库交付

[总览](./README.md) · [架构](./architecture.md) · [共享宿主](./p1-host.md) · [插件协议](./p3-plugin-protocol.md) · [验收](./verification.md)

**保留 Core 独立仓库，首轮保留全部 26 个工作区成员。** 新增和移除的重点在插件协议、视图校验、会话与工具链。P3b 已在 `synra-plugin-ui::view` 实现[共享组件树和校验](./p3b-view-verification.md)，并删除 App 中的临时 `synra-plugin-view`。GPUI、控件实现和窗口始终留在 App。

基线取自 [synra-core 的 d554fff1](https://github.com/synra-rs/synra-core/tree/d554fff1e2089931d468059d58898ddb8e3582b3) 及本地原生 App 原型。下文路径默认相对 Core 根目录。变更清单描述目标，已验范围见[验证记录](./verification.md)。旧 App 只作行为对照，未发布的插件按新契约重建，不保留双格式加载器。

### P3a 设备契约落点

后续增量见[对端状态与插件包同步](./p3a-peer-verification.md)。Core 提供受权限约束的异步查询、已审核包导出和接收确认。App 在独立工作线程处理拨号，负责可信界面及接收记录。两者均不为插件提供静默安装或自动授权接口。

[附件传输增量](./p3a-file-verification.md)直接替换三参数 `transfer-send`，新增 `transfer-cancel`。发送引擎复用选定的文件描述符并分块检查内容。原生宿主管理用户选择、插件归属、并发和结果保留。未接入该能力的守护进程明确返回不支持。

[Core 7e06e40](https://github.com/synra-rs/synra-core/commit/7e06e40ba132dc5e123a7fe1c31a9266c1413ffb) 直接替换了旧的三字段设备列表。开发中的 WIT 包名不变，使用旧导入签名的组件需重新编译。未增加工作区成员、数据库字段或 GPUI 依赖。

| 位置 | 变更 |
| --- | --- |
| `wit/source`、`synra-wit-codegen`、`synra-plugin-api`、`synra-plugin-sdk` | 统一公开类型、平台枚举和可失败的列表读取，重生成绑定与 WIT 副本 |
| `synra-plugin-host` | 复用能力、预算与审计逻辑。Wasmtime 直接返回类型化结果，字符串分发器在自己的边界转换 |
| `synra-store`、`synra-core::plugin`、`synra-daemon` | 同一事务读取授权和公开列，释放数据库锁后读取发现状态。原生 App 与守护进程共用查询 |
| `synra-core::plugin_events`、原生 App | Core 筛选订阅者、合并等待中的通知和复查权限。原生 App 比较有效快照并触发本机提示 |

[CLI 模板修复](https://github.com/synra-rs/synra-core/commit/ba115c14f6d8064e660ef56833f1d84dd15c34d9) 让新建插件拥有自己的 Cargo 工作区，便于在已有仓库下单独构建。独立仓库修订与签名包的实际验收见[本轮记录](./p3a-device-verification.md)。

签名与安装采用同一套摘要函数。清单原始 UTF-8 字节经 `synra_plugin_api::manifest_digest` 生成 SHA-256 十六进制串，产物经 `ObjectDigest::of(...).as_sri()` 生成 SRI 串。已修复 CLI 能自验但宿主拒绝同包的问题。请使用 [Core b97bbe7](https://github.com/synra-rs/synra-core/commit/b97bbe758b1c785e05ad3528929e94d0ed4158b9) 或包含此修复的后续版本重新签名。

### 已接入的本地包路径

`synra-plugin pack --dir dist --out plugin.synra` 已与宿主同步包共用原生归档逻辑。只写清单、声明的 Wasm 组件与可选签名。CLI 以临时文件替换成品。默认输出的 `.tgz` 仍供注册表使用。见[原生模板与安装验证](./p4-template-verification.md)。

[Core 150481a](https://github.com/synra-rs/synra-core/commit/150481a62ae3b85829fc68d442e4fc9bd10de645) 已向原生 App 提供两个入口。包审核、写入和激活复用 Core 现有的校验器、安装目录、数据库和实例池。GPUI 只展示审核信息并传回用户选择。

1. `synra_core::install::review_package` 在调用方的私有空目录中限量解包。拒绝声明 Web UI、缺失无界面组件和超出 256 KiB 的清单。审核不运行组件。`ReviewedPackage` 保留已验证的内容，临时目录可以立即清理。
2. `ReviewedPackage::install` 消耗审核结果并复查当前版本、修订、停用状态和签名密钥决定。确认时不重新打开来源文件。替换须为相同发布者、相同签名指纹的更高版本，即使能力列表相同也清空授权。无签名包无法验证发布者身份。
3. `synra_core::plugin::load_authorized` 核对运行许可、启用状态、吊销列表、授权记录和安装清单，校验同一份 Wasm 字节的摘要后交给引擎。`synra-testkit::component::storage_component` 用真实写入验证权限生效。

此轮仍借用 `synra-plugin-ui::artifact` 做归档检查。原生入口不加载旧页面。[视图 WIT](./p3b-wasm-verification.md) 已接入。`synra-plugin-api::view` 保存边界类型和预算常量，供 Wasmtime 提升和 `synra-plugin-ui` 校验使用。旧 Web 实现仍待清理。

### 已接入的无界面事件

[Core 4909a0b](https://github.com/synra-rs/synra-core/commit/4909a0bd91d2845d38c67314d8f539e7efe603e3) 在同一条连接入口增加 `IncomingRequest::Plugin`。配对、普通附件和自定义事件共用握手，事件经 `EventService` 独立决定是否入队。发送端在当前 Wasm 调用中执行 `prepare_send`，退出组件后由宿主发送线程拨号，写入前复查实例、授权修订和配对。

订阅实例按启用和卸载更新。队列持有入队时的共享快照，执行前再比较实例身份。停用后重新启用同一个插件，旧消息也不能交给新实例。`stop` 停止接收，`wait_stopped` 在宿主剩余的退出时限内等待事件工作线程结束。

审核和启用会先后请求编译同一份组件。Wasmtime 在每个引擎内只保留最近一个小组件的编译结果，输入上限 1 MiB，编译映像上限 8 MiB，另有引擎元数据。仅在引擎相同且字节完全一致时复用。每次加载仍检查导入、摘要和授权，重新创建实例和运行状态。未引入磁盘编译缓存。

### 增量构建

构建插件时，`build` 和 `verify` 连续使用同一个 CLI。[Core bac92f5](https://github.com/synra-rs/synra-core/commit/bac92f568f1b4b74ff66de73bccc60df48290025) 修正了 `synra-core/build.rs` 监听仓库根目录下不存在的 `HEAD` 导致每次重编译的问题。现在通过 Git 定位实际的引用和索引文件，同时跟踪已纳入版本控制的文件以采集工作区修改状态。检查时连续两次构建 `synra-plugin-cli`，第二次在 Cargo 详细日志中应看到 `Fresh synra-core`。提交变化后还要核对构建产物中的修订。

## 1. 哪些 crate 会变

以 `cargo metadata --locked --no-deps --format-version 1` 的工作区成员为准。保留项只做回归，确有缺口再改。调整项列出触发变更的范围，避免为了换桌面框架改动传输协议。

### 内核与通用服务

| 成员 | 处理 | 变更边界与回归重点 |
| --- | --- | --- |
| `synra-core` | 调整 | 串联安装、更新、授权、会话及执行。停用或替换插件时，先阻止旧调用，再释放实例。保留设备、配对和传输状态机。 |
| `synra-protocol` | 保留 | 复用设备标识、帧、信封和会话。插件视图树留在本机，业务消息按现有通道收发。 |
| `synra-net` | 保留 | 发现、心跳、重连和连接管理独立于窗口。关闭界面后仍能收包。 |
| `synra-store` | 调整 | P1 新增 `insert_new_pair`，单条 SQL 仅在没有关系记录时写入，防止迟到的答复覆盖屏蔽。沿用现有表结构。 |
| `synra-platform` | 按需调整 | 补齐通用平台操作的受控接口与不支持结果。实际选择器、系统授权和前台状态由平台适配器提供。 |
| `synra-capability` | 按需调整 | 复用能力解析和作用域匹配。新增导入时检查是否已有可复用的授权，补拒绝和越权测试。 |
| `synra-control` | 保留 | 保留本机 CLI 与守护进程之间的控制通道。远端插件交互继续使用设备通信链路。 |
| `synra-observe` | 调整 | 关联插件、请求、拒绝原因与执行结果，去掉 Web 专属诊断。日志不得泄露凭据、文件内容和输入内容。 |
| `synra-ipc` | 调整 | 保留 `DeviceCard` 等 DTO、类型化事件及错误。清点 CLI 和新宿主读写方，移除 Web 专属命令、描述符及对应计数断言。 |
| `synra-registry` | 调整 | 对上架元数据、包内容和清单使用一致的格式判定。拒绝旧页面入口和缺失的声明资源。 |
| `synra-fetch` | 保留 | 保留下载、失败处理与安装交接。用新包回归摘要不符及中途取消。 |

### 插件与测试支持

| 成员 | 处理 | 变更边界与回归重点 |
| --- | --- | --- |
| `synra-plugin-api` | 调整 | 校验 `runtime.view` 中的入口和交互绑定，保留后台组件、动作、事件、权限及签名规则。 |
| `synra-plugin-ui` | 重构 | 从 Web 资源与令牌管理转为平台无关的受限视图、交互和会话校验，保留共用归档安全检查。详见第 3 节。 |
| `synra-plugin-host` | 调整 | 接入 WIT 导出和导入，执行沙箱、能力、配额、超时和实例生命周期策略。不解析窗口句柄。 |
| `synra-plugin-sdk` | 调整 | 生成访客侧绑定，封装视图构建和类型化交互。后台插件可省略页面实现，不能直接调用操作系统。 |
| `synra-testkit` | 调整 | 增加后台、合法树、畸形树、超额响应和过期操作夹具，复用模拟时钟与内存传输。 |
| `synra-testkit-alloc` | 保留 | 复用分配计数，测量超限早退和多次打开关闭后的资源回收。 |

### 无界面程序与工具

| 成员 | 处理 | 变更边界与回归重点 |
| --- | --- | --- |
| `synra-cli` | 按需调整 | 跟随共享命令和错误变化，保留设备、配对和插件管理的无窗口入口。 |
| `synra-daemon` | 保留 | 用后台插件验证无窗口启动、收发、撤权和停止。需要前台交互时明确返回不可用。 |
| `synra-plugin-cli` | 调整 | 模板、构建、验包和签名统一切到新格式。分别生成后台插件和有视图插件。 |
| `synra-wit-codegen` | 调整 | 支持新增类型和导出，更新生成结果、能力映射及断言。防止新增导入遗漏授权检查。 |
| `synra-error-guard` | 按需调整 | 覆盖协议不支持、视图过期和预算超限等公开错误，检查错误命名与边界。 |
| `guards` | 调整 | 将兄弟仓库检查切至原生 App，守住 Core 和共享宿主无 GUI 依赖的约束。 |
| `matrix` | 调整 | 覆盖默认、启用 Wasm、无窗口和目标平台组合，区分缺少目标与实际失败。 |
| `doc-links` | 保留 | 继续检查设计文档链接，新增文档从总览可达。 |
| `doc-claims` | 按需调整 | 分开定位旧 App 事实和新工作区事实。未实现的设计不计为已验证声明。 |

## 2. 依赖如何收敛

下图只列目标架构中与本次改动相关的直接依赖。保留 `synra-core` 同时依赖运行时和视图模型的结构，由内核编排两者。插件运行时可以在没有平台渲染器时执行后台任务。

```text
Core
  synra-core ─┬─> synra-plugin-host ──> synra-plugin-api
              └─> synra-plugin-ui   ──> synra-plugin-api
App
  synra-desktop ─┬─> synra-ui ──> gpui
                 └─> synra-host ──> synra-core / synra-ipc / synra-plugin-ui
  mobile-ffi ──────> synra-host
插件
  插件组件 ──> synra-plugin-sdk    （通过 WIT 与运行时交换数据）
```

- `wit/source/` 定义跨语言数据。`synra-plugin-host` 限制组件内存、执行时间和返回规模，提供有界的调用结果。`synra-core` 将结果转换成待校验节点，交给 `synra-plugin-ui` 生成只读视图。两者无需相互依赖。
- `synra-host` 是 App 的共享宿主，注入真实身份、授权和平台能力，向桌面和移动端发布已校验快照与失效通知。渲染器不消费原始 WIT 值，也不能直接调用运行时。
- `synra-ui` 只实现桌面控件、主题、焦点及微动效。插件只选择允许的语义和事件。移动端复用相同的约束，在各自平台渲染。
- 例如 Hotkey 自行选择目标、编排按键和解释业务回执。宿主负责可信确认、校验目标、发送和受控执行。Core 不维护全局选中设备，也不解释插件载荷中的快捷键或手势。

当前 App 的 `synra-host` 已引入 `synra-core` 处理发现、监听、配对与附件传输，同时使用 `synra-ipc`、`synra-store`、`synra-protocol` 和 `synra-plugin-ui`。桌面从 `synra-host` 获取视图类型和快照。每次切换后检查 `cargo tree --locked -p synra-host -e normal`，确保同一 Core 仓库没有混用 Git 和路径两种来源。

原生入口 `listener::receive_request` 替换 `handle_pairing`，每条连接只处理一次配对或普通附件请求。Core 检查握手声明与请求来源一致、附件类型和分块上限，拒绝插件包。宿主核对配对记录，决定是否提示、接受或拒绝，指定独立保存位置。Core 执行分块接收、摘要校验和确认。`report_progress` 只发送进度位图并返回操作结果，发送端在活动窗口中判断重传。当前明文握手不能认证对端身份，配对也不授予自动接收权限。

## 3. 重构 `synra-plugin-ui`

原有 `src/artifact/` 与 `src/session/` 分别处理资源和会话。当前 crate 不创建 WebView，也不负责绘制。新增模块先用单个文件，按职责拆分并将每个手写源文件控制在 300 行内。只向渲染端公开验证后的只读数据。

| `crates/synra-plugin-ui/src/` | 职责 | 必测反例 |
| --- | --- | --- |
| `lib.rs` | 汇总受控入口和公开错误，限制已校验树的构造方式 | 外部代码不能绕过校验直接构造有效快照 |
| `components` | 定义文字、状态、按钮等有限属性与允许事件，逐步扩展设备选择等能力 | 未知组件、越权样式、脚本、伪造可信确认 |
| `layout` | 从节点表解析根和有序子节点，限制尺寸与层级 | 重复 ID、悬空引用、环、多父、孤立节点 |
| `budget` | 累计节点、文本字节、资源和队列用量，在扩容前检查上限 | 整数溢出、超深树、超额解码、事件洪泛 |
| `validation` | 检查入口、组件集、布局和预算，生成不可变树及事件绑定索引 | 平台缺少必需组件、无效资源、半棵树发布 |
| `interaction` | 依据当前树解析节点、事件和值，检查修订与请求去重 | 隐藏或禁用节点、类型不符、旧修订、重放 |
| `session/` | 改造 `UiSessionRegistry`，绑定插件、版本、归属、授权修订、会话代次、有效期和树修订 | 跨插件串用、过期、关闭重开后迟到的响应 |
| `artifact/` | 保留通用解包和路径检查，按清单核验可选资源 | 路径穿越、符号链接、重复路径、解压超额、摘要不符 |

**校验分两层执行。** 解码前由运行时约束内存和数据规模，解码后再验证节点关系与累计成本。初始预算和修订语义以 [P3 的校验与会话设计](./p3-plugin-protocol.md) 为准。原型的 64 个平铺节点上限不能直接当作整棵树的协议限制。

**权限由宿主掌握。** 会话凭据只留在可信侧。入队和执行前都核对身份、代次、当前授权及节点绑定，真正产生副作用时再经过能力与配额检查。关闭页面使前台操作失效，已有后台授权按自身生命周期处理。停用、卸载或撤权必须阻断相应后台操作。刷新失败时禁用旧树，只允许重新读取。

### P3b 如何迁走 App 原型

本小节路径相对原生 App 仓库 `synra-native/`。

1. 固定 `crates/plugin-view/src/lib.rs` 的文字、状态、按钮和非法输入用例。将语义和测试迁到 Core，补充嵌套树、预算边界与绑定测试。SDK 使用 WIT 生成的类型，避免手写第二套协议。
2. 在 `crates/host/src/session.rs` 接入 Core 的已校验树和会话。保留本地发布实例、弱引用和 `Activation` 对旧回调的拦截。实际授权与会话有效性仍由可信宿主复核。
3. 将 `crates/desktop/src/{renderer,preview}.rs` 和测试改为经 `synra-host` 读取快照。预览也经过同一校验入口。继续由桌面管理焦点、滚动及任务释放，见 [G4](./desktop-plugin-renderer.md)。
4. 删除 App 根清单及 host、desktop 清单中对临时包的依赖，移除 `crates/plugin-view/` 并更新锁文件。根清单使用 `crates/*`，检查实际工作区成员。通过 `cargo tree --locked -p synra-desktop` 和源码搜索确认临时包及重复校验器均已退出。

### 删除旧 Web 路径时保留什么

下表中以 `synra-` 开头的路径位于 Core 的 `crates/` 下。

| 核对位置 | 退役内容 | 必须保留 |
| --- | --- | --- |
| `synra-plugin-api`、`synra-registry`、插件 CLI | `runtime.ui.artifact`、`runtime.ui.entry`、`ui.zip`、HTML 模板和专用打包分支 | `runtime.headless.artifact`、签名与摘要、可选 `runtime.view` |
| `synra-plugin-ui/src/artifact/` | `inspect_ui_bytes`、`content_type_for`、`bundle_dir` 等 Web 专属逻辑 | `artifact::unpack`、`ArchiveLimits::package` 及 `serving.rs` 的 `check_package_artifact_path` 等共用检查 |
| `synra-core/src/install/` | `directory/prepare.rs`、`writing.rs` 等入口里的旧页面准备和落盘 | `package.rs` 与 `archive.rs` 的普通包校验、失败清理和安全安装 |
| `tools/synra-plugin-cli/src/` | `build/bundle.rs`、`verify/target.rs` 和模板中的 Web 专用分支 | `build/plan.rs` 等对包内路径、文件和签名的检查 |
| `synra-ipc/src/plugin_ui.rs` 及会话调用方 | `plugin_ui_rpc`、`plugin_ui_ready`、WebView 令牌桥和任意命令转发 | 类型化事件、身份绑定、撤销和到期处理 |

Tauri、Vue、WebView 壳的退出在旧 App 对照清单中跟踪。Core 中按调用方删除专属分支，不能整目录删除解包逻辑。用同一批合法后台包、合法视图包、旧包、篡改包和越界包分别跑 CLI 与安装器，要求结论一致。

## 4. Core 改造顺序与独立验收

每一阶段先在 Core 用夹具、真实组件或无窗口程序验收，再联调 App。Core 测试通过不能代替原生窗口和真实设备的验收。

| 对应阶段 | Core 工作顺序 | 不启动 GPUI 也能验证的退出条件 |
| --- | --- | --- |
| P0–P1 基线 | 记录工作区、依赖树、WIT 产物与当前测试结果。清点 IPC 读写方，修复兄弟仓库检查。 | 代码生成检查通过。CLI、daemon 可独立构建。无窗口测试覆盖设备、配对、拒绝与撤销。缺少原生仓库时联调任务不能显示通过。 |
| P3a 后台链路 | 先扩展生成器和 WIT，再接 SDK、运行时、能力映射与无页面夹具。补设备平台和在线状态、受限通知、对端检查、可信确认请求及受控文件句柄。 | 两端夹具完成选择、授权、定向发送、接收和业务回执。区分已入队、对端失败和超时。跨插件句柄、未配对、屏蔽、取消、撤权及停用均有拒绝测试。 |
| P3b 视图与包格式 | 先落地纯模型和校验，再接 `views` 导出、会话和新清单。同步切换 CLI、注册表、安装与运行时，移除 Web 分支。 | 真实组件走通打开、读取、点击、刷新和关闭。后台组件无需页面也能收发。重复、过期和超限交互无额外效果。CLI 和安装器均接受有效新包、拒绝旧 Web 包及篡改包。 |
| P4–P5 官方插件与移动端 | 将 Starter 和 Hotkey 的真实组件作为回归输入，验证不同平台声明的组件集和前台能力。 | Starter 每次有效点击只增加一次。Hotkey 收发及拒绝路径可复测。缺少采集能力不影响允许的接收动作，无界面宿主不能代用户确认。 |
| P6 输入与负载 | 用 Touchpad 轨迹夹具验证顺序、限流、取消和目标隔离。仅在测量显示瓶颈时增加专用导入。 | 过载时队列有界，切换目标不向旧端继续发送，失焦或撤权后输入停止。保存延迟、丢弃量与分配记录。 |
| P7 清理与冻结 | 清点废弃符号、构建特性、错误目录、模板和 CI。确认生产路径无旧入口。 | 新检出环境按锁文件重建，运行检查矩阵与真实 guest 测试。Core 无 GPUI、Tauri、WebView 依赖。未测平台与跳过项单列。 |

### WIT 变动的最小闭环

1. 只编辑 `wit/source/{types,guest,host}.wit` 契约源。先给 `tools/synra-wit-codegen/src/emit/tests.rs` 增加新类型、导出和能力表断言，再执行 `cargo run --locked -q -p synra-wit-codegen`。
2. 检查汇总 WIT、各消费方副本、`wit/GENERATED.md`、Host trait、能力表与 SDK imports 的差异。同步更新模板和夹具。P3b 按 [P3](./p3-plugin-protocol.md) 验证单 world 方案，未声明视图时不得调用页面入口。
3. 在 Core 根目录执行以下检查。默认特性不能覆盖真实 Wasm 调用。后半段需要已安装 `wasm32-unknown-unknown` 目标，在独立 PowerShell 会话中运行。

```powershell
cargo run --locked -q -p synra-wit-codegen -- --check
cargo test --locked -p synra-plugin-ui -p synra-plugin-api -p synra-core
cargo test --locked -p synra-plugin-host --features wasm-runtime
cargo build --locked --manifest-path crates/synra-plugin-sdk/tests/guest/Cargo.toml --target wasm32-unknown-unknown --release --target-dir target/sdk-guest
$env:SYNRA_RUST_GUEST = (Resolve-Path -LiteralPath 'target/sdk-guest/wasm32-unknown-unknown/release/synra_sdk_fixture.wasm').Path
cargo test --locked -p synra-plugin-host --features rust-guest-tests rust_guest
cargo test --locked -p synra-plugin-cli --features rust-guest-tests --test rust_guest
```

核对实际执行的用例名和数量，过滤后零用例不能签收。阶段结束按[统一验收命令](./verification.md)补齐工作区测试、Clippy、guards 和 matrix。记录失败样本、工具链、目标、特性与复现命令。

## 5. 跨仓库协同

### 检出布局与 CI

| 仓库 | 本地与 CI 约定 | 负责交付 |
| --- | --- | --- |
| `synra-rs/synra-core` | 原生 App 相邻的 `../synra-core`，本机该路径指向 `synra-rust-core` | WIT、SDK、运行时、模型、验包器和 CLI |
| `synra-rs/synra` | 本地 `synra-native/`，CI 同级检出 | 共享宿主、官方 GPUI 控件、桌面渲染器和移动适配 |
| Starter、Hotkey、Touchpad 各自仓库 | SDK 固定本轮 Core 提交，使用同一修订构建的插件 CLI | 插件源码、清单、真实构建产物和回归用例 |

1. **P1 的路径检查已切换。** `tools/guards/src/workspace/native.rs` 查找 `../synra-native`，核对实际解析到的 Core 路径和宿主依赖树。Core 的 `.github/workflows/ci.yml` 将两个仓库同级检出，通过 `SYNRA_REQUIRE_NATIVE=1` 禁止缺失时跳过。旧 App 仅用于历史文档声明检查。
2. **分开执行。** Core 独立任务可在没有兄弟仓库时运行。原生联调任务必须找到正确仓库和指定修订，在 App 根目录用其工具链执行 `cargo check --locked -p synra-host`，另设桌面任务验证 GPUI。基线中 Core 固定 Rust 1.99.1，App 固定 1.100.1。检查子进程实际的 `rustc -V`，避免继承错误的工具链。路径错误、检出失败或意外跳过都不能给出联调通过结论。
3. **分别记录本地和远端结果。** 本地从 Core 根目录设置 `$env:SYNRA_REQUIRE_NATIVE = '1'`，运行 `cargo run --locked -q -p guards`。CI 还需记录两端提交号与实际检出结果，未运行时标记待验证。

### 一次契约变更的交付顺序

1. Core 先提交契约、生成结果、运行时、CLI 和测试，记录完整提交号。用同一修订构建 CLI，避免借用全局安装的旧版本。
2. App 按相邻路径检出该 Core 修订，更新依赖与自己的 `Cargo.lock`。路径依赖的锁文件不能证明实际 Git 提交，联调前记录两个仓库的 `git rev-parse HEAD` 和工作区状态。
3. 各插件更新 SDK 的 Git 修订和各自锁文件，重新构建、验包、签名与安装。分别记录插件提交号、包摘要、视图协议和目标平台。版本不齐时先排查契约漂移。
4. 在 App 内按包名运行格式检查，避免跨路径依赖改写 Core。分别在各仓库运行本仓库命令并核对差异。联调按后台收发、Starter、Hotkey、Touchpad 的顺序逐步扩大范围。
5. 将各提交号、命令、通过与跳过项写到[阶段签收记录](./verification.md)。失败时回到上一组已验证提交和对应的插件包，修正后整组复测。无需为旧 Web 包增加兼容分支。
