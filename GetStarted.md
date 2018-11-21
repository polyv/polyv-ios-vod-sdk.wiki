# 点播 SDK 2.x.x 接入指南

本文档详细介绍介绍如何接入使用点播 SDK。

## 开发准备

### 开发环境

- Xcode 最新版本；
- CocoaPods 最新版本；

### 项目准备

1. 创建 Podfile。

```shell
pod init
```

2. 编辑 Podfile，添加点播 SDK Pod。

```ruby
pod 'PolyvVodSDK'
```

3. 安装 Pod。

```shell
pod install
```

若只是更新版本，则只需要更新 Pod：

```ruby
pod update
```



配置项目，设置支持方向（Device Orientation）：横屏竖屏都需要支持。

![](https://ws2.sinaimg.cn/large/006tKfTcgy1fj2wocdf4jj30e004wwef.jpg)

添加相册权限请求。由于 `PLVVodSkinPlayerController` 截图后直接保存到系统相册，因此需要在 `info.plist` 添加系统相册的权限请求。

添加后台播放权限。由于 `PLVVodPlayerViewController` 支持后台播放，因此需要在 `info.plist` 开启后台播放权限。

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>允许App访问相册以保存截图</string>

<key>UIBackgroundModes</key>
<array>
	<string>audio</string>
</array>
```

### 加入开源组件（可选）

1. 直接拖入 `PolyvVodSDKDemo/PolyvOpenSourceModule` 文件夹，Destination: Copy items if needed，Added folders: Create groups，Add to targets。
2. 编辑 Podfile，添加开源组件。

```ruby
# POLYV Open Source
pod 'PLVVodDanmu'
pod 'PLVSubtitle'

# 若支持ios8，此组件必选，因为ios9 及以上才支持UIStackView
pod 'FDStackView'
```

## 快速开始

### 配置 SDK

访问 [保利威视点播后台](http://my.polyv.net/secure/setting/api)，获取账号 API 信息。

使用加密串配置账号：

```objective-c
NSString *vodKey = <#点播 SDK 加密串#>;
NSString *decodeKey = <#加密密钥#>;
NSString *decodeIv = <#加密向量#>;
PLVVodSettings *settings = [PLVVodSettings settingsWithConfigString:vodKey key:decodeKey iv:decodeIv error:&error];
```

或使用 userid、readtoken、writetoken、secretkey 配置账号：

```objective-c
PLVVodSettings *settings = [PLVVodSettings settingsWithUserid:<#userid#> readtoken:<#readtoken#> writetoken:<#writetoken#> secretkey:<#secretkey#>];
```

### 部署播放器

为了更方便布局和实现自动布局，需要在页面上布局一个用于放置播放器的 UIView 对象，如 `PLVCourseDetailController` 或 `PLVSimpleDetailController` 页面。

```objective-c
// 初始化播放器
PLVVodPlayerViewController *player = [[PLVVodPlayerViewController alloc] initWithNibName:nil bundle:nil];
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

## 知识补充与建议

### CocoaPods 使用

为了与依赖库接口，本 Demo 项目使用 CocoaPods 管理依赖库，因此需要了解 CocoaPods 的基本操作。

首先需要确保本机是否已安装最新版本的 CocoaPods：

```sehll
➜  POVPlayer git:(master) ✗ pod --version
1.4.0
```

如果没有输出版本，则需要到 [CocoaPods 官网](https://cocoapods.org/) 下载最新版本进行安装。

安装 Podfile 所指定的库：

```shell
pod install
```

更新 pod 库：

```shell
pod update
```