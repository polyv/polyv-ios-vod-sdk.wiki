# 点播 SDK 功能列表

点播 SDK 全部功能，除了核心业务功能在 CocoaPods 平台的 `PolyvVodSDK`，还包含一部分非核心业务的功能以开源的形式放置到 `PolyvVodSDKDemo/PolyvOpenSourceModule` 目录，以及部分通过 CocoaPods 库形式引入，开发者可根据自己的业务需求对这部分代码进行个性化修改，这些开源功能包括：

- 实用分类（Category）
- 问答模块（Exam）
- 播放器皮肤（Skin）
- 弹幕组件（PLVVodDanmu）
- 定时器组件（PLVTimer）
- 跑马灯组件（PLVMarquee）
- 字幕组件（PLVSubtitle）

点播 SDK 包含配置器、播放器与下载器三大模块，下面对其分别进行叙述：

## 配置器

涉及类：

- 闭源类：
	+ PLVVodSettings（SDK 配置器）

实现功能：

- 配置点播账号信息：
	+ userid
	+ readtoken
	+ writetoken
	+ secretkey
- 通过加密串配置加密串配置点播账号信息；
- 配置终端用户信息（该信息会在记录在日志系统中）：
	+ viewerId
	+ viewerName
	+ viewerTokenExtraParam
- 允许播放任意点播账户非加密视频；
- 设置 SDK 的日志系统等级；
- 启用 httpDNS；

## 播放器

涉及类：

- 闭源类：
	+ PLVVodPlayerViewController（播放器）
	+ PLVVodVideo（点播视频模型）
	+ PLVVodPlayerSkinProtocol（自定义皮肤接口）
	+ PLVVodAdPlayerViewController（广告播放器）
	+ PLVVodAd（广告模型）
	+ PLVVodExam（问答模型）
- 开源类：
	+ PLVVodSkinPlayerController（带皮肤播放器）
	+ PLVVodPlayerSkin（皮肤）
	+ PLVVodExamViewController（问答控制器）

实现功能：

- 播放保利威视点播平台视频、音频；
- 设置视频清晰度；
- 获取用户观看时长；
- 获取用户停留时长；
- 设置播放日志系统额外自定义参数；
- 同一 vid 本地播放优先播放；
- 启用后台播放；
- 启用播放片头；
- 获取片头状态；
- 启用播放广告；
- 获取广告状态；
- 设置广告播放器样式；
- 启用自动续播（记忆播放）；
- 设置拉伸模式；
- 设置线路；
- 设置自定义皮肤；
- 识别以下手势并进行回调：
	+ 点击
	+ 双击
	+ 左滑
	+ 右滑
	+ 左侧上滑
	+ 左侧下滑
	+ 右侧上滑
	+ 右侧下滑
- 设置跑马灯；
- 自动播放；
- 获取和设置播放速率；
- 获取和设置播放音量；
- 获取并设置开始播放时间；
- 获取并设置当前播放时间；
- 获取媒体时长；
- 获取可播放时长；
- 获取当前是否就绪播放；
- 获取当前加载状态；
- 宏观地，当前是否在加载回调；
- 获取播放结束状态；
- 播放器错误回调；
- 播放；
- 暂停；
- 当前时刻截图；
- 旋转设置到指定方向；
- 弹幕显示、设置与发送；
- 问答；
- 字幕；
- 设置亮度；
- 全屏/半屏切换；
- 手势控制播放进度、亮度、音量、播放、暂停；
- 同步系统控制中心的媒体播放信息；

## 下载器

涉及类：

- 闭源类：
	+ PLVVodDownloadManager（下载管理器）
	+ PLVVodDownloadInfo（下载信息模型）
	+ PLVVodLocalVideo（本地视频模型）

实现功能：

- 设置下载目录；
- 启用蜂窝移动网络进行下载；
- 启用后台下载；
- 队列下载；
- 启用加入下载队列后自动下载；
- 所有下载任务完成回调；
- 下载错误回调；
- 开始队列下载；
- 停止队列下载；
- 删除下载任务；
- 获取所有下载信息模型；
- 删除指定本地视频；
- 删除本地所有视频；
- 获取已下载的本地视频；
- 判断指定视频是否已经下载；
- 每个视频下载信息回调：
	+ 下载状态
	+ 下载速率
	+ 下载进度
