# P4 原生插件开发模板与本地安装

[重构总览](./README.md) · [原生插件协议](./p3-plugin-protocol.md) · [Starter 与 Hotkey](./p4-hotkey.md)

2026-12-18，Windows x86_64。开发者可以从空目录生成项目，使用 Rust 构建一个 Wasm 组件，再交给 Synra 审核安装。模板不需要 Node.js，也不链接 GPUI。页面由桌面宿主使用 `synra-ui` 渲染。

## 选择模板

| 命令 | 产物 | 运行方式 |
| --- | --- | --- |
| `synra-plugin new @acme/worker` | `src/lib.rs`、无额外权限的清单 | 只有后台逻辑，插件管理没有打开页面按钮 |
| `synra-plugin new @acme/native-demo --template native` | 另加 `src/view.rs` 和 `runtime.view` | 有状态实例提供原生页面，唯一按钮绑定为 `increment` |

每个项目独立声明 Cargo 工作区，生成的 `rust-toolchain.toml` 使用 Core 的编译器版本及 `wasm32-unknown-unknown`。模板将 SDK 固定到包含本轮 WIT 的 Git 修订。SDK 的版本号不足以区分开发中的 WIT 变更，首次构建后应提交锁文件。

在已安装匹配 CLI 的环境下进入生成目录，运行下列命令。桌面安装包用 `.synra` 扩展名。不指定输出名时仍生成注册表用的 `.tgz`。

```powershell
cargo test
synra-plugin build
synra-plugin verify --dir dist
synra-plugin pack --dir dist --out plugin.synra
```

本地归档只接受清单、一个声明过的 Wasm 组件和可选签名，不遍历项目目录。私钥、源文件、构建标记和本地授权不会打包。临时归档成功后才替换成品。检查后丢失签名会拒绝替换。`--registry` 和 `--index` 不能与本地包混用。

## 授权与状态

| 场景 | 预期及验证方式 |
| --- | --- |
| 用户允许运行，拒绝 `device:list` | 真实 GPUI 页面显示“未授权”，仍可点击计数。没有设备行。另一个真实客体跳过 `env-can` 直调时只收到 `capabilityDenied` |
| 用户允许设备读取 | GPUI 显示已配对的在线设备 Pocket。开发者可以刷新页面重新读取列表，模板没有订阅持续通知 |
| 没有配对设备或查询失败 | 生成项目自身的 Rust 测试分别比较“暂无配对设备”和“设备读取失败，请刷新”，不显示内部报错 |
| 同一点击重复提交 | CLI 的真实 Wasmtime 测试向同一实例发送同一个请求两次，拒绝第二次，重新读取两次均显示 1 |
| 关闭并重开 | 新会话从 0 开始。旧请求无法影响新会话。卸载前先撤销授权并确认实例已停止 |

`optional` 默认为 `false`。显式声明为可选且被用户拒绝的能力，只参与加载时的导入核对。Core 在实例中只保存真正授予的权限。宿主对每次调用继续执行权限检查。未声明的导入和被拒绝的必需导入仍然阻止启动。

## 实窗复测

在相邻的 Core 和 App 仓库准备好 Rust 工具链后，于 `synra-native` 目录用 PowerShell 7 运行 `.\scripts\native-template.ps1`。脚本创建独立临时目录，调用本地 CLI，直接解析模板固定的远端 SDK。它运行格式、单元测试和 Wasm Clippy，再构建、验包、用一次性密钥签名、验签、打包，最后在两个回环资料中打开安装审核。

脚本通过隔离资料传入包路径，跳过系统文件选择器。键盘确认安装并打开页面，测试程序调用宿主管理接口变更权限、启用和卸载。截图位于 `target/render-template` 的 `template-review.png`、`template-denied.png` 和 `template-paired.png`。脚本清理临时项目与密钥，保留共享编译缓存。

## 注册表与公开文档

在项目目录使用同一份 `dist`，以 `@your-scope/hello-synra` 为例。归档文件名包含插件名和版本，避免不同插件或版本互相覆盖。

```powershell
synra-plugin pack --dir dist --out bucket/@your-scope/hello-synra-0.1.0.tgz --index
synra-plugin publish --index bucket/@your-scope/hello-synra.json
```

指定输出文件时，索引位于压缩包旁边。若同名索引属于另一作用域，打包会拒绝合并。远端两者均位于 `@your-scope/`。不带地址的索引通过相对路径寻找归档。使用绝对链接时，`--index` 和 `publish --base` 都传入作用域之前的根地址。

后台和原生模板各跑三组，分别使用默认布局、自定义相对地址、自定义绝对地址。全部通过离线校验。`upload --dry-run` 输出的两条目标地址均包含作用域。没有上传到注册表或外部存储桶。

文档站的 `types/manifest/` 拆分维护身份、运行入口、服务和共用约束。`scripts/manifest-schema.ts` 生成可离线使用的单文件清单 Schema。校验覆盖两份合法清单和 12 份非法清单。另用 CLI 两种模板、公开入门示例、回环样例、Starter、Hotkey 和 Touchpad 共 7 份实际清单交叉验证。后面三个仍使用 Web 页面，通过结构检查不代表能在原生宿主安装。

## 本轮验证

| 范围 | 结果 |
| --- | --- |
| Core | 全量 3,574 项通过，5 项忽略。CLI 单元测试 159 项包含在总数内。另跑 4 项真实 Rust 客体测试。Clippy、WIT 和 12 项架构检查通过。构建矩阵 7 项通过，4 项跳过 |
| 桌面 | 工作区 79 项通过，格式和 Clippy 通过。1 万台设备演示、真实双端回环及签名模板安装通过。50 次窗口生命周期测试中第 10、30、50 次的句柄、USER、GDI 计数均为 524、17、39。Explorer 拒绝访问托盘，真实托盘操作未验证 |
| 三个独立插件 | Rust 测试分别通过 6、4、25 项。检查 Rust 1.88、格式、Clippy、Wasm 构建、现有 UI 检查和测试。该轮只更新工具链 |
| 文档站 | `pnpm ready` 和 `pnpm build` 通过。20 对双语页面结构一致，42 份公开内容检查通过 |

签名模板的 Wasm 组件为 38,186 字节，实际使用 3 个宿主导入，SHA-256 为 `88B6929F77A39081AFDD3845E688BC00327BE05D51C72669F0E649B1CF0154EE`。每次脚本使用新密钥，签名包摘要会变。桌面 Release 产物为 38,625,792 字节，复查构建缓存命中后 SHA-256 仍为 `F0A4224F3BB9B4D71F3B38CC4CD74163D14C9C65FBB8CAEB14D04926136EB7C3`。

本次验证使用 [synra-core e9c2910](https://github.com/synra-rs/synra-core/commit/e9c2910b16e0012602772bd0df7477dd41b34c70)、[synra-core bc5c46b](https://github.com/synra-rs/synra-core/commit/bc5c46b87a19c4d15e763906828cc159efff4100)、[synra dde1a1b](https://github.com/synra-rs/synra/commit/dde1a1bde0a6f002960958e2cb5e2bf7a3df25da)、[synra-plugin-starter 9b848ae](https://github.com/synra-rs/synra-plugin-starter/commit/9b848ae051357e46980bcf4d1c22071bf680e10c)、[synra-plugin-hotkey 1431923](https://github.com/synra-rs/synra-plugin-hotkey/commit/1431923cda0f4aecc04d8f9f523e556fb05f0faf)、[synra-plugin-touchpad a1c46ea](https://github.com/synra-rs/synra-plugin-touchpad/commit/a1c46eaba8f9101dd3722ba8dbe390a0e44bc2cc)、[docs 31d47a8](https://github.com/synra-rs/docs/commit/31d47a8b0ce5d3750476f8f35ea642fd7a044965)。

模板内 SDK 固定为 `e598589`，三个独立插件的 SDK 和 CLI 固定为 `e9c2910`。文档站使用的 CLI `bc5c46b` 额外包含静态索引修复。这三个版本使用同一份 WIT。

## 未覆盖项

模板仅验证开发路径。后续[独立 Starter](./p4-starter-verification.md) 已移除 Web 页面，逐项记录了诊断、剪贴板和应用操作的实际结果。Hotkey 与 Touchpad 的原生输入、跨机和移动端验收另计。中英文和主题已验证不同打开上下文，同一页面内实时切换语言、主题及窗口缩放仍待测。尚未验证外部注册表发布和真机下载。
