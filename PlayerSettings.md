# 播放器功能配置

这里主要讨论的播放器是闭源的 `PLVVodPlayerViewController` 播放器，细心的你会发现 Demo 项目中调用的都是 `PLVVodSkinPlayerController`。

`PLVVodSkinPlayerController` 是 `PLVVodPlayerViewController` 的子类，为了提高易用性和代码的灵活性，在 `PLVVodSkinPlayerController` 添加了皮肤的绑定以及部分开源功能。为了安全，`PLVVodSkinPlayerController` 实现代码不包含任何保利威视加密、解密逻辑以及关键业务。因此开发者可直接使用 `PLVVodPlayerViewController` 开发属于自己的个性化播放器。

## `PLVVodSkinPlayerController` 实现的开源功能

`PLVVodSkinPlayerController` 实现了以下的开源功能：

- 皮肤设置
- 手势设置
- 弹幕管理
	+ 弹幕获取
	+ 弹幕显示
	+ 弹幕发送
- 问答
- 字幕
- 系统控制中心媒体同步与控制

## `PLVVodPlayerViewController` 功能配置

