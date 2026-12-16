# 07 · 设备信任与传输安全评审

[返回专题](./README.md) · [验收记录](./06-delivery.md)

2026-12-17。以下是技术评审，尚未启用加密。当前版本仅适合可信局域网。即便记住了电脑，触摸板每次控制仍须由接收端同意，且应能随时停止。

## 现状

- [本机身份](https://github.com/synra-rs/synra-core/blob/36f97c3e20ca0fba15d982901775a0d9acfea41b/crates/synra-core/src/identity/mod.rs)持久化设备 ID。改名不改变 ID。发现信息提供名称和地址，只用于定位。
- [握手](https://github.com/synra-rs/synra-core/blob/36f97c3e20ca0fba15d982901775a0d9acfea41b/crates/synra-core/src/peer/link.rs)在 TCP 上交换 Hello，协商版本和特性。[配对记录](https://github.com/synra-rs/synra-core/blob/36f97c3e20ca0fba15d982901775a0d9acfea41b/crates/synra-store/src/sqlite/pairing.rs)存设备信息和配对时间。现有六位码供人工核对，无法提供加密或密码学身份认证。早期注释和凭据类型不代表运行中的保证。
- [忘记设备](https://github.com/synra-rs/synra-app/blob/8ce78132531829b3f632f5acf18fd33c73213fb8/src-tauri/src/commands/devices/mod.rs)移除接收偏好、解除配对并通知界面。移除卡片本身不足以证明所有已建立的连接和在途操作都已停止。

## 推荐路径

保留设备 ID 作为业务引用。新增独立的对端公钥绑定。通讯层负责校验并向插件提供受权限约束的已验证设备状态。私钥、其他插件的权限清单和配对凭据不交给插件。

| 方案 | 对现有实现的影响 | 取舍 |
| --- | --- | --- |
| [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) 双向证书与本地绑定 | 可保留上层消息与帧格式。需引入双端证书校验、系统密钥适配、握手超时和撤销处理 | 优先验证。首次信任仍需用户通过独立渠道核对。关闭 0-RTT，避免可重放的早期操作 |
| [Noise XX](https://noiseprotocol.org/noise.html#interactive-handshake-patterns-fundamental) 与静态公钥绑定 | 无需证书格式。需自行确定协议参数、密钥保管、记录分帧、重协商和跨实现测试 | 作为备选。仍需独立验证首次见到的公钥，先评估平台密钥支持 |

参考 [Syncthing 的设备身份校验](https://docs.syncthing.net/dev/device-ids.html)。首版建议用面对面扫码或完整指纹核对。若保留短码体验，应另行评审成熟的短认证串协议及重试限制。[TLS 通道绑定](https://www.rfc-editor.org/rfc/rfc9266.html)能把上层交互关联到一次连接，单独使用不能验证眼前这台设备。

## 用户操作与验证条件

| 情况 | 应有行为 | 关键验证 |
| --- | --- | --- |
| 初次见面 | 仅开放受限配对流程。两端显示对方名称和身份核对入口，核对一致再明确确认 | 拒绝、取消、超时、断线均不产生可用授权。单边提交后对端未确认时禁止业务消息 |
| 再次连接 | 先核对对端持有绑定密钥，再恢复通讯。地址和名称允许改变 | 同一密钥换地址能重连。同一设备 ID 换密钥须中止并提示重新配对，拒绝明文回退 |
| 锁屏或密钥不可用 | 提示解锁或修复凭据，保留本地管理能力 | 读取失败不生成替代身份、不把旧关系重新关联给新密钥 |
| 忘记、拉黑、撤权 | 先阻止新操作，再取消在途请求、关闭对应连接、释放按下状态和停止重试 | 两条并行连接、传输中撤销、拖拽中撤销、重启后迟到回执都不能恢复已撤销关系 |
| 重装或换机 | 私钥丢失时重新配对。明确展示旧身份已失效，不自动迁移授权 | 只复制数据库不能恢复原身份。旧设备与新设备名称相同也需独立确认 |

## 密钥和性能

- Android 优先使用 [Android Keystore](https://developer.android.com/privacy-and-security/keystore) 的不可导出密钥及签名操作，实测所选算法和设备支持。Windows 对允许导出的软件密钥可评估用户范围的 [DPAPI](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata)。使用同一账户运行的程序仍是风险。数据库只保存公开信息和密钥引用。日志、崩溃包和导出诊断不得包含私钥或配对秘密。
- 分别测首次握手、已绑定重连、密钥库解锁、持续输入和大文件并发。记录握手次数、P50/P95、失败、CPU 与内存。优先测复用已验证连接的收益，复用时每次执行前仍检查当前权限。恢复票据必须能随解绑失效。
- 软件尚未发布。若启用新协议，可直接要求双方更新并重新配对，无需保留明文降级路径。完成独立评审、双端互通、故障恢复和撤销测试前，发布说明继续标明当前限制。
