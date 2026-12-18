# P5 · Android 发布者密钥

2026-12-18 · [移动插件管理](./p5-plugins-verification.md) · [桌面与共享宿主](./p2-publishers.md)

## 在手机上核对

在「插件」列表打开「发布者密钥」。安装签名插件后可查看本机记录的发布者 ID、签名指纹、当前决定，以及所有使用该指纹的已安装插件 ID。卸载最后一个相关插件后，记录仍可管理。请通过独立渠道核对发布者和指纹。

| 想做的事 | 操作 | 影响 |
| --- | --- | --- |
| 记录对签名来源的信任 | 信任密钥 | 只改变本条记录。安装、运行授权、能力授权和启用仍需分别处理 |
| 禁止同一签名密钥的插件运行 | 吊销密钥 | 停用匹配指纹的所有插件，包括其他发布者 ID 使用的同一指纹，阻止后续安装和启用 |
| 取消之前的信任或吊销 | 重置信任 | 保留指纹，清除本条决定。不会自动启用插件。其他记录仍吊销该指纹时继续阻止运行 |
| 只收回一个插件的权限 | 返回插件卡片，撤销授权 | 停用并收回该插件的权限，保留发布者决定 |

三种密钥操作均需二次确认。吊销后若想重新信任，先重置信任，再核对一次记录。进入后台会取消尚未提交的确认。已提交的操作交给宿主完成，返回列表后可查看最新结果。

## 宿主与界面

- [移动绑定](https://github.com/synra-rs/synra/blob/706fbd0a52e24a4f4ca2c931c5a4a4d75e2134ef/crates/mobile-ffi/src/publishers.rs)通过插件目录返回发布者 ID、指纹、决定和目录请求编号。原始公钥留在宿主。标识、指纹、原决定或目录请求不匹配时拒绝写入。宿主插件线程在写入前再次校验，并负责停用实例和停止相关控制会话。
- [Compose 列表](https://github.com/synra-rs/synra/blob/706fbd0a52e24a4f4ca2c931c5a4a4d75e2134ef/android/app/src/main/kotlin/com/synra/app/PublisherScreen.kt)按目录请求编号缓存指纹和插件的关联，使用懒加载列表展示。目录发生变化时旧确认只能取消，重新选择后才能按最新范围操作。无记录、目录加载、读取失败和待处理的安装审核分别显示。
- [控制器](https://github.com/synra-rs/synra/blob/706fbd0a52e24a4f4ca2c931c5a4a4d75e2134ef/android/app/src/main/kotlin/com/synra/app/PublisherController.kt)通过 ViewModel 管理待确认操作，在 IO 线程提交。重复点击、过期回调和后台确认不能发起新写入。插件界面没有调用此管理接口的权限。
- 决定属于本机资料。向对端传送插件包不会复制信任记录。沿用每个发布者 ID 一个指纹的存储约束，重置信任不会替换密钥。

## 验收记录

按 [Android 构建步骤](https://github.com/synra-rs/synra/blob/706fbd0a52e24a4f4ca2c931c5a4a4d75e2134ef/android/README.md)生成签名测试插件与测试 APK。使用独立资料启动 API 35 的 x86_64 模拟器，启用 `requireHotkey true`，缺少测试包时直接失败。

| 检查 | 本轮覆盖 |
| --- | --- |
| [Rust 移动宿主](https://github.com/synra-rs/synra/blob/706fbd0a52e24a4f4ca2c931c5a4a4d75e2134ef/crates/mobile-ffi/src/tests/publishers.rs) | 不存在的记录、错误指纹、旧请求、原决定不符均被拒绝。吊销后停止实例且不能启用。卸载重启后保留吊销状态，拒绝重放和直接信任，允许重置 |
| [Android 界面](https://github.com/synra-rs/synra/blob/706fbd0a52e24a4f4ca2c931c5a4a4d75e2134ef/android/app/src/androidTest/kotlin/com/synra/app/PublisherTest.kt) | 实际运行签名 Hotkey。确认期间改变保留期使目录更新，旧确认失效。验证信任、重建 Activity、取消吊销、确认吊销、停用提示、卸载后重置及保留指纹 |
| [共享宿主](https://github.com/synra-rs/synra/blob/706fbd0a52e24a4f4ca2c931c5a4a4d75e2134ef/crates/host/src/live/tests/plugins/publishers.rs) | 同一指纹的多个插件及不同发布者共享密钥时的吊销范围。此项使用 Rust 测试资料 |

API 35 模拟器上的密钥管理、审计、签名插件、生命周期和附件共 7 项测试全部通过。

真机上的指针会话释放与低版本 Android 兼容性仍待验证。模拟器只运行调试包，双架构 Release 在本轮仅做构建和 APK 检查。
