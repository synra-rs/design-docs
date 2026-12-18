# P7 宿主与插件隔离验证

2026-12-18 · [切换判定](./p7-cutover.md) · [视图协议](./p3b-protocol-verification.md) · [App ea72776](https://github.com/synra-rs/synra/commit/ea7277695d8fdbf4ddaa1c82741dbdd82cf6a092) · [Core 58a9779](https://github.com/synra-rs/synra-core/commit/58a9779f1b8ea91a330033ee1f07590b8c667644)

## 新插件是否需要宿主配合

同一对宿主程序、同一份 SDK Wasm 组件，先使用测试插件自带的 ID，再现场生成 `@external/plugin-<随机后缀>`。第二次仅修改清单及调用参数。完整事件名由命名空间、插件身份和事件后缀组成，宿主编译时不知道第二组身份和事件全名。

- 使用两份独立资料，回环发现、配对，分别审核包、安装、授权、启用。尚未创建插件窗口即可执行动作。
- 发送一次请求并核对接收端存储、回复、发送端本地事件、请求号及跟踪号。错误动作、其他所有者的事件和未声明事件均拒绝。
- 接收端撤权后不再处理消息，解除配对后不能再发送。发送端撤权后拒绝业务动作。
- 两端卸载后目录为空且无读取错误，旧插件凭据既不能执行动作也不能打开页面。用例通过，已纳入 Windows 插件检查脚本的必过清单。

## 生产代码审查

| 区域 | 核对结果 |
| --- | --- |
| Rust 宿主、GPUI、移动绑定及 Android 主源码 | 未发现以三个官方插件完整 ID、业务事件全名或 Starter 专属动作名路由的生产分支。系统全局快捷键与通用触控采集类型独立于插件身份 |
| 模拟与测试 | 回放录制使用 Touchpad 身份，位于 `cfg(test)`。Roundtrip 的构造器仅供测试或 `test-peer` 使用。GPUI 实窗测试由 `smoke` 功能隔离 |
| 示例与开发工具 | Android 回环对端示例和独立插件脚本使用目标包名。工作流固定外部插件版本。已更新手动 Android 回归使用的 Hotkey、Touchpad 版本并核对清单、SDK 和本地验包结果 |
| 文档与历史记录 | 指南、历史验收和迁移说明保留业务名称。仅在相应版本下复现，当前要求见视图协议 |

## 发布产物检查

`scripts/host-boundary.ps1` 分块读取 Windows 可执行文件、Android 发布 APK 的全部标准 DEX 文件及两种架构的 `libsynra_mobile.so`。检查三个官方插件、测试插件 ID 和 Starter 专属动作名，覆盖单字节文本与 UTF-16LE。跨块保留最长匹配所需的后缀。APK 内的插件包仍由独立规则拒绝。

检查规则已加入两端工作流，完整发布产物检查在各自的打包脚本中执行。回归覆盖偏移未对齐、跨块、压缩的第二份 DEX 和原生库。正向对照使用含 `smoke` 的真实测试程序，按预期命中 `@acme/roundtrip`。字面量扫描不能识别运行期拼接、压缩资源及所有分支，须与源码审查及外部包实测结合。

| 本轮检查的文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| Windows x64 Release | 43,549,184 | `51D10973F14548BFB55E1D75EF5CB8B8C7B2425D018C3BA72145CF1ABA1F6CAC` |
| Windows x64 预览安装包 | 10,879,650 | `4ADE4562839D72E64863D3EDF4B8A60DE56B4C3A93D7EB56AF4D5DFE1B6AE7A7` |
| Android 未签名 Release | 52,510,715 | `B86ACA3248F62BABD9E183FD0BC90F6CB253A25139EFC7220E8D17FCA9E06AA6` |

Windows 以本轮源码、默认发布特性、冻结的依赖图与 NSIS 3.13 构建。复用本机已有的 NSIS 工具。445 项普通依赖、22 项仅构建依赖及 37 个直接导入 DLL 通过检查。隔离安装后启动 GPUI 演示窗口，采样 81 个模块及直接子进程，未检出规则列出的网页运行时。外部安装标识冲突、更新文件被锁、重新安装、登录和协议归属模拟、卸载保留未知文件均通过。未写入真实安装注册信息。

Android 先用已有 APK 检查规则，再用相同 App 和 Core 修订生成表中的未签名 Release。R8、发布 lint、包名、对外入口、两种 ABI、ELF 段及压缩包对齐均通过。打包后的 ARM64 与 x86_64 宿主库分别为 22,977,392 和 27,496,304 字节。

在独立的 Android 35 x86_64 模拟器对临时签名副本运行一次 `scripts/android-release-smoke.ps1`。APK v2、v3 验签和安装成功。`MainActivity` 位于前台，启动日志有 `homeReadyMs`。随后 `dumpsys meminfo com.synra.app` 采样为 1 个 Activity、0 个 WebView。一次启动只用于验证功能，不作为性能基线。

临时签名未修改原始 APK。未向真实设备安装，未发布安装包。仍需 ARM64 真机、跨机联调、干净安装环境与真实系统注册回归。

## 最小复测

在原生仓库根目录执行。第一条仅检查规则，后续两条用独立组件检查真实回环。

```powershell
./scripts/host-boundary-check.ps1
./scripts/roundtrip.ps1 -GuestOnly
$previous = $env:SYNRA_ROUNDTRIP_WASM
try {
    $env:SYNRA_ROUNDTRIP_WASM = (Resolve-Path fixtures/roundtrip/dist/plugin.wasm).Path
    cargo test --frozen -p synra-host --lib roundtrip::two_real_guests_reply -- --ignored --test-threads=1
    if ($LASTEXITCODE) { throw '插件回环失败' }
} finally {
    $env:SYNRA_ROUNDTRIP_WASM = $previous
}
```

安装回归使用 `scripts/windows-package.ps1 -TestInstall`。构建环境另需 `fxc.exe`、`dumpbin.exe` 和 `makensis.exe`。Android 在 `scripts/android.ps1 -Release` 产物生成后自动验证。
