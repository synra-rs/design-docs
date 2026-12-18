# P7 · Windows 分享链接接收和预览

2026-12-18 · [系统集成](./desktop-platform.md) · [插件包入口](./p7-launch.md) · [安装包验证](./p7-cutover.md#windows-x64-预览包实测)

在已有的 Windows 主窗打开分享时，先显示「外部分享」。点击「查看」展开正文，再选「复制全文」「收起」或「忽略」。没有自动复制、打开网页、读文件、发给设备或调用插件的步骤。分享文本即使以 `.synra` 结尾也不会进入安装审核。

## 复验入口

在两个 PowerShell 终端进入原生仓库。第一处先构建应用，打印测试目录路径，再启动应用。

```powershell
cargo build --frozen -p synra-desktop
$app = '.\target\debug\synra-desktop.exe'
$profile = Join-Path $env:TEMP ("synra-share-" + [guid]::NewGuid())
$profile
& $app --profile $profile "synra://share?text=Hello+Synra"
```

在第二处把刚才打印的目录粘贴给 `Read-Host`，再发送以下两条请求。

```powershell
$app = '.\target\debug\synra-desktop.exe'
$profile = Read-Host "输入首个终端打印的资料目录"
& $app --profile $profile "synra://share?url=https%3A%2F%2Fexample.test%2Fdemo"
& $app --profile $profile "synra://other?text=hidden"
```

依次忽略队首，确认 URL 仅作为文字显示，未知链接只提示「无法识别 Synra 链接」。[设备链接](./p2-devices.md#windows-设备链接)另行处理，不解析分享正文里的链接。真实系统入口使用默认资料。外部程序和系统可能记录命令行，请勿经此传递密钥或其他秘密。

## 宿主边界

| 位置 | 约束 |
| --- | --- |
| [启动参数](https://github.com/synra-rs/synra/blob/dfe4eead19a7d3106141819d28ae363ea3f045f0/crates/desktop/src/source.rs) | 系统协议入口固定为 `--open-link "%1"`，仅接受一个 `synra:` 参数。不允许附带资料路径、其他选项或第二个参数。普通命令行支持指定测试资料。拖放继续只接受单个插件包 |
| [解析](https://github.com/synra-rs/synra/blob/dfe4eead19a7d3106141819d28ae363ea3f045f0/crates/desktop/src/opening/share.rs) | `synra://share` 可带一个尾斜杠，只接受单个 `text` 或 `url`。原始链接最多 8192 字节。按 UTF-8 表单规则解码一次，去首尾空白后最多 4096 字节。拒绝重复参数、片段、非法百分号、无效 UTF-8、危险控制字符。未知或错误链接仅保留提示类型 |
| [交接与去重](https://github.com/synra-rs/synra/blob/dfe4eead19a7d3106141819d28ae363ea3f045f0/crates/desktop/src/opening.rs) | 沿用当前用户和登录会话的命名管道，改为 v2 消息。原实例复核类型、内容、请求 ID 和期限。3 秒内受理，队列最多 4 项，每项有效 120 秒，包和文本各自按内容合并。即使刚忽略或复制了某项，首次受理后 2 秒内也不会再显示相同正文。去重只额外保存带随机种子的散列和时间，窗口内最多 16 条不同正文 |
| [GPUI 预览](https://github.com/synra-rs/synra/blob/dfe4eead19a7d3106141819d28ae363ea3f045f0/crates/desktop/src/screen/opening/share.rs) | 当前请求的 ID 控制展开、收起和复制。切换队首后重新隐藏。正文区限高并可滚动。复制使用 GPUI 的剪贴板接口。进程退出后不重放。分享不改变当前页面或待确认的插件权限 |

## 安装与卸载

[正式安装器](https://github.com/synra-rs/synra/blob/dfe4eead19a7d3106141819d28ae363ea3f045f0/packaging/windows/link.nsh)检查合并视图中的 `synra` 键。存在时保留原状。只有新建当前用户键成功时才写入处理命令，最后写入 `URL Protocol`。卸载先核对键结构、值类型、长度、说明、归属、处理命令及协议标记。发现外部修改时保留注册。匹配时删除本安装写入的值，再从叶到根删除空键。

命令参数和注册依据见微软的 [URI 处理程序说明](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/platform-apis/aa767914%28v%3Dvs.85%29)与 [RegCreateKeyExW](https://learn.microsoft.com/en-us/windows/win32/api/winreg/nf-winreg-regcreatekeyexw)。清理顺序参照 [NSIS DeleteRegKey](https://nsis.sourceforge.io/Docs/Chapter4.html#deleteregkey)。

## 本轮证据

- Windows x64 执行桌面、Host 和 UI 的格式检查、全功能常规测试及 Clippy。36、92、5 项通过，Host 另有 51 项按配置忽略。用例覆盖启动参数、混淆路径、去重边界、超限与满队列重试、管道载荷复验和失效操作。
- [真实进程回归](https://github.com/synra-rs/synra/blob/dfe4eead19a7d3106141819d28ae363ea3f045f0/crates/desktop/src/resident/checks/packages.rs)在插件审核中连续启动四个子进程，送入两份等价中文正文、一条未知链接和一条 URL。检查展开前与收起后无法复制、展开后正文正确、过期操作无效、原审核令牌保留。截图在 `target/lifecycle/share-review.png`。测试直接核对待复制的内容，未改写系统剪贴板。真实 Explorer 托盘因环境不可用跳过。
- [隔离安装脚本](https://github.com/synra-rs/synra/blob/dfe4eead19a7d3106141819d28ae363ea3f045f0/scripts/windows-install-check.ps1)验证安装、目录归属、锁定升级、替换、保留外部文件及卸载。测试安装器用固定样本核对登录项和协议归属，编译时排除真实注册读写。正式安装器完成构建，未执行安装。
- Release 应用 43,326,464 字节，SHA-256 为 `2E0E656404CF9013E67C323F0197FBD6040423B894F0605E63E8D08CF1202C02`。未签名安装包 10,806,905 字节，SHA-256 为 `D315925F1727F6FA6F7B205E1F6ED6CB5E57A047C082858BEB58EB02A26F9CCF`。本次报告列出 467 个依赖及 38 个直接导入的 DLL。

**待验**　在干净的 Windows 用户环境检查协议空闲、已被占用、升级和改动后卸载四种状态。分别从浏览器和运行窗口发送中文、转义字符、长 URL 和重复点击，检查最终命令参数、真实剪贴板内容和关闭后的注册状态。其他平台单独验收。
