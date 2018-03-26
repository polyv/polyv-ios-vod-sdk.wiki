# 1.x.x 迁移指南

## 概述

本项目是点播 SDK 2.x.x 的示例 Demo，其 1.x.x 项目为 [polyv-ios-client-demo](https://github.com/easefun/polyv-ios-client-demo)，由于 2.x.x 并不是在 1.x.x 的继承上开发的，因此没有放在同一个项目中，也因为这样，2.x.x 接口也会与 1.x.x 不一样。

本文档通过常用的使用方式介绍如何快速从点播 1.x.x SDK 迁移到 2.x.x 中。

## 配置播放器

类名变化：

| 1.x.x                   | 2.x.x                      |
| ----------------------- | -------------------------- |
| SkinVideoViewController | PLVVodSkinPlayerController |

其详细配置可参考 `PLVSimpleDetailController`、`PLVCourseDetailController` 或 `PLVVodVidTestController` 中的配置。

### 部署

1.x.x 部署：

```objective-c
// 初始化
_videoPlayer = [[SkinVideoViewController alloc] initWithFrame:CGRectMake(self.view.frame.origin.x, self.view.frame.origin.y, width, width*(9.0/16.0))];
[_videoPlayer configObserver];

// 添加到视图
[self.view addSubview:self.videoPlayer.view];
[self.videoPlayer setParentViewController:self];

// 需要保留导航栏
[self.videoPlayer keepNavigationBar:YES];
[self.videoPlayer setNavigationController:self.navigationController];
```

2.x.x 不再使用 frame 布局，而是采用 Auto Layout 的方式布局。2.x.x 为方便开发者使用 Auto Layout，免去了自动布局的代码，取而代之的是需要事先布局一个在竖屏状态或半屏状态时的占位视图：

![](./img/player_layout.jpg)

2.x.x 播放器部署代码如下：

```objective-c
PLVVodSkinPlayerController *player = [[PLVVodSkinPlayerController alloc] initWithNibName:nil bundle:nil];
[player addPlayerOnPlaceholderView:self.playerPlaceholder rootViewController:self];
self.player = player;
```

2.x.x 播放器部署不需要主动调用配置方法实现配置，其 SDK 内部会在恰当的时刻完成配置。

若需要实现像 Demo 那样由播放器控制状态栏（statu bar）样式，还需实现两个 `UIViewController` 方法。

```objective-c
- (BOOL)prefersStatusBarHidden {
	return self.player.prefersStatusBarHidden;
}
- (UIStatusBarStyle)preferredStatusBarStyle {
	return self.player.preferredStatusBarStyle;
}
```

> 由于 `PLVVodPlayerViewController` 基类播放器基类是 `UIViewController` 的子类，因此你甚至可以像使用普通 `UIViewController` 对象一样操作播放器。

### 设置播放视频

1.x.x 设置播放视频：

```objective-c
[self.videoPlayer setVid:self.video.vid];
```

2.x.x 设置播放视频：

```objective-c
_weak typeof(self) weakSelf = self;
[PLVVodVideo requestVideoWithVid:vid completion:^(PLVVodVideo *video, NSError *error) {
	if (!video.available) return;
	weakSelf.player.video = video;
}];
```

2.x.x 播放给定 vid 的视频是通过获取一个 `PLVVodVideo` 对象，并传递给播发器实现播放视频的。虽说操作比以前复杂了，但这大大提高了数据的统一性，其体现在 SDK 的下载视频接口也是通过传递 `PLVVodVideo` 对象来添加下载。另一方面，也提高了视频数据的可复用性，用户根据获取的 `PLVVodVideo` 对象，通过访问其属性，可获得该视频的所有可用信息。