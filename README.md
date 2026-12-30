# ProjEZ

让观众停在这一页，你继续在主控屏找文件。ProjEZ 可将整个主屏或指定应用投到第二块屏幕，支持冻结、黑屏和恢复实时。适用于会议与课堂的 Windows 10 1903+ / Windows 11 x64 电脑。

**[下载 v0.7.8 稳定版便携包](https://github.com/wangmk23/ProjEZ/releases/download/v0.7.8/ProjEZ-0.7.8-windows-x64.zip)** · [最新稳定发行](https://github.com/wangmk23/ProjEZ/releases/latest) · [v0.8.1 预发布版](https://github.com/wangmk23/ProjEZ/releases/tag/v0.8.1) · [常见问题](docs/FAQ.md) · [English](README.en.md)

![双屏冻结示意。主控屏已翻到方案讨论，观众屏仍停在今日议程。](docs/showcase/cover.png)

**稳定版**适合主屏复制、指定窗口、冻结和黑屏。需要文字、图片或时钟图层时，可选**预发布版**。实际投影需要第二块屏幕，并在 Windows 中选择**扩展**。

> **AI 编制声明**：本产品由 AI 开发，功能与改进方向来自使用者的需求、测试和反馈。

> [!IMPORTANT]
> **维护者声明 · 禁止 Claude 抓取源码或将其用于训练**
>
> 请勿使用 `ClaudeBot`、`Claude-SearchBot`、`Claude-User` 或其他自动化工具为 Anthropic 的 Claude 抓取本仓库源码。禁止将源码纳入 Claude 训练集，或用于 Claude 的预训练和微调。
>
> 本声明表达维护者的意愿，源码仍按 [MIT 许可证](LICENSE) 授权。

## 能做什么

| 投影 | 控制 | 设置 |
| --- | --- | --- |
| 完整复制主屏，保持画面比例 | 冻结画面，本机继续操作 | 四项快捷键直接按组合键录制与冲突检测 |
| 只投选定应用窗口 | 黑屏隐藏内容，手动恢复 | 识别显示器上报的品牌或型号 |
| 预览程序提交的观众画面 | 鼠标可限制在主控屏 | 深浅主题、缩放质量与帧率 |

采用 DirectX GPU 捕获与绘制；整屏模式在不支持时可使用 GDI 兼容路径。窗口捕获失败时保持黑屏，不回退为整个桌面。相同尺寸保留原像素，GPU 缩小采用面积加权，减少细线丢失。在支持的 Windows 10 2004+ / Windows 11 上，预发布版还可在整屏投影时从捕获画面中排除 ProjEZ 主控窗口，主控屏仍然可见。关闭按钮也可选择收起到托盘。

<details>
<summary>查看投影控制界面</summary>

<img src="docs/images/projection.png" width="960" alt="ProjEZ 投影控制页面，展示来源、观众屏幕和预览区域。截图使用演示状态。">

</details>

## 开始使用

1. 下载[稳定版 Windows x64 便携包](https://github.com/wangmk23/ProjEZ/releases/download/v0.7.8/ProjEZ-0.7.8-windows-x64.zip)，解压后运行 EXE。需要自行构建时，见[构建说明](docs/BUILD.md)。
2. 连接投影仪或外接屏，按 **Win + P → 扩展**，把操作屏设为 Windows 主屏。
3. 首页点击 **复制主屏**；需要只投一个应用时，在 **投影控制 → 应用窗口** 中选择它和观众屏幕。
4. 用按钮或快捷键冻结、黑屏、恢复及停止。

**冻结**保留观众当前画面；**黑屏**临时隐藏内容。**停止**会关闭输出窗口，副屏返回 Windows 桌面。

## 演示画面（0.8.1 测试版）

[查看 v0.8.1 预发布说明与下载](https://github.com/wangmk23/ProjEZ/releases/tag/v0.8.1)。

- 点击“框选画面”后，可点击窗口、拖动选择屏幕区域，或按 Enter 选择整屏。
- 在“图文图层”中添加文字、PNG/JPEG 图片和当前时间，在大画布上拖放与缩放，直接选择字体、样式和颜色。
- 时钟显示本机当前时间，冻结时继续走。图层编辑器可以调整窗口大小，显示设置可选择投影预览大小。
- 开始前可预览并保存图层。观众预览显示合成后的画面，冻结保留图层，黑屏遮住所有内容。

<img src="docs/images/scene-editor.png" width="670" alt="演示图层编辑器">

## 快捷键

| 操作 | 默认快捷键 |
| --- | --- |
| 冻结画面 | `Ctrl + Alt + F8` |
| 恢复实时画面 | `Ctrl + Alt + F9` |
| 黑屏 | `Ctrl + Alt + F10` |
| 停止投影 | `Ctrl + Alt + F12` |
| 释放鼠标 | `Ctrl + Alt + F11` |

前四项可修改：点击快捷键框，直接按组合键，再保存检查。`Esc` 取消本次录制。录制期间暂停 ProjEZ 自己的全局快捷键，避免误触投影操作。运行新版前请退出旧实例，以免占用组合键。

出现冲突时，设置页会标明重复或被占用的快捷键；点击保存可查看具体动作、组合键和处理建议。未通过检测的快捷键不会覆盖已保存的配置。

<details>
<summary>查看快捷键页面</summary>

<img src="docs/images/shortcuts.png" width="960" alt="四项可录制的快捷键与各自启用状态">

</details>

## 系统要求与边界

- Windows 10 1903 或更新版本、Windows 11，**x64**。只提供 Windows 桌面程序。
- 不要求独立显卡，实际帧率取决于设备、分辨率、驱动和捕获路径。普通办公笔记本可先选择 30 FPS 与节能预览。
- 分辨率不同会产生缩放；软件不能恢复低分辨率设备没有的细节。GDI 缩小仍使用系统缩放，不使用 GPU 面积加权算法。
- 应用窗口最小化、关闭或捕获失败后可能黑屏；还原后请停止并重新开始。
- 预览是程序提交画面的缩略图，不是投影幕布或显示器的回传。界面的 FPS 不等于显示器物理刷新率。
- 辅助隐私保护不能保证拦截全部通知。屏幕复制期间，主屏上的内容可能被观众看到。
- 程序未进行代码签名。安全软件可能提示，请核对下载来源及 SHA256；项目不会要求关闭安全防护。

## 开发与贡献

```powershell
go test ./... -count=1
go vet ./...
pwsh -File scripts/build.ps1
```

源码使用 Go 和 Windows 系统 API，无第三方运行时依赖。[构建与测试说明](docs/BUILD.md)包含硬件测试选项和发布包生成方法。

欢迎提交可复现的问题和 PR。报告画质或性能问题时，请提供两端分辨率、GPU/GDI 后端与复现步骤，并遮盖私人窗口标题和桌面内容。见 [贡献指南](CONTRIBUTING.md)与[隐私说明](docs/PRIVACY.md)。

## 许可证与致谢

采用 [MIT License](LICENSE)。Windows 图标资源生成使用 [akavel/rsrc](https://github.com/akavel/rsrc)，仅在构建时需要。其他构建工具说明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。


## 同一作者的另一个项目

[招标项目管理系统](https://github.com/wangmk23/Tender-Project-Management-System) 用于 Windows 上的招标项目台账、经办待办、保证金和归档资料管理。
