# POLYV iOS VOD SDK 2.0 接入指南

## 概述

POLYV iOS VOD SDK（保利威视 iOS 点播 SDK）是由广州易方信息科技股份有限公司开发的，一款基于 IJKplayer 的 iOS 点播视频播放、下载的播放器。本项目是集成了保利威视点播 SDK 的 Demo 项目，以源代码的形式详细展示了其中播放器的使用、播放器功能扩展、皮肤创建、皮肤接入、下载器使用、下载器扩展等功能。开发者下载或 Git Clone 本项目，经过简单的配置就可运行 Demo。

Demo 项目基于现保利威视网校产品的接口进行搭建，模拟了一个网校 APP 的基本业务逻辑，充分展示如何使用点播 SDK 搭建属于自己的网校平台。

点播 SDK（`PolyvVodSDK`）已打包并发布到 CocoaPods 平台，开发者可直接通过 CocoaPods 直接依赖，详见 `Podfile` 的使用。

点播 SDK 全部功能，除了核心业务功能在 CocoaPods 平台的 `PolyvVodSDK`，还包含一部分非核心业务的功能以开源的形式放置到 `PolyvVodSDKDemo/PolyvOpenSourceModule` 目录，以及部分通过 CocoaPods 库形式引入，开发者可根据自己的业务需求对这部分代码进行个性化修改，这些开源功能包括：

- 实用分类（Category）
- 问答模块（Exam）
- 播放器皮肤（Skin）
- 弹幕组件（PLVVodDanmu）
- 定时器组件（PLVTimer）
- 跑马灯组件（PLVMarquee）
- 字幕组件（PLVSubtitle）

## 项目结构

下面列表展示了 Demo 项目的项目结构：

```
PolyvVodSDKDemo
├── Podfile（Pod 依赖库列表）
├── PolyvVodSDKDemo.xcodeproj
├── PolyvVodSDKDemoTests
├── PolyvVodSDKDemoUITests
└── PolyvVodSDKDemo
    ├── AppDelegate.h
    ├── AppDelegate.m
    ├── Assets.xcassets
    ├── Base.lproj
    │   └── Main.storyboard
    ├── Classes（Demo App 项目主要类）
    │   ├── Course
    │   │   ├── PLVCourseDetailController.h（课程详情页）
    │   │   ├── PLVCourseDetailController.m
    │   │   ├── PLVCourseIntroductionController.h（课程介绍控制器）
    │   │   ├── PLVCourseIntroductionController.m
    │   │   ├── PLVCourseListController.h（课程列表页）
    │   │   ├── PLVCourseListController.m
    │   │   ├── PLVCourseVideoListController.h（课程视频列表控制器）
    │   │   └── PLVCourseVideoListController.m
    │   ├── Foundation+Log.m
    │   ├── Model（模型类）
    │   │   ├── PLVCourse.h
    │   │   ├── PLVCourse.m
    │   │   ├── PLVCourseSection.h
    │   │   ├── PLVCourseSection.m
    │   │   ├── PLVCourseVideo.h
    │   │   ├── PLVCourseVideo.m
    │   │   ├── PLVSchool.h
    │   │   ├── PLVSchool.m
    │   │   ├── PLVTeacher.h
    │   │   ├── PLVTeacher.m
    │   │   ├── PLVVodAccountVideo.h
    │   │   └── PLVVodAccountVideo.m
    │   ├── Networking（网络接口类）
    │   │   ├── PLVCourseNetworking.h
    │   │   └── PLVCourseNetworking.m
    │   ├── PLVAccountVideoListController.h（点播账号视频列表页）
    │   ├── PLVAccountVideoListController.m
    │   ├── PLVDownloadListController.h（下载列表页）
    │   ├── PLVDownloadListController.m
    │   ├── PLVVodVidTestController.h（vid 测试页）
    │   ├── PLVVodVidTestController.m
    │   └── View（视图类）
    │       ├── PLVCourseBannerReusableView.h
    │       ├── PLVCourseBannerReusableView.m
    │       ├── PLVCourseCell.h
    │       ├── PLVCourseCell.m
    │       ├── PLVLoadCell.h
    │       ├── PLVLoadCell.m
    │       ├── PLVTitleHeaderReusableView.h
    │       ├── PLVTitleHeaderReusableView.m
    │       ├── PLVToolbar.h
    │       ├── PLVToolbar.m
    │       ├── PLVVideoCell.h
    │       └── PLVVideoCell.m
    ├── Info.plist
    ├── LaunchScreen.storyboard
    ├── PolyvOpenSourceModule（开源模块）
    │   ├── PLVVodResources.xcassets（皮肤资源）
    │   ├── Category（实用分类）
    │   │   ├── NSString+PLVVod.h
    │   │   ├── NSString+PLVVod.m
    │   │   ├── PLVVodDanmu+PLVVod.h
    │   │   ├── PLVVodDanmu+PLVVod.m
    │   │   ├── UIColor+PLVVod.h
    │   │   ├── UIColor+PLVVod.m
    │   │   ├── UIControl+PLVVod.h
    │   │   ├── UIControl+PLVVod.m
    │   │   ├── UINavigationController+PLVVod.h
    │   │   ├── UINavigationController+PLVVod.m
    │   │   ├── UIView+PLVVod.h
    │   │   └── UIView+PLVVod.m
    │   ├── Exam（问答模块）
    │   │   ├── ExplanationView（问答解释视图）
    │   │   │   ├── PLVVodExplanationView.h
    │   │   │   └── PLVVodExplanationView.m
    │   │   ├── PLVVodExamViewController.h（问答页面）
    │   │   ├── PLVVodExamViewController.m
    │   │   ├── PLVVodExamViewController.xib
    │   │   └── QuestionView（问答问题视图）
    │   │       ├── PLVVodOptionCell.h
    │   │       ├── PLVVodOptionCell.m
    │   │       ├── PLVVodOptionCell.xib
    │   │       ├── PLVVodQuestion.h
    │   │       ├── PLVVodQuestion.m
    │   │       ├── PLVVodQuestionReusableView.h
    │   │       ├── PLVVodQuestionReusableView.m
    │   │       ├── PLVVodQuestionReusableView.xib
    │   │       ├── PLVVodQuestionView.h
    │   │       └── PLVVodQuestionView.m
    │   └── Skin（播放器皮肤）
    │       ├── PLVVodPlayerSkin.h
    │       ├── PLVVodPlayerSkin.m
    │       ├── PLVVodPlayerSkin.xib
    │       ├── PLVVodSkinPlayerController.h
    │       ├── PLVVodSkinPlayerController.m
    │       └── View
    │           ├── PLVVodDanmuSendView.h
    │           ├── PLVVodDanmuSendView.m
    │           ├── PLVVodDefinitionPanelView.h
    │           ├── PLVVodDefinitionPanelView.m
    │           ├── PLVVodFullscreenView.h
    │           ├── PLVVodFullscreenView.m
    │           ├── PLVVodGestureIndicatorView.h
    │           ├── PLVVodGestureIndicatorView.m
    │           ├── PLVVodPlaybackRatePanelView.h
    │           ├── PLVVodPlaybackRatePanelView.m
    │           ├── PLVVodSettingPanelView.h
    │           ├── PLVVodSettingPanelView.m
    │           ├── PLVVodShrinkscreenView.h
    │           └── PLVVodShrinkscreenView.m
    ├── Vendor
    │   └── DLSlideView（分页控制器组件）
    └── main.m

```

## 开发准备

### 开发环境

- Xcode 最新版本；
- CocoaPods 最新版本；

### 项目准备

安装 Podfile 所需要的 CocoaPods 库。

```shell
pod install
```

配置项目，设置支持方向（Device Orientation）：横屏竖屏都需要支持。

![](https://ws2.sinaimg.cn/large/006tKfTcgy1fj2wocdf4jj30e004wwef.jpg)

## 快速开始

### 部署播放器

为了更方便布局和实现自动布局，需要在页面上布局一个用于放置播放器的 UIView 对象，如 `PLVCourseDetailController` 页面。

```objective-c
// 初始化播放器
PLVVodSkinPlayerController *player = [[PLVVodSkinPlayerController alloc] initWithNibName:nil bundle:nil];
[player addPlayerOnPlaceholderView:self.playerPlaceholder rootViewController:self];
self.player = player;

// 获取 video 对象，并设置播放器
self.player.video = video;
```

无需编译一行布局代码，播放器就可以实现自动布局，以及半屏/全屏的切换。

若需获取播放器回调信息，可通过 IJKplayer 通知回调进行监听处理。

### 部署下载器

下载器的使用主要通过 `PLVVodDownloadManager` 单例对象的调用实现。`PLVVodDownloadManager` 主要负责下载队列的管理；而每个视频的下载信息回调，则由 `PLVVodDownlaodInfo` 对象来完成，每次加入下载队列，可相应获得一个 `PLVVodDownlaodInfo` 对象，当然也可以通过 `PLVVodDownloadManager` 单例对象，一次获得所有的下载信息。在 `PLVVodDownlaodInfo` 对象，实现其回调 Block 就可实现下载信息回调处理。

下载器的使用详见 `PLVDownloadListController` 的实现。

为实现后台下载，需要在 `AppDelegate.m` 中对下载器进行配置：

```objective-c
// 为后台下载进行桥接
- (void)application:(UIApplication *)application handleEventsForBackgroundURLSession:(NSString *)identifier completionHandler:(void (^)(void))completionHandler {
	[PLVVodDownloadManager sharedManager].backgroundCompletionHandler = completionHandler;
}
```

加入下载队列：

```objective-c
PLVVodDownloadInfo *info = [[PLVVodDownloadManager sharedManager] downloadVideo:video];
```

下载信息获取：

```objective-c
__weak typeof(self) weakSelf = self;
PLVVodDownloadManager *downloadManager = [PLVVodDownloadManager sharedManager];

// 获取当前以及历史下载信息列表
[downloadManager requestDownloadInfosWithCompletion:^(NSArray<PLVVodDownloadInfo *> *downloadInfos) {
	weakSelf.downloadInfos = downloadInfos.mutableCopy;
	// 在主线程刷新UI
}];

// 所有下载完成回调
downloadManager.completeBlock = ^{
	// 在主线程刷新UI
};

// 下载错误回调
[PLVVodDownloadManager sharedManager].downloadErrorHandler = ^(PLVVodVideo *video, NSError *error) {
	NSLog(@"download error: %@\n%@", video, error);
};
```

下载队列操作：

```objective-c
PLVVodDownloadManager *downloadManager = [PLVVodDownloadManager sharedManager];
// 开始队列下载
[downloadManager startDownload];

// 开始队列下载
[downloadManager stopDownload];

// 移除下载
[downloadManager removeDownloadWithVid:downloadInfo.video.vid error:nil];
```

下载信息更新：

```objective-c
PLVVodDownloadInfo *info;

// 下载状态改变回调
info.stateDidChangeBlock = ^(PLVVodDownloadInfo *info) {
	// 在主线程刷新UI
};
// 下载进度回调
info.progressDidChangeBlock = ^(PLVVodDownloadInfo *info) {
	//NSLog(@"vid: %@, progress: %f", info.vid, info.progress);
	// 在主线程刷新UI
};
// 下载速率回调
info.bytesPerSecondsDidChangeBlock = ^(PLVVodDownloadInfo *info) {
	NSString *speedString = [NSByteCountFormatter stringFromByteCount:info.bytesPerSeconds countStyle:NSByteCountFormatterCountStyleFile];
	speedString = [speedString stringByAppendingFormat:@"/s"];
	// 在主线程刷新UI
};

```