# 02 · 当前能力与使用流程

[返回专题](./README.md) · [下一篇：性能分析与验证计划](./03-performance.md)

以下以 Android 手机和 Windows 电脑为主。选择这对设备是因为已有 Hotkey、Touchpad 和 Windows 指针接收实现。其他平台仍需各自核对原生支持和分发状态。

## 当前能力

| 场景 | 已有入口与处理过程 | 需要留意的边界 |
| --- | --- | --- |
| 连接设备 | [App 使用说明](https://github.com/synra-rs/synra-app/blob/3ce3c5f99e5a2ab31dbc7fcec495153c7dd1a37c/README.md)列出局域网发现、配对码核对和接收端确认 | 明文 TCP，配对码不提供密码学身份认证，限可信局域网 |
| 管理插件 | 预览来源、签名和权限，安装后确认、启用，可向已配对设备同步 | 对发布者的信任、插件授权和高风险操作确认分别管理 |
| 日常使用 | [首页](https://github.com/synra-rs/synra-app/blob/3ce3c5f99e5a2ab31dbc7fcec495153c7dd1a37c/src/pages/index.vue)有待处理任务、传输、历史记录和[插件收藏与下一步引导](https://github.com/synra-rs/synra-app/blob/3ce3c5f99e5a2ab31dbc7fcec495153c7dd1a37c/src/components/home/HomeWorkspace.vue) | 当前收藏打开插件页面，尚未形成跨插件的动作面板 |
| 处理请求 | [首页决策](https://github.com/synra-rs/synra-app/blob/3ce3c5f99e5a2ab31dbc7fcec495153c7dd1a37c/src/composables/use-home-page.ts)经 [App 分派](https://github.com/synra-rs/synra-app/blob/3ce3c5f99e5a2ab31dbc7fcec495153c7dd1a37c/src-tauri/src/commands/intent/decision.rs)选择处理插件和执行设备 | 选择插件后仍待确认。通用 Intent 的存在不代表任意插件动作都可直接执行 |
| 手机触摸板 | [Touchpad](https://github.com/synra-rs/synra-plugin-touchpad/blob/53f838efee7e981ad72427e0d642339d0100dec4/README.md)选择电脑、请求连接，电脑允许后进入输入会话 | 当前原生接收端为 Windows。切后台、断连、撤权时要结束控制 |
| 手机快捷键 | [Hotkey](https://github.com/synra-rs/synra-plugin-hotkey/blob/9e844f4b877549536b0b9fecd3e58157e9493041/README.md)提供固定动作、排序、列数偏好和远程执行回执 | 电脑需要允许插件模拟按键，同时检查插件授权。当前不支持任意定义键序列 |

## 首次使用，谁来完成双端配置

以首次使用触摸板为例。以下是任务步骤，不代表实测点击次数。

**当前路径**需要用户完成设备配对、两端安装或同步、权限审阅、启用、选择电脑、发起连接，最后在电脑上允许本次控制。已经完成的步骤可以跳过。

**建议路径**由 Touchpad 让用户选择电脑。宿主按插件指定的目标提供配对、安装和权限状态，插件据此引导用户完成配置。用户应该始终知道要在哪台设备上做什么。

| 发现的情况 | 手机提示和入口 | 电脑端行为 |
| --- | --- | --- |
| 未配对 | 选择附近电脑并核对配对码 | 展示相同配对码，允许或拒绝 |
| 电脑缺少插件 | 展示插件来源和版本，提供“发送安装请求” | 展示来源、权限和安装确认 |
| 电脑缺少权限 | 提示“请在书房电脑上允许鼠标控制”，显示等待状态 | 定位到对应授权项，说明影响 |
| 双端已就绪 | 显示“请求控制书房电脑” | 允许本次控制或拒绝，控制中可随时停止 |
| 中途取消或离线 | 保留已完成步骤，恢复后重新核对缺项 | 不因重连自动授予权限或恢复控制 |

[第一版配置检查](./09-peer-setup.md)已能查询单个插件的配置并提示缺项。插件详情提供同步入口。上表中的直接发送安装请求、远端定位授权项仍是后续交互设计。

## 设备信息由宿主提供，目标由插件管理

[JS 设备接口](https://github.com/synra-rs/synra-js/blob/3c53217f00b077ddebdc69ced6a4bf5a4349210f/packages/client/src/surface.ts)定义了设备列表、变化订阅和选择接口。[App 注入层](https://github.com/synra-rs/synra-app/blob/3ce3c5f99e5a2ab31dbc7fcec495153c7dd1a37c/src/ipc/injection/device.ts)已支持 `list` 和 `onChange`，`pick` 仍返回不支持。

沿用当前插件自行管理目标的做法。宿主维护配对关系和在线状态，校验每次通讯所需的权限。插件可以自行构建选择界面，也可以复用通用控件。控件只展示插件传入的数据，选择结果由调用插件持有。

以下是插件可以独立采用的交互建议。

- Touchpad 可在自己的设置里记住上次连接的电脑。目标离线时提示重新选择，控制会话仍需电脑同意。
- Hotkey 可选择每次打开时询问目标，或在插件内记住自己的偏好。切换 Hotkey 的目标不影响 Touchpad。
- 需要跟踪在线状态的插件可订阅变化。配对或授权失效后，宿主拒绝越权调用，插件负责清理自己的选择并提示用户。
- 一次请求绑定插件指定的设备。切换目标后，旧请求的回执仍对应原设备。

### 已复现的问题：混合设备列表

宿主[允许多种设备平台](https://github.com/synra-rs/synra-app/blob/3ce3c5f99e5a2ab31dbc7fcec495153c7dd1a37c/src/ipc/injection/event/decode.ts)。使用两个不同的合法 UUID，构造两条带有 `displayName`、`platform` 和 `online: true` 的记录。分别调用 [Hotkey 的 decodeTargets](https://github.com/synra-rs/synra-plugin-hotkey/blob/9e844f4b877549536b0b9fecd3e58157e9493041/ui/src/targets.ts) 和 [Touchpad 的 computers](https://github.com/synra-rs/synra-plugin-touchpad/blob/53f838efee7e981ad72427e0d642339d0100dec4/ui/src/targets.ts)。

| 输入平台 | Hotkey 实际结果 | Touchpad 实际结果 |
| --- | --- | --- |
| `windows` | 返回电脑 | 返回电脑 |
| `windows`、`android` | 抛出 `invalid_devices` | 返回电脑 |

函数级检查通过 Node.js 在内存中运行两个源码中的纯函数，未启动 App。Hotkey 将不适用的合法平台视为整组数据无效。建议保留通用数据结构校验，由 Hotkey 自行过滤不适用的平台。重复标识和损坏字段仍应报错。

## 谁负责什么

| 责任 | 建议归属 | 收益 |
| --- | --- | --- |
| 设备发现、配对、授权引导、接收确认、停止控制 | 宿主 | 提供一致的设备信息和权限边界 |
| 设备身份、通信、请求关联、执行结果、资源限制 | Core | 不同入口共享同一套约束 |
| 列表订阅接口、错误类型和可选的通用控件 | SDK 与 Theme | 插件可复用基础能力，保留自己的选择策略 |
| 目标筛选、选择、偏好、切换、手势和快捷键映射 | 插件 | 不同插件可独立使用不同设备 |

首次配置时，记录用户在手机和电脑间切换几次才能完成控制。再次使用时，让 Hotkey 和 Touchpad 分别选择不同电脑，验证切换、离线和重新打开一个插件都不会改写另一个插件的目标。
