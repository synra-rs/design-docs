# 15 · 插件 SDK 与作者契约

> 现状入口（2026-11-04）：[当前实现状态](./CURRENT-STATE.md)。SDK/CLI 从源码固定版本使用；模板的 SDK 版本依赖需要在开发示例中改为选定 Git 提交。输入服务及接收侧能力标注已加入 WIT，通用导入存在不代表每个宿主均实现。

> 本文定义插件作者看到的世界：manifest、构建工具链、Rust/TS SDK、以及"从零到发布"的完整路径。

---

## 1. 插件作者的两种选择

| 路径            | 语言           | 产物                    | 适用场景                          |
| --------------- | -------------- | ----------------------- | --------------------------------- |
| **Rust headless** | Rust           | `plugin.wasm`           | 逻辑、动作、协议解析（**推荐**）    |
| **Rust hybrid**  | Rust + HTML/JS | `plugin.wasm` + `ui.zip` | 需要自定义界面                     |

**不支持**：纯 UI 插件或纯 JS 的 headless 插件。TypeScript/Vue 可用于 hybrid 的 UI 部分，安装包仍必须包含 headless 组件。
理由：headless 的价值在于"跑在内核里、可被内核调度、有强隔离"。纯 JS 做不到（要么同 realm 无隔离，要么 WebView 里被挂起）。

> **对旧插件作者的迁移路径**：旧插件（Vue SPA + `defin` 逻辑混在一起）迁移到 Rust 版时：
> - UI 部分 → 保留为 `ui.zip`（Vue 组件基本能复用）；
> - 逻辑部分 → 重写为 Rust headless（这是必须的，因为逻辑要从 WebView 迁到内核）。

---

## 2. Manifest 规范

### 2.1 文件位置与形式

- 位置：包根的 `synra.json`（或 `package.json` 的 `synra` 字段，二者取其一，**推荐独立文件**）；
- 编码：UTF-8，无 BOM；
- 构建产物里**必须**内联一份规范化后的 `manifest.json`（供内核校验，不依赖包管理器元数据）。

### 2.2 Schema

```jsonc
{
  "$schema": "https://synra-app.dev/schema/manifest/v1.json",

  // ── 身份 ──
  "id": "@synra-plugin/chat",        // 必填。规则见 §2.3
  "version": "1.2.0",                // 必填。semver
  "title": "Chat",                   // 必填（UI 显示名；可本地化，见 §2.5）
  "description": "跨设备聊天",         // 可选
  "icon": "assets/icon.svg",         // 可选。相对包根；内核会校验存在性

  // ── 作者与许可 ──
  "publisher": {
    "id": "synra-official",          // 必填（用于信任与签名）
    "name": "Synra Official",        // 可选
    "url": "https://synra-app.dev"       // 可选
  },
  "license": "MIT",
  "repository": "https://github.com/synra/plugin-chat",

  // ── 兼容性 ──
  "sdk": {
    "min": "1.0.0",                  // 必填：宿主 SDK 最低版本
    "preferred": "1.2.0"             // 可选
  },
  "wit": "synra:plugin@1.0.0",       // 必填：使用的 WIT 世界版本

  "runtime": {
    "headless": {
      "artifact": "plugin.wasm",  // 相对包根
      "stateful": false,               // 是否可在实例间保留内存状态
      "hints": ["cpu-heavy"]           // 可选软提示（宿主可忽略）
    },
    "ui": {
      "artifact": "ui.zip",
      "entry": "index.html",           // zip 内的入口
      "defaultPage": "home"            // 可选：入口文档的 hash 路由
    }
    // 至少填一个；两个都填 = hybrid
  },

  // ── ★ 权限（必填，即使为空数组）──
  "capabilities": [
    { "cap": "log:*" },
    { "cap": "device:list" },
    { "cap": "device:send:*" },
    { "cap": "device:broadcast" },
    { "cap": "storage:local:read" },
    { "cap": "storage:local:write" },
    { "cap": "event:emit:_plugin.@synra-plugin/chat.*" },
    { "cap": "event:subscribe:_plugin.*.*" },
    { "cap": "ui:page" }
  ],

  // ── 声明的动作（可被其它插件或宿主调用）──
  "actions": [
    {
      "name": "send-message",
      "args": { "type": "object", "properties": { "target": { "type": "string" }, "body": { "type": "string" } }, "required": ["target", "body"] },
      "returns": { "type": "object", "properties": { "messageId": { "type": "string" } } },
      "description": "发送一条消息"
    }
  ],

  // ── 声明的分享入口（参与意图匹配）──
  "shareHandlers": [
    { "kinds": ["text", "url"], "description": "识别消息文本" }
  ],

  // ── ★ 自己定义的事件（名字 + payload schema）──
  //    命名空间 `_plugin.<full-plugin-id>.` 由内核强制；这里声明一次，
  //    `synra-plugin build` 会据此生成 Rust 常量，作者不写字符串（[13 §4.3 ⑦](./13-plugin-authoring.md)）
  "events": [
    {
      "name": "_plugin.@synra-plugin/chat.text",
      "payload": {
        "type": "object",
        "required": ["body"],
        "properties": {
          "body":     { "type": "string", "maxLength": 65536 },
          "sentAtMs": { "type": "integer" }
        },
        "additionalProperties": false
      }
    },
    { "name": "_plugin.@synra-plugin/chat.typing",
      "payload": { "type": "object", "properties": {}, "additionalProperties": false } }
  ],

  // ── ★ 要处理的入站事件（基础事件 + 自己的事件）──
  //    基础事件目录见 [04 §6.3](./04-wire-protocol.md)；没声明的不会被投递
  "handles": [
    { "event": "_plugin.@synra-plugin/chat.*" },
    { "event": "_synra.transfer.completed" },
    { "event": "_synra.device.changed" }
  ],

  // ── 依赖（compose）──
  "compose": [
    { "id": "@synra-plugin/format", "version": "^1.0.0", "optional": false }
  ],

  // ── 网络白名单（与 capabilities 里的 network:* 对应；便于 UI 展示）──
  "network": {
    "outbound": [
      { "host": "api.github.com" },
      { "host": "*.example.com", "methods": ["GET"] }
    ]
  },

  // ── UI 页面（UI/hybrid 插件）──
  "pages": [
    { "key": "home", "title": "聊天", "path": "/home", "icon": "chat" },
    { "key": "settings", "title": "设置", "path": "/settings" }
  ],

  // ── 配额建议（宿主可忽略或收紧）──
  "resources": {
    "preferredMemoryMb": 32,
    "preferredTimeoutMs": 2000
  },

  // ── 本地化（可选）──
  "locales": {
    "zh-CN": { "title": "聊天", "description": "跨设备聊天" },
    "en":    { "title": "Chat", "description": "Cross-device chat" }
  }
}
```


```
id ::= scoped | unscoped
scoped   ::= "@" scope "/" name
unscoped ::= name
scope    ::= [a-z0-9][a-z0-9-]{1,38}
name     ::= [a-z0-9][a-z0-9-]{0,63}

推荐：@synra-plugin/<name>（官方）
也允许：@<your-scope>/synra-plugin-<name>
```

**收紧的部分**：必须有 scope（避免命名空间冲突）、长度上限、保留字（`synra`、`core`、`system` 不可作 scope）。

**wire slug**（事件前缀用）：

```rust
/// `@synra-plugin/chat` → `chat`；`@imba97/synra-plugin-notes` → `notes`
pub fn to_wire_slug(id: &PluginId) -> PluginSlug;
```


### 2.4 Manifest 校验（装载期 + CLI verify）

| 检查                                     | 层         | 失败                       |
| ---------------------------------------- | ---------- | -------------------------- |
| JSON Schema 合法                          | 两者        | 拒绝                       |
| `id` 与包名一致                           | CLI        | 拒绝                       |
| `version` 是合法 semver                   | 两者        | 拒绝                       |
| `runtime` 至少一个                        | 两者        | 拒绝                       |
| 声明的 artifact 存在                       | 两者        | 拒绝                       |
| capability 语法合法                        | 两者        | 拒绝                       |
| headless 插件不得声明 `ui:*`               | 两者        | 拒绝                       |
| 缺少 headless 组件或只有 UI artifact        | 两者        | 拒绝                       |
| `network.outbound` 与 `network:*` 能力一致  | 两者        | 拒绝                       |
| `actions[].name` 无重复                    | 两者        | 拒绝                       |
| `events[].name` 在该插件内唯一              | 两者        | 拒绝                       |
| `events[].name` 前缀等于自己的 wire slug     | 两者        | 拒绝（命名空间越权）           |
| `events[].payload` 是顶层 object schema     | 两者        | 拒绝                       |
| `events[].payload` 的 schema 位置无引用、`format`、正则 | 两者 | 拒绝；属性名及 `const` 数据不是 schema 关键词 |
| schema 的字符串类型声明 `maxLength`，schema 和 payload 满足大小、深度及节点预算 | 两者及投递 | 拒绝 |
| `handles[].event` 是基础事件或合法命名空间的事件选择器，允许接收其他包的事件 | 两者 | 拒绝（见 [13 §10-5](./13-plugin-authoring.md)） |
| headless 组件满足整个 WIT world 的必需导出，包括 `lifecycle.on-event` | CLI、原生安装与装载共用静态组件检查 | 拒绝；manifest 声明不替代二进制导入、导出及函数体检查 |
| `pages[].key` 无重复                       | CLI+UI     | 拒绝                       |
| `compose` 无环                             | 装载期      | 拒绝                       |
| `sdk.min` ≤ 宿主版本                       | 装载期      | 拒绝（附升级提示）           |
| `wit` 与宿主兼容                           | 装载期      | 拒绝                       |
| **与已配对设备的 `events` 声明兼容**          | 装载期      | 拒绝激活，明确指出与哪台设备的哪个版本冲突（[04 §6.6](./04-wire-protocol.md)） |
| 图标文件存在且类型合法                       | CLI        | 警告                       |

### 2.5 本地化

`title` / `description` / `pages[].title` 支持本地化：

```jsonc
"title": "Chat",
"locales": { "zh-CN": { "title": "聊天" } }
```

内核解析时按 `env.locale` 选择，回退到默认值。**不做**复杂的 i18n 框架（插件自己处理内容级本地化）。

---

## 3. 构建工具链：`synra-plugin` CLI

### 3.1 目标命令集

以下命令与检查项尚未全部实现；已接通的构建和二进制验证边界见 §3.2–§3.2.1。
模板只有 headless 与 hybrid；纯 UI 模板已移除，公共 manifest 校验拒绝缺少 headless 的插件。

```bash
# 脚手架
synra-plugin new my-plugin --template headless        # Rust headless
synra-plugin new my-plugin --template hybrid          # Rust + 静态 UI，可配置 Vue 等框架构建

# 构建
synra-plugin build                # 按 manifest 的 runtime 声明构建对应产物
synra-plugin build --dry-run      # 只查看构建计划，不执行命令

# 校验（提交前必跑）
synra-plugin verify --dir dist
  ├─ manifest schema + 一致性
  ├─ capability 语法 + domain 适用性
  ├─ wasm imports ⊆ capabilities        ← ★ 关键检查
  ├─ 无禁用 import（sockets / fs preopens）
  ├─ ui.zip 结构、入口、实际字节与 CRC 检查
  ├─ 体积上限
  └─ WIT 版本兼容
synra-plugin verify --dir dist --json        # CI 用：警告也当错误

# 签名
synra-plugin sign --dir dist --key ~/.synra/keys/dev.key
synra-plugin sign --generate-key                    # 生成密钥；私钥由作者安全保存

# 发布
synra-plugin pack --dir dist       # 生成 npm 兼容 .tgz，未上传
synra-plugin publish --index dist/plugin.json       # 检查静态分发文件，不上传

# 尚未实现的开发工具规划（不是当前可执行命令）
synra-plugin dev                   # 监听变更 → 重建 → 热重载到运行中的宿主
synra-plugin dev --host 127.0.0.1:39001   # 指定宿主
synra-plugin test                  # 在沙箱里跑契约测试
```

### 3.2 `build` 做什么

当前 build 在项目根执行，默认输出完整的 `dist/` 安装目录；manifest 的 artifact 路径相对该包根，
不相对源码根。headless 与 hybrid 共用以下链路：

1. 在项目根取得跨进程构建锁，创建独立暂存目录；
2. `cargo build --target wasm32-unknown-unknown --release --message-format=json-render-diagnostics`；
3. 从 compiler-artifact 消息定位当前项目的 cdylib，支持自定义库名与 target 目录；
4. 使用锁定的 wit-component 读取 SDK 的 WIT 元数据，编码并检查完整组件；
5. hybrid 执行显式配置的 UI 命令（可省略），将静态目录打包为 manifest 声明的 ZIP；
6. 将 manifest 快照写入暂存包，使用与 verify 相同的实际组件和 ZIP 检查；
7. 验证成功后整体替换属于当前项目和插件的 `dist/`；普通失败保留上次完整包。
   Windows 的非空目录不能原子覆盖，因此使用旧目录备份、重命名和失败恢复；不承诺替换期间没有短暂缺口。
   下次构建会恢复中断发布留下的旧目录。成功重建不继承旧签名，须重新签名。

默认 hybrid 脚手架包含 Rust headless 和静态 `ui/index.html`，声明 `plugin.wasm` 与 `ui.zip`，
不要求安装前端包管理器。框架项目在 Cargo.toml 中明确配置构建目录、argv 命令及资源来源：

```toml
[package.metadata.synra.ui]
source = "ui/dist"
directory = "ui"
command = ["pnpm", "run", "build"]
```

命令直接以 argv 执行，不自动安装依赖、不猜测包管理器、不拼接 shell 命令字符串；
Windows 上应配置实际可执行入口（例如安装方式提供的 `pnpm.cmd`）。
未声明 metadata 时仅打包静态 `ui/`。source 和 directory 必须在项目内，
资源来源不能与输出目录重叠，链接和特殊文件被拒绝。构建命令是作者信任的本地程序，
作者须让它写入自己的 UI 资源目录，不得写入 CLI 管理的输出和暂存目录。

UI ZIP 按文件名排序、固定元数据，以 stored 条目写入；外层 tgz 负责压缩。
编译、组件化、UI 命令、缺少入口和 ZIP 校验失败均返回失败，不能用旧文件冒充成功。
默认 Rust 源实现生产 guest traits 并调用 SDK export 宏。
真实 headless 与 hybrid 脚手架、tgz 解包、SQLite 安装及重建失败已通过本地链路，
见[本轮记录](../2026-10-25-history/2026-10-27-hybrid-packages.md)。

### 3.2.1 当前 verify 的二进制边界

verify 读取 manifest 声明的 artifact，不以固定 plugin.wasm 或 ui/ 代替实际路径。
它验证二进制组件、嵌套函数体及生产 WIT world 的导入与导出签名，
从实际组件提取函数，并复用宿主能力表检查 imports ⊆ manifest capabilities。
已验证的空导入集可以通过，读取或校验失败必须失败，不能降级为 warning。
未知接口、资源、WASI、错误版本或签名都不能凭名称近似而通过。

manifest 与 Wasm 采用有界读取，UI artifact 必须是 ZIP 文件；检查实际目录记录、入口、CRC 与资源预算。
缺失文件、路径越界、链接、重复条目、读取失败和资源上限均给出失败报告。

| 输入 | 当前上限 |
| --- | --- |
| manifest.json | 1 MiB |
| headless artifact | 复用宿主 MAX_COMPONENT_BYTES |
| UI ZIP 编码大小 | 32 MiB |\n| UI 解包内容 | 2000 个文件、64 MiB |
| ZIP 目录 | 4096 个目录项，包含文件与目录；读取器分配索引前检查 |

构建、verify、原生安装和执行型 PluginSet 装载共用宿主的静态组件检查，
从实际 artifact 提取导入，不接受调用方提供的 imports 或实现布尔值作为证明。
安装在签名、manifest 和组件校验通过后才交给所选引擎编译；静态检查不实例化 Guest。
CLI 的包内 WIT 同样由根契约生成，
完整生成门禁也检查这一资源，外部使用不依赖源仓库的相邻目录。

这里只检查 manifest 声明，不代表用户已经授予这些能力；装载及调用仍须执行授权闸门。
静态验证不执行 Guest 初始化，也不证明目标引擎、平台动作或性能预算已经验收。
完整 UI 打包、manifest 规范化、包身份的其余一致性验收等仍需继续，
本次二进制检查不等于完整 verify 或 M2 完成；证据见 [CLI 记录](../2026-10-25-history/2026-10-26-cli-verification.md)
和[入口收敛记录](../2026-10-25-history/2026-10-27-component-contract.md)。

### 3.3 Rust 插件模板

```toml
# Cargo.toml
[package]
name = "synra-plugin-chat"
version = "1.2.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]

[dependencies]
synra-plugin-sdk = "1.0"
serde = { version = "1", features = ["derive"] }
serde_json = "1"

[profile.release]
opt-level = "s"        # 体积优先
lto = true
codegen-units = 1
panic = "abort"        # ★ guest 侧可以 abort（trap 由宿主捕获）
strip = true
```

```rust
// src/lib.rs
use synra_plugin_sdk::{plugin, ShareItem, ShareDecision, Outcome, Error};

struct ChatPlugin {
    // 插件自己的状态（注意：池化要求无状态 → 状态放 storage）
}

#[plugin]
impl ChatPlugin {
    /// 生命周期：激活
    fn activate(config: ActivateConfig) -> Result<(), Error> {
        synra::log::info("chat plugin activated", &config.locale);
        Ok(())
    }

    /// 生命周期：停用
    fn deactivate() {
        synra::log::info("chat plugin deactivated", &());
    }

    /// ★ 匹配：判断能否处理一个分享项（必须无副作用）
    fn can_handle(item: ShareItem) -> ShareDecision {
        // 示例：识别 GitHub 仓库名或链接
        if let Some(caps) = GITHUB_RE.captures(&item.text) {
            let url = normalize_github_url(&caps);
            return ShareDecision::handled("open-url", json!({ "url": url }));
        }
        ShareDecision::unhandled()
    }

    /// 执行一个动作
    fn execute(action: &str, args: serde_json::Value) -> Outcome {
        match action {
            "open-url" => {
                let url = args["url"].as_str().ok_or_else(|| Error::invalid_argument("url"))?;
                // ★ 这一步在目标设备上执行：调用宿主的系统能力（过闸门）
                synra::platform::open_url(url)?;
                Ok(json!({ "opened": url }))
            }
            _ => Err(Error::unknown_action(action)),
        }
    }
}

static GITHUB_RE: Lazy<Regex> = Lazy::new(|| {
    Regex::new(r"(?i)(?:https?://)?(?:www\.)?github\.com/([\w.-]+)/([\w.-]+)|^([\w.-]+)/([\w.-]+)$").unwrap()
});
```

### 3.4 UI 插件模板（Vue）

```
my-plugin-ui/
├─ synra.json
├─ package.json
├─ vite.config.ts
├─ index.html
├─ src/
│  ├─ main.ts
│  ├─ App.vue
│  └─ pages/
│     ├─ Home.vue
│     └─ Settings.vue
└─ dist/ui.zip            ← 构建产物
```

```ts
// ui/src/main.ts
import { createApp } from 'vue'
import App from './App.vue'

// ★ 不 import 宿主的任何运行时模块。
//   `synra` 由宿主的 initialization script 注入到全局；类型来自 `@synra/client`（[23](./23-client-library.md)）。
//   在 ui/tsconfig.json 里加一行即可，无需 import：
//       "types": ["@synra/client"]
createApp(App).mount('#app')
```

```vue
<!-- ui/src/pages/Home.vue -->
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'
// 只 import 类型；`synra` 是全局的（见上）
import type { DeviceTarget, Unsubscribe } from '@synra/client'

const devices = ref<DeviceTarget[]>([])
const selected = ref('')
const input = ref('')
const error = ref<string | null>(null)
let off: Unsubscribe | undefined

onMounted(async () => {
  synra.ready()                                   // 告诉宿主页面已就绪
  devices.value = await synra.device.list()
  selected.value = devices.value[0]?.deviceId ?? ''
  off = synra.device.onChange(d => { devices.value = d })
})

onUnmounted(() => off?.())

async function send() {
  try {
    await synra.device.send({ to: selected.value, event: 'chat.text', payload: { body: input.value } })
    input.value = ''
  } catch (e) {
    // ★ 结构化错误：判别靠 e.kind / e.code，不解析 message（[11 D1](./11-design-principles.md)）
    error.value = synra.isCapabilityDenied(e) ? '缺少权限：device:send' : String(e)
  }
}
</script>
```


---

## 4. Rust SDK（`synra-plugin-sdk`）

当前低层 API 是生产 WIT 生成的 `host`、`exports`、边界类型与 `export!` 宏。
公开 Outcome、Error、LogLevel、DeviceTarget 等直接来自同一份生成绑定，
不使用宿主 manifest 模型充当 Guest ABI 类型；Guest 不链接签名、协议或宿主运行时依赖。

仓库根目录的 `wit/synra-plugin.wit` 是唯一可编辑的契约；SDK 使用自身携带的
`wit/synra-plugin.wit`，由 `wit-codegen` 同步生成，不能要求消费者拥有源仓库的相邻目录。
修改主契约后先运行 `cargo run --locked -q -p wit-codegen`，再运行
`cargo run --locked -q -p wit-codegen -- --check`；只读检查必须覆盖能力表、Host trait、
可读报告、SDK 导入常量、SDK WIT 与 CLI WIT 资源，缺失或过时均失败且不自动修复。
编译器保证绑定符合包内契约，主契约与包内副本的一致性由生成门禁保证。
本地隔离验证不代表已验证注册表分发，发布仍由业主安排。

下列 namespace 薄封装、`#[plugin]`、类型化 JSON 和内存 MockHost 是目标作者体验，尚未全部实现。

### 4.1 结构（目标封装）

```text
crates/synra-plugin-sdk/
├─ src/
│  ├─ lib.rs
│  ├─ prelude.rs         # `use synra_plugin_sdk::prelude::*;`
│  ├─ macros.rs          # #[plugin] 属性宏
│  ├─ modules/           # 9 个 namespace 的薄封装
│  │  ├─ log.rs
│  │  ├─ event.rs
│  │  ├─ device.rs
│  │  ├─ storage.rs
│  │  ├─ network.rs
│  │  ├─ fs.rs
│  │  ├─ transfer.rs
│  │  ├─ platform.rs
│  │  ├─ action.rs
│  │  └─ env.rs
│  ├─ types.rs           # ShareItem / ShareDecision / Outcome / Error 等
│  └─ testing.rs         # feature = "testing"：内存 mock 后端
└─ bindings/             # wit-bindgen 生成（构建时）
```

### 4.2 `#[plugin]` 宏做什么

```rust
#[plugin]
impl ChatPlugin {
    fn can_handle(item: ShareItem) -> ShareDecision { ... }
    fn execute(action: &str, args: Value) -> Outcome { ... }
    fn activate(config: ActivateConfig) -> Result<(), Error> { ... }
    fn deactivate() { ... }
}
```

展开为：
1. `wit_bindgen::generate!` 的 `export!` 调用（把 `can_handle` / `execute` / `activate` / `deactivate` 映射到 WIT 导出）；
2. 生成 JSON 序列化的适配层（WIT 用 string，Rust 用类型）；
3. **编译期检查**：
   - 函数签名与 WIT 世界一致；
   - 可用受限上下文或 lint 提示匹配阶段的副作用误用；最终拒绝由宿主逐次调用的纯上下文强制，不能靠 Rust trait bound 证明任意调用图无副作用；
   - 返回值类型实现 `Serialize`。

### 4.3 9 个 namespace 的 Rust 形态

```rust
pub mod log {
    pub fn trace(msg: &str, ctx: impl Serialize) { /* host.log("trace", ...) */ }
    pub fn debug(msg: &str, ctx: impl Serialize) { /* ... */ }
    pub fn info(msg: &str, ctx: impl Serialize) { /* ... */ }
    pub fn warn(msg: &str, ctx: impl Serialize) { /* ... */ }
    pub fn error(msg: &str, ctx: impl Serialize) { /* ... */ }
}

pub mod event {
    pub fn emit(event: &str, payload: impl Serialize) -> Result<(), Error>;
    // 接收通过 manifest.handles + lifecycle::Guest::on_event，不注册 Rust 闭包。
}

pub mod device {
    pub fn list() -> Result<Vec<DeviceTarget>, Error>;
    pub fn send(target: &DeviceId, event: &str, payload: impl Serialize) -> Result<(), Error>;
    pub fn broadcast(event: &str, payload: impl Serialize) -> Result<(), Error>;
}

pub mod storage {
    pub mod local {
        pub fn get<T: DeserializeOwned>(key: &str) -> Result<Option<T>, Error>;
        pub fn set<T: Serialize>(key: &str, value: &T) -> Result<(), Error>;
        pub fn delete(key: &str) -> Result<(), Error>;
        pub fn keys(prefix: Option<&str>) -> Result<Vec<String>, Error>;
    }
    pub fn quota() -> Result<Quota, Error>;
}

pub mod network {
    pub fn fetch(req: FetchRequest) -> Result<FetchResponse, Error>;
}

pub mod fs {
    pub fn read(path: &str) -> Result<Vec<u8>, Error>;
    pub fn read_to_string(path: &str) -> Result<String, Error>;
    pub fn write(path: &str, data: &[u8]) -> Result<(), Error>;
    pub fn list(path: &str) -> Result<Vec<DirEntry>, Error>;
    pub fn stat(path: &str) -> Result<FileStat, Error>;
}

pub mod transfer {
    pub fn send(meta: TransferMeta, target: &DeviceId) -> Result<TransferId, Error>;
    pub fn status(id: &TransferId) -> Result<TransferStatus, Error>;
}

pub mod platform {
    pub fn open_url(url: &str) -> Result<(), Error>;
    pub fn open_path(path: &str) -> Result<(), Error>;
    pub fn simulate_keys(chord: &str) -> Result<(), Error>;
    pub fn notify(title: &str, body: &str) -> Result<(), Error>;
    /// None means no text; Some("") is valid empty text. The raw WIT outcome contains JSON null or a JSON string.
    pub fn read_clipboard() -> Result<Option<String>, Error>;
    pub fn write_clipboard(text: &str) -> Result<(), Error>;
    pub fn capabilities() -> PlatformCapabilities;
}

pub mod action {
    pub fn declare(name: &str, schema: ActionSchema) -> Result<(), Error>;
    pub fn invoke(plugin: &PluginId, name: &str, args: impl Serialize) -> Result<Value, Error>;
}

pub mod env {
    pub fn sdk_version() -> String;
    pub fn host_kind() -> PlatformKind;
    pub fn locale() -> String;
    pub fn dark_mode() -> bool;
    pub fn can(capability: &str) -> bool;
}
```


按键动作使用 `synra_plugin_sdk::host::platform_simulate_keys("Ctrl+Shift+S")`，返回 WIT `Outcome`。声明并取得 `platform:simulate-keys` 授权后才可以调用。每次请求一个主键，前面可以有互不重复的 `Ctrl`、`Alt`、`Shift`、`Meta`。支持 A–Z、0–9、F1–F12、方向键及 `Enter`、`Tab`、`Space`、`Backspace`、`Delete`、`Escape`、`Home`、`End`、`PageUp`、`PageDown`、`NumpadAdd`。

输入忽略大小写及各段前后的 ASCII 空格。macOS 上 `Ctrl` 对应 Control，`Alt` 对应 Option，`Meta` 对应 Command。Windows 的 `Meta` 对应 Windows 键，X11 对应 Super。将旧的 `^c`、`{LWIN}e` 和 `cmd+c` 分别改为 `Ctrl+C`、`Meta+E` 和 `Meta+C`。数字键盘的加号写作 `NumpadAdd`。

### 4.4 错误处理

```rust
#[derive(Debug, thiserror::Error)]
pub enum Error {
    #[error("capability denied: {capability}")]
    CapabilityDenied { capability: String, declared: Vec<String> },

    #[error("quota exceeded: {quota}")]
    QuotaExceeded { quota: String },

    #[error("rate limited: retry after {retry_after_ms}ms")]
    RateLimited { retry_after_ms: u64 },

    #[error("device not found: {device_id}")]
    DeviceNotFound { device_id: String },

    #[error("device offline: {device_id}")]
    DeviceOffline { device_id: String },

    #[error("invalid argument: {detail}")]
    InvalidArgument { detail: String },

    #[error("path not granted: {path}")]
    PathNotGranted { path: String },

    #[error("host not supported: {capability}")]
    Unsupported { capability: String },

    #[error("internal: {message}")]
    Internal { message: String },
}
```

**关键**：错误是**结构化的**，插件作者可以 `match` 出 `CapabilityDenied` 并降级，而不是解析字符串。

---

## 5. 测试与开发体验

### 5.1 本地测试（无宿主）

```rust
// SDK 的 testing feature 提供内存后端
#[cfg(test)]
mod tests {
    use synra_plugin_sdk::testing::*;

    #[test]
    fn recognizes_github_repo_shorthand() {
        let host = MockHost::builder()
            .grant("log:*")
            .device("laptop", DeviceTarget { id: "…".into(), name: "Laptop".into(), kind: DeviceKind::Desktop })
            .build();

        host.with(|| {
            let decision = ChatPlugin::can_handle(ShareItem::text("imba97/smserialport"));
            assert!(decision.handled);
            assert_eq!(decision.action.unwrap(), "open-url");
        });

        // 断言没有调用任何有副作用的 host function
        assert!(host.audit().is_empty());
    }

    #[test]
    fn open_url_requires_capability() {
        let host = MockHost::builder().build();   // 无 platform:open-url 授权
        host.with(|| {
            let err = ChatPlugin::execute("open-url", json!({ "url": "https://x.com" })).unwrap_err();
            assert!(matches!(err, Error::CapabilityDenied { .. }));
        });
    }
}
```

### 5.2 契约测试（`synra-plugin test`）

在**真实沙箱**里跑一遍：

```
1. 用 wasmtime 实例化插件的 wasm
2. 校验 imports ⊆ manifest capabilities
3. 调用 can_handle 一批 fixture 输入，检查无副作用（audit 为空）
4. 调用 execute，检查返回结构
5. 测 fuel 消耗（是否在预算内）
6. 测内存峰值
7. 输出报告
```

### 5.3 `synra-plugin dev` 热重载

```
1. 监听源文件（cargo watch 语义）
2. 变更 → 重建 → 写 dist/plugin.wasm
3. 通过本地 socket 通知运行中的宿主（`synra-plugin dev` 注册的端口）
4. 宿主：停用该插件 → 重新装载新 artifact → 激活
5. 插件 UI（若有）通过 WebView reload 生效
```


---

## 6. 发布

### 6.1 打包格式

```
<name>-<version>.synra         # 实际是 tar.gz
├─ manifest.json               # 规范化后的 manifest
├─ plugin.wasm                 # headless artifact（若有）
├─ ui.zip                      # UI artifact（若有）
├─ signature.json              # ed25519 签名
├─ LICENSE
├─ README.md
└─ CHANGELOG.md
```

### 6.2 Registry 发布（npm 兼容）

```jsonc
// package.json（用于发布到 npm 兼容 registry）
{
  "name": "@synra-plugin/chat",
  "version": "1.2.0",
  "files": ["manifest.json", "plugin.wasm", "ui.zip", "signature.json", "README.md", "LICENSE"],
  "synra": { /* manifest 内联，便于预检与搜索 */ }
}
```

`synra-plugin publish`：
1. 跑 `verify --strict`；
2. 打包；
3. 签名（若无密钥则提示 `keygen`）；
4. 上传到 registry（`PUT` 或 npm publish）；
5. 打印安装命令与校验摘要。

### 6.3 密钥管理

```bash
synra-plugin keygen --out ~/.synra/keys/dev.key
# 生成 ed25519 密钥对；私钥权限 0600，公钥写入 manifest 的 publisher.pubkey
# ★ 建议：CI 里用环境变量 SYNRA_PLUGIN_KEY 提供私钥，不落盘
```

**信任与验证链**见 [16 插件同步与分发](./16-plugin-distribution.md) §3。

---

## 7. 从旧插件迁移的检查清单

对一个旧 Vue 插件，迁移步骤：

- [ ] 写 `synra.json`：把 `package.json` 的 `synra` 字段 + `entries.ui` 转成新的 `runtime.ui`
- [ ] 提取逻辑：把 `src/lib/**` 与 `src/index.ts` 里与 `PluginBridge` 交互的部分，重写为 Rust headless（`can_handle` + `execute`）
- [ ] 保留 UI：`pages/**` 与 `components/**` 基本可复用；把"注入 bridge"换成全局 `synra`（[23](./23-client-library.md)）
- [ ] 替换 API：
  | 旧 | 新 |
  | -- | -- |
  | `bridge.usePairedDevices()` → `pairedDevices` ref | `await synra.device.list()` + `synra.event.subscribe('_synra.device.*', ...)` |
  | `bridge.send({ event, target, payload })` | `await synra.device.send(target, event, payload)` |
  | `bridge.broadcast({ event, payload })` | `await synra.device.broadcast(event, payload)` |
  | `bridge.fetch(input)` | `await synra.network.fetch(input)`（**受闸门**） |
  | `bridge.readFile({ path })` | `await synra.fs.read(path)`（**沙箱内**） |
  | `bridge.useClipboard()` | `await synra.clipboard.read()/write()` |
  | `bridge.usePreferences()` | `await synra.storage.get/set()` |
  | `useSynraPluginEnvelope()` | `synra.event` |
  | `defineComponent` + `SynraPlugin` 类 | WIT `lifecycle.activate/deactivate` |
- [ ] 移除 `provide` 包装与任何 bridge 对象（宿主只注入全局 `synra` 门面）
- [ ] 把 capability 声明从字符串数组改成 `{ cap: "..." }` 数组（支持可选性）
      ★ **前半已经做了，后半没有 —— 而且"支持可选性"这个说法是错的。**
      `synra-plugin-api` 的 `CapabilityDeclaration`（`manifest/types.rs:190`）现在确实是
      `{ cap, reason }` 结构，不再是字符串数组。
      但它**没有 `optional` 字段**：`reason` 是"作者为什么想要它"，是给人看的文案，
      不是"没有它也能用"的声明。所以当前 manifest **无法表达可选性**，
      每一条声明都只能按"必需"理解。
      这不是小事：`plugins_consent_respond`（app 侧，本次新增）要决定"用户拒绝某条之后插件还算不算被信任"，
      而它能依据的只有这个字段。现在的规则是**拒绝任何一条即不信任** ——
      在没有可选性表达的前提下，这是唯一不是凭空发明的规则。
      要支持可选性，加的是 `CapabilityDeclaration::optional`，然后改那一处判断。
- [ ] 跑 `synra-plugin verify --strict`
- [ ] 在真实宿主里 `synra-plugin dev` 验证

---

## 8. 当前实施与历史记录

当前作者入口与构建契约见 §3–§4，剩余验收见 [19 M2](./19-roadmap.md)。
早期实现清单与第 180 轮观察已归档到 [SDK 旧观察](../2026-10-25-history/sdk-observations.md)，
其中版本、行号、测试数量和阻塞推断只表示当时状态，不能用作当前验收证据。
