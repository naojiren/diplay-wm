# WePlay · 威马 EX5 双屏 CarPlay

简体中文 · [English](README.en.md)

WePlay 让 **2019 款威马 EX5** 的中控屏显示 CarPlay，同时在仪表屏显示导航地图。主要适配 Android 6.0.1（API 23）车机，使用 TI 硬件解码 H.264 视频。

**[下载 WePlay perf46 APK](https://github.com/naojiren/diplay-wm/releases/download/v0.2.17-wm-perf44/WePlay-perf46-update-tls-armv7.apk)** · [最新发布](https://github.com/naojiren/diplay-wm/releases/latest) · [历史版本](https://github.com/naojiren/diplay-wm/releases) · [问题反馈](https://github.com/naojiren/diplay-wm/issues)

请将 APK 安装到**车机**。当前安装包为 ARMv7（约 12.3 MiB），版本号 `90`，包名 `com.shihab.diplay.wmex5`。发布页沿用了 `v0.2.17-wm-perf44` 标签，附件已更新为 **perf46**。本页使用说明以该 APK 为准。

## 首次连接

1. 在车机上安装并打开 WePlay。开启 iPhone 的蓝牙和 Wi-Fi，与原车蓝牙完成配对。
2. 在 WePlay 中点 **选择 iPhone**，选中已配对的手机，再点 **连接手机**。首次使用时在 iPhone 上允许 CarPlay。
3. 中控出现 CarPlay 后，在原车音乐应用中选择 **蓝牙** 音源。打开支持仪表地图的导航应用，开始导航查看双屏效果。

| 连接方式 | 使用方法 |
| --- | --- |
| Wi-Fi Direct（默认） | 车机建立直连网络，会断开原有的普通 Wi-Fi。默认使用 5 GHz 信道 44，也可选 5 GHz 的 36、157 或 2.4 GHz 的 1、6。 |
| 现有 Wi-Fi / 同一局域网 | 让车机和 iPhone 连到同一 Wi-Fi。WePlay 自动读取车机当前网络，免填密码，信道由路由器决定。 |
| USB | 使用支持数据传输的 USB 接口和线材，按提示完成配对及 Android VPN 授权。部分车机固件缺少授权窗口，可改用无线连接。 |

**开机自动连接**可在 **设置 → 连接 → 自动连接** 中配置。开启“车机启动后打开”和“打开 DiPlay 时连接”，将默认连接模式设为“无线”，再选择 Wi-Fi Direct。自动启动依赖车机发送开机完成广播，休眠唤醒时可能不会触发。

## 双屏显示

| 项目 | perf46 全新安装默认值 |
| --- | --- |
| 中控 | CarPlay 尺寸「大」，分辨率 60%，30 帧/秒 |
| 仪表地图 | 默认开启，分辨率 100%，18 帧/秒 |
| 仪表留白 | 左右各 29%，顶部和底部均为 0% |

在 **设置 → 高级 → 仪表盘上的 CarPlay 地图（实验性）** 中调整仪表显示。先关闭其他正在使用仪表投屏的应用。

- 想让地图更宽，可减小**左右留白**。每边可选 0% 至 30%，步进为 1%，选好后点 **保存**。画面先按完整仪表投屏区域等比例缩放，再从中心裁剪。
- 在 **投屏区域整体移动** 中拖动蓝色方框，松手自动保存。默认地图内容中心向下偏移 30 像素，投屏边框位置可独立调整。具体车标位置由导航应用决定。
- 断开 CarPlay 后，点 **显示仪表测试画面 · 15 秒** 核对范围。需要恢复默认位置和留白时，点 **重置仪表显示区域**。重新连接 CarPlay 后应用调整。

## 声音、Siri 和实体按键

以下选项位于 **设置 → 高级**，修改后重新连接 CarPlay。

| 选项 | 默认 | 作用 |
| --- | --- | --- |
| 通过原车蓝牙播放音频 | 开 | 由 iPhone 和原车蓝牙处理声音。希望通过 CarPlay 传输音频时，关闭此项。 |
| 停用车机麦克风 | 开 | WePlay 停止采音。原车蓝牙免提仍可使用麦克风，实际输入设备由 iPhone 和蓝牙服务选择。 |
| CarPlay 实体媒体键 | 关 | 默认交给桌面处理。需要 WePlay 接管上一首、下一首和播放/暂停时，开启此项。 |

## 在线升级

在车机可以访问 GitHub 时，打开 **设置 → 关于 → 在线升级**。默认选中最新 APK，也可以手动选择其他版本。点 **下载并安装**，下载页会显示已下载大小、总大小和百分比。校验通过后，按 Android 系统提示确认安装。

- 从同包名、同签名的旧版升级可直接覆盖安装，已有设置可能与上表不同。在线升级会拦截版本号低于当前版本的安装包。
- 旧版能查到更新却下载失败时，可先手动安装本页的 perf46。该版本补充了 Android 6 所需的根证书，并对 GitHub 下载跳转逐次校验 HTTPS 连接。

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 同一局域网一直等待或重试 | 确认两端 Wi-Fi 名称一致。解锁 iPhone，在系统设置中关闭再开启 Wi-Fi，重新加入该网络。 |
| 有画面但没声音 | 确认 iPhone 已连上原车蓝牙，并在原车音乐中选中蓝牙音源。仍然无声时，关闭“通过原车蓝牙播放音频”并重连。 |
| Siri 或 ChatGPT 无法收音 | 切换到 CarPlay 音频后，关闭“停用车机麦克风”，允许录音并重新连接。 |
| 仪表没有地图 | 在仪表设置中检查识别到的副屏，断开 CarPlay 后运行 15 秒测试画面。若测试画面正常，再检查手机导航应用的仪表显示设置。 |

[提交问题](https://github.com/naojiren/diplay-wm/issues)时请附上车机型号、Android 和 iOS 版本、WePlay 版本、连接方式及复现步骤。分享诊断日志前请遮掉个人信息。

## 公开源码与构建

`main` 分支的应用源码对应 **perf30**。后续发布只更新了 APK，从当前公开源码构建得到的是 perf30。源码最低支持 Android 4.4（API 19），其他车型和固件的兼容性需要单独验证。

公开源码可用于编译和检查。独立连接需要另行提供运行认证材料。APK 签名密钥和用户配对信息不在仓库中。详见[构建说明](docs/BUILD.md)。

```sh
./gradlew :mobile:assembleDebug
```

默认构建 ARMv7 包。需要在 x86 模拟器上运行或构建四架构开发包时，增加 `-PwmUniversalAbis=true`。

`:mobile` 为威马应用，`:common` 负责界面与车机集成，`:shared` 负责协议和媒体处理，`:mdnsCompat` 处理 Android 6 的服务发现兼容问题。`home` 和 `maphost` 为示例应用。

## 来源、许可证和认证说明

- 上游：[programmerguohuajing/DiPlay-Legacy-Android](https://github.com/programmerguohuajing/DiPlay-Legacy-Android)、[shihabal3amri/DiPlay](https://github.com/shihabal3amri/DiPlay)、[shilapi/xcertplay](https://github.com/shilapi/xcertplay)。
- 接收端沿用 GPL-3.0；部分 DiAuto 衍生界面沿用 AGPL-3.0。第三方库及素材保留各自条款，详见 [LICENSE](LICENSE) 与 [第三方声明](docs/THIRD_PARTY_NOTICES.md)。
- 不是 Apple 官方认证产品。发布 APK 带有既有离线实验所用的附件认证材料，可从 APK 中提取；其来源和分发说明见 [SECURITY.md](SECURITY.md)。源码和发布附件不包含 Android APK 签名私钥。未来 iOS 是否继续接受该实验身份不能保证。
- 初始公开源码快照对应本地提交 `55e651c1bf987acde4c5fa6a8034146830689156`；后续版本增加语音与控制队列修复，并保留威马仪表和低延迟适配。新增软件 Opus 编码来源见 [来源记录](docs/WM_EX5_OPUS_SOURCE.json)。
