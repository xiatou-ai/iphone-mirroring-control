# iPhone Mirroring Control

让 Codex 通过 Mac 的「iPhone 镜像」按目标操作 iPhone 上的 App。你可以指定 App 和操作，也可以直接说明想完成的事；Skill 会先检查环境，只对影响任务的缺失信息提问。

它可以用于搜索、浏览、查看评论或消息、处理内容等任务，也可以在明确要求时考虑回复、发布、批量操作或持续任务。实际能力取决于手机 App、设备连接、可用的电脑操作工具及任务本身。

## 使用条件

- Mac 已安装 macOS 15 或更新版本，使用 Apple 芯片或 T2 芯片；iPhone 已安装 iOS 18 或更新版本。两台设备需满足 Apple 的其他镜像要求，详见 [Apple 官方说明](https://support.apple.com/zh-cn/120421)。
- Codex 运行环境需要提供可操作 Mac 原生界面的电脑操作工具。**安装 Skill 本身不会安装或提供这个工具。**
- iPhone 已安装目标 App。首次连接、手机解锁、授权或登录时，按实际提示由本人完成。

## 安装

在 Codex 中发送：

> 请使用 `$skill-installer` 从 `linnanwu111-dev/iphone-mirroring-control` 的 `skills/iphone-mirroring-control` 安装这个 Skill。

如果安装时下载方式报证书错误，可以让 Codex 用安装器的 Git 模式（`--method git`）重试，无需关闭证书验证。

安装完成后，在新一轮对话中说出目标，例如：

> 使用 `$iphone-mirroring-control`，打开手机上的微信，帮我查看指定会话中的消息。

也可以只说明希望完成的事情；如果 App、对象或范围不明确，Codex 会在需要时询问。

## 使用边界与验证情况

这是一份 Skill 指令，不包含手机控制程序、后台服务或视频下载工具。查看内容本身不代表授权发送、转发或发布；明确要求自动回复时，需要实际可用的触发、调度和电脑操作能力。

目前已在一台 Mac 上验证过 iPhone 镜像的打开 App、搜索、打开作品和复制分享链接。其他设备、首次设置引导、评论、微信消息、发布、批量操作，以及定时或事件触发任务仍需在具体环境中实测。

## 许可证

[MIT License](LICENSE)
