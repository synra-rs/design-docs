# P3a 设备列表与本机变更通知验证

2026-12-18 · Windows x86_64 MSVC · [设备协议](./p3-plugin-protocol.md#p3a-设备选择与刷新) · [验收矩阵](./verification.md)

本轮验证无界面 Wasm 组件能否在获得授权后选择设备、感知变化并重新读取。宿主决定可见范围和网络可达性，插件决定选哪台设备、如何排序、是否发送请求。测试不会修改日常资料或发布插件。

## 读取与授权

1. 组件通过生成的 SDK 调用 `device-list`。引擎在执行前统一检查能力、配额和审计。Wasmtime linker 直接返回 WIT 类型，测试组件为了断言才将结果整理为以 ID 为键的 JSON。
2. Core 的 `plugin::device_targets` 供原生桌面和守护进程共用。SQLite 在同一个读事务内检查该插件启用、信任及实际授权，过滤屏蔽项，只读取 ID、名字和平台。双连接测试在读取中途修改授权和配对，确认不会把旧授权和新设备拼成结果。
3. 数据库锁释放后再读取发现状态。返回的 `online` 取决于近期路由，持久化地址不能让设备显示在线。未识别的平台不展示。ID 损坏返回 `storageFailed`，修复后同一组件可继续查询。
4. 真实组件覆盖 Android、iOS、桌面和无界面类别，验证没有地址、有历史地址、屏蔽和解除配对。运行中撤权会使旧动作修订失效，重新获取修订仍会收到 `capabilityDenied`，不会把拒绝解释为没有配对。

## 订阅与恢复

`_synra.device.changed` 只由本机原生宿主发出。运行实例变化时筛选同时具备列表和订阅许可的实例。投递时再次检查清单、实例、最新授权和匹配的 `handles`。只传空对象，不带设备详情或伪造的发送插件身份。后台线程处理回调，GPUI 窗口不参与。

| 操作 | 检查结果 |
| --- | --- |
| 发现尚未配对的设备 | 插件未写入选择器缓存 |
| 回环配对、模拟离线、再发现 | 依次收到 3 次通知，每次回调主动重读，结果与手动查询一致 |
| 撤回 `device:list` 再解除配对 | 第 4 次投递被拒，旧实例没有再执行。停用后宿主不再为它比较设备列表 |
| 注入非法 ID，移除全部记录后恢复 | 错误期间不发送空列表，恢复后回调重读并得到空结果 |
| 同一批实例等待时连续发出 100 次变化提示 | 待处理队列合并为一次。实例集合切换后独立排队，旧通知不能转交给新实例 |

通知与其他事件共享容量和字节预算，保留期限为 5 秒。插件首次加载或重回前台仍需主动查询。原生宿主在队列满时保留上次有效快照并尝试重新入队。守护进程本轮只接入列表读取，未接入原生桌面的快照通知循环。

### 队列满后的本地通知

[原生 App 1d5009f](https://github.com/synra-rs/synra/commit/1d5009f278812868ad20e83f42c58ed9fde53a15) 仅对收到 `RateLimited` 且尚未入队的本机设备刷新提示重试。首次间隔 100 ms，翻倍至最多 1 秒，首次拒绝后 5 秒内最多再尝试 7 次。新变化合并到原提示，不延长这轮期限。列表恢复为原值、读取失败或订阅消失时停止当前重试。读取失败仍保留最后有效的比较基准，恢复时重新判断。

重试本身不访问 SQLite、不生成新快照，也不重放已接收的通知、业务消息或输入操作。真正投递后仍由插件调用受控接口读取当前列表。通知不保证必达，超过期限后仍需由设备刷新或插件主动查询恢复。

回环测试只注入一次队列拒绝，后续使用真实 Core 和 Roundtrip Wasm。无新设备变化时，插件收到一次有效提示，缓存包含新增设备，宿主快照修订号未再次增长。另以可控时间验证休眠越过期限后停止重试。

## 签名到安装

第一次联调时，CLI 对自己签出的包验签成功，原生宿主却在 `signature` 阶段拒绝同一份纯 Wasm 包。排查发现，双方对清单原文计算的 SHA-256 字节一致，CLI 将清单也编码成了 SRI 串。安装、加载及授权记录使用十六进制清单摘要。

[签名修复 b97bbe7](https://github.com/synra-rs/synra-core/commit/b97bbe758b1c785e05ad3528929e94d0ed4158b9) 让 CLI 直接使用宿主的两种摘要函数。保留按原始字节校验、拒绝篡改及密钥信任检查。曾经用错误格式签出的测试包应重新签名。未给旧格式增加回退分支。

新增回归位于 `tools/synra-plugin-cli/tests/rust_guest/headless.rs`。测试用 CLI 创建独立工程并构建组件，签名后将目录打成 `.synra`，经真实 Wasmtime 后端审核、确认指纹并写入临时安装目录。只运行 CLI 自验无法发现这种差异。

复测独立插件时，先复制各自的 `dist`，使用一次性测试密钥运行 `sign --dir <副本> --key <测试密钥>`，随后删除私钥。用 `sign --dir <副本> --verify <副本>/signature.json` 验签。`pack` 生成的 `.tgz` 仅用于核对发布包结构。原生宿主读取的是 `package_directory` 从同一份签名目录生成的 `.synra`。未发布任何制品，也未导入日常用户的信任库。

## 联调版本和制品

[桌面 App 65617d3](https://github.com/synra-rs/synra/commit/65617d3c830707237be479dd6d29aff9181e2ac3) 使用相邻的 [Core b97bbe7](https://github.com/synra-rs/synra-core/commit/b97bbe758b1c785e05ad3528929e94d0ed4158b9)。三份插件的 `Cargo.toml`、`Cargo.lock` 和 CI 安装的 CLI 均固定到这个完整修订。四份清单的 `sdk.min` 都为 `0.2.0`。仅验证本地 Windows 构建，未运行远端 CI。

| 组件、版本和提交 | Wasm 字节 | 实际导入数 | 原生宿主结果 | 签名 `.synra` 的 SHA-256 |
| --- | ---: | ---: | --- | --- |
| [roundtrip 1.0.0 · 65617d3](https://github.com/synra-rs/synra/commit/65617d3c830707237be479dd6d29aff9181e2ac3) | 89158 | 4 | 纯 Wasm，安装、授权、启用、查询、撤权通过 | `3F7B23F7E67D8D0B94E124B90311AE1EE297DF3E5F23832F9951DEE03ADE633E` |
| [starter 0.2.6 · b06ff49](https://github.com/synra-rs/synra-plugin-starter/commit/b06ff49510bbf928387b5a3c33a35bc38801899c) | 115623 | 10 | 含 Web 页面，审核时拒绝 | `441E1FC66F0A362C9D8A2E07A20BF65D16D0F0932F8960720A3A2523A52FFED0` |
| [hotkey 0.1.0 · eaebfd0](https://github.com/synra-rs/synra-plugin-hotkey/commit/eaebfd01f20e52d9f61f647b85238d7c8edee33c) | 103529 | 5 | 含 Web 页面，审核时拒绝 | `53C534DC00FC7B2A7B8AAA1F19B0A965077BE9A945023CD096AED22619875C90` |
| [touchpad 0.2.0 · 18d9cfc](https://github.com/synra-rs/synra-plugin-touchpad/commit/18d9cfc4b27d458c71533dc4982c52590fc72d8a) | 171411 | 2 | 含 Web 页面，审核时拒绝 | `7DF4DFD2EBF16B91CC27767A1030C716F3FBB4D0FD7FD6EFE512B5AF27DD84A3` |

四份包均通过 CLI 验证和签名校验。原生安装检查使用临时宿主、回环网络与空资料。纯 Wasm 包首次安装后没有自动获权或启动。其余三份包保留 `runtime.ui` 和 `ui.zip`，宿主在写入前返回仅支持纯 Wasm 的提示。签名不能绕过运行时限制。尚无插件使用 P3b 原生视图协议。

上表摘要只定位这一批本地文件，重复签名会改变摘要。本机目录为 `synra-native/target/contract-1797527966433/`，归入忽略的构建目录。临时实装程序未提交，签名到安装的固定回归保留在 Core。

## 检查范围

| 范围 | 本轮实测 |
| --- | --- |
| Core | 设备契约提交时工作区通过 3,550 项，忽略 5 项。工作区 Clippy、9 份 WIT 生成物和 12 项守卫通过。构建矩阵 7 项通过，含 Android 编译。关闭插件、wasmi、移动端 AOT 和关闭 TCP 这 4 项未支持，跳过 |
| 签名修复 | 在后续仅涉及 CLI 的提交上复跑 CLI 的 156 项单测、8 项集成测试、3 项真实组件测试、带 `rust-guest-tests` 的 Clippy 和 12 项守卫。构建元数据为 `b97bbe7`，工作区干净 |
| 原生 App | 格式和全特性 Clippy 通过。串行运行包含忽略用例的 48 项测试全部通过，含 14 项宿主插件测试。宿主生产依赖无 GPUI，桌面使用 GPUI 0.3.0，无 Tauri、WRY 或 WebView2 |
| Starter、Hotkey、Touchpad | Rust 单测依次通过 6、4、25 项，原有前端测试通过 20、29、24 项。格式、Clippy、最低 Rust 1.88、本机与 Wasm 目标、前端 lint 和类型检查通过 |
| Windows | 一万条数据、回环配对、附件拒绝与接收、授权与撤权通过。第 10、30、50 次隐藏恢复均为 528 个进程句柄、18 个 USER 和 39 个 GDI 对象。Explorer 拒绝访问，错误码 5，真实托盘跳过 |

最终桌面 Release 为 37,786,624 字节，SHA-256 为 `77C66032BB76BB1E8358AD15ABB2D9C14575CB866C8C2B01DA6733D6630555E8`。二次构建复用了 Core 和桌面编译结果。窗口回归在签名修复前执行，修复仅涉及独立 CLI。尚未验证真机跨网、手机界面、设备身份认证或对端插件配置查询。

## 插件生命周期耗时

在 Windows 同一开发机上运行 `./scripts/measure-plugin.ps1 -Samples 20`，每次单独启动 Release 测试进程，使用两份新资料和回环配对。计时包含相应宿主快照的发布。原始数据在本机 `synra-native/target/plugin-20261218-012816.csv`，20 行的组件 SHA-256 均为 `A6D1B2C22E7B824862A33A19B8B514B32DB8D86C5F3444CC8C206E3599BE1345`。

| 测量区间 | 中位数（ms） | 最近秩 P95（ms） | 最小至最大（ms） |
| --- | ---: | ---: | ---: |
| 审核至确认安装完成，含首次编译 | 229.94 | 278.51 | 213.31–335.39 |
| 提交授权至首次激活 | 6.46 | 8.14 | 6.03–9.57 |
| 停用后重新启用至新实例激活 | 5.22 | 7.71 | 4.40–8.02 |

这里没有单独测量 `device-list` 调用或设备变更到回调的延迟。组件和运行条件与前次采样不同，不能据此将耗时差异归因于本轮改造。

## 复测入口

- 在 Core 执行 `cargo clippy --locked --workspace --all-targets -- -D warnings`、`cargo run --locked -q -p synra-wit-codegen -- --check` 和 `cargo test --locked --workspace`。设置 `SYNRA_REQUIRE_NATIVE=1` 再运行 `guards`，同机提供 Android NDK 后运行 `matrix`。
- 在原生 App 执行 `./scripts/roundtrip.ps1`。它用同一份 Core 源码构建 CLI、生成 Wasm 组件并验包，再以串行模式运行包含真实组件的插件测试。仅执行默认 `cargo test` 会跳过这些用例。
- 在各独立插件执行 `cargo fmt --all --check`、两种目标的 Clippy 和 Rust 1.88 检查、`cargo test --locked`、`pnpm run lint`、`pnpm run check` 及 `pnpm test`。使用同一 Core 生成的 `synra-plugin build` 和 `synra-plugin verify --dir dist`。

在 Core 根目录复测 CLI 与签名安装时，先构建真实 SDK 模块。Windows 上请等引用同一 `target/debug/synra-plugin.exe` 的构建退出后再切换 Cargo 特性，避免文件占用。

```powershell
cargo build --locked --manifest-path crates/synra-plugin-sdk/tests/guest/Cargo.toml `
  --target wasm32-unknown-unknown --release --target-dir target/sdk-guest
if ($LASTEXITCODE) { throw 'SDK 测试模块构建失败' }
$env:SYNRA_RUST_GUEST = (Resolve-Path 'target/sdk-guest/wasm32-unknown-unknown/release/synra_sdk_fixture.wasm').Path
cargo test --locked -p synra-plugin-cli --features rust-guest-tests --test rust_guest
```
