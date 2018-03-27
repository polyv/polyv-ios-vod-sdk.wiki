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

## 播放器播放逻辑流图

![](https://ws1.sinaimg.cn/large/006tNc79gy1fpj55xubhfj31kw1uknfx.jpg)

## `PLVVodPlayerViewController` 功能配置

下面对 `PLVVodPlayerViewController` 播放器功能进行详细描述。

> __注意__
> 
> 由于为播放器赋值 `PLVVodVideo` 对象后，就会马上应用播放器的属性值。因此，__播放器的设置应在赋值 `PLVVodVideo` 对象前进行__。

例如：

```objective-c
// 开启播放器功能
player.enableAd = YES;
player.enableTeaser = YES;
player.rememberLastPosition = YES;

// 设置 `PLVVodVideo` 对象
[player setVideo:video quality:quality];
```

### 设置自定义 viewlog 参数

```objective-c
/// 其他 viewlog 参数，param1~param5 和 key1~key3 参数值需要 UrlSafeBase64 编码
@property (nonatomic, strong) NSDictionary<NSString *, id> *viewlogExtraParams;
```

播放器在播放过程中，会按照其管理的心跳机制进行 viewlog 日志发送，该日志为用户播放信息。除了播放器记录的维度，开发者还可自定义部分参数。具体参数含义与用法，还需联系保利威视技术支持获得帮助。

### 开启|关闭广告

```objective-c
/// 是否开启广告，默认 NO
@property (nonatomic, assign) BOOL enableAd;
```

开启广告后，将根据播放逻辑应用点播后台设置的视频、图片广告。在片头播放之前播放片头广告，暂停播放暂停广告，播放结束播放片尾广告。

> 注意
> 
> 片头广告播放完成后，自动播放片头，若没有片头，或关闭了片头，则自动播放正片。此时不会应用自动播放（`autoplay`）的设置。

### 开启|关闭片头

```objective-c
/// 是否播放片头，默认 NO
@property (nonatomic, assign) BOOL enableTeaser;
```

开启片头后，将根据播放器逻辑应用点播后台设置的视频、图片片头。播放完片头后会自动播放正片。

> 注意
> 
> 此时不会应用自动播放（`autoplay`）的设置。

### 开启|关闭记忆播放位置

```objective-c
/// 是否开启记忆播放位置，默认 NO
@property (nonatomic, assign) BOOL rememberLastPosition;
```

记忆播放位置，顾名思义启用后会记录该视频上一次最后的播放位置。这里的“上一次”指上一次销毁播放器或切换视频的时机。仅当该属性为 `YES` 时，才会记录并更新上一次播放位置。

> 注意
> 
> 视频播放完成后，会清除该视频记录的播放位置。

### 开启|关闭本地视频优先播放

```objective-c
/// 本地视频优先播放，默认为 YES
@property (nonatomic, assign) BOOL localPrior;
```

播放器支持传入 `PLVVodVideo` 对象；而 `PLVVodLocalVideo` 对象是 `PLVVodVideo` 的子类，表达了本地视频数据模型的对象，一样可以传入播放器播放。另一方面，`PLVVodVideo` 对象在经过下载后，可以转为 `PLVVodLocalVideo` 对象，也即是在线视频数据模型转为离线视频模型。

这时就会产生一个问题，当传入 `PLVVodVideo` 对象播放视频时，如果该视频已下载，那么到底是播在线的呢，还是播离线的视频呢？这个属性就是用于解决这个问题的。

当该属性为 `YES`，则在播放器内部会自动检索对应 `PLVVodVideo` 对象的离线视频，若存在则播放离线视频，否则播放在线视频。

当该属性为 `NO`，则根据传入的 `PLVVodVideo` 对象相应地播放视频，若传入 `PLVVodVideo` 对象则播放在线视频，若传入 `PLVVodLocalVideo` 对象则播本地离线视频，找不到资源则播放失败。

开发者可以根据播放器的 `localPlayback` 属性判断当前播放的到底是在线视频还是离线视频。

### 设置跑马灯

```objective-c
/// 跑马灯
@property (nonatomic, strong) PLVMarquee *marquee;
```

使用跑马灯功能需要 CocoaPods 引入 [PLVMarquee](https://github.com/polyv/PLVMarquee) 项目，并创建 `PLVMarquee` 跑马灯模型对象，并传入播放器。

`PLVMarquee` 具体接口文档参照其头文件代码注释。

使用示例：

```objective-c
PLVMarquee *marquee = [[PLVMarquee alloc] init];
marquee.type = PLVMarqueeTypeRollFade;
marquee.maxFadeInterval = 5;
player.marquee = marquee;
```

> 注意
> 
> 跑马灯功能目前并无与点播后台跑马灯接口接入，因此所有数据都是本地数据。

### 设置视频模型

```objective-c
/// video 模型
@property (nonatomic, strong) PLVVodVideo *video;

/**
 指定/切换 PLVVodVideo 对象，及其清晰度

 @param video PLVVodVideo 对象
 @param quality 清晰度
 */
- (void)setVideo:(PLVVodVideo *)video quality:(PLVVodQuality)quality;
```

该属性可以获取开发者设置的 `PLVVodVideo` 视频数据模型对象。该属性是读写属性，因此也可以使用该属性设置 `PLVVodVideo` 对象，直接设置该属性时，会使用后台设置的“默认清晰度”。

若希望设置自定义的清晰度，则需使用 `-setVideo:quality:` 方法。

### 切换清晰度

```objective-c
/**
 切换码率，若码率不符合则自动切换到附近的清晰度

 @param quality 清晰度
 */
- (void)switchQuality:(PLVVodQuality)quality;
```

播放器支持切换来自点播后台所提供的清晰度。切换清晰度，应只调用 `-switchQuality:` 方法。若需要知道该视频支持哪些清晰度，可读取 `PLVVodVideo` 对象的 `qualityCount` 属性，以获取可用的清晰度数量。

### 切换线路

```objective-c
/// 路由线路，仅对加密视频有效，传入 POVVodVideo 对象中 availableRouteLines 数组的元素
@property (nonatomic, copy) NSString *routeLine;
```

切换线路指切换视频所访问的 CDN 服务商，加密的点播视频保利威视提供了多种线路切换，设置该属性即可完成线路的切换。线路来源可从 `PLVVodVideo` 对象的 `availableRouteLines` 选取。

### 设置皮肤

```objective-c
/// 播放控制
@property (nonatomic, strong) IBOutlet id<PLVVodPlayerSkinProtocol> playerControl;
```

播放器皮肤需要外部自定义（可参考 `PLVVodPlayerSkin` 的实现），只需遵守并实现 `PLVVodPlayerSkinProtocol` 的接口即可作为皮肤传入播放器，不限定实现的类型。具体皮肤的定制，可参考 [皮肤定制](./SkinCustomization)。

### 开启|关闭后台播放

```objective-c
/// 是否允许后台播放
@property (nonatomic, assign) BOOL enableBackgroundPlayback;
```

后台播放指允许 App 返回到桌面或锁屏后，播放器依然能够播放音频的功能。要使用该功能，处理开启该属性为，还需在 App 所在项目 “Capability” 中开启 “Background Modes” 中的 “Audio, AirPlay, and Picture in Picture”。

![](https://ws4.sinaimg.cn/large/006tNc79gy1fpj3y7emlej30ee079js2.jpg)

对应 `info.plist` 的设置为：

```xml
<key>UIBackgroundModes</key>
<array>
	<string>audio</string>
</array>
```

### 开启|关闭自动播放

```objective-c
/// 自动播放，默认 YES
@property (nonatomic, assign) BOOL autoplay;
```

开启该属性，则视频载入后会立即播放。否则，需要开发者调用 `-play` 方法，播放器才会播放视频。

### 设置视频画面拉伸模式

```objective-c
/// 拉伸模式
@property (nonatomic, assign) PLVVodMovieScalingMode scalingMode;

/// 拉伸模式
typedef NS_ENUM(NSInteger, PLVVodMovieScalingMode) {
	PLVVodMovieScalingModeNone,
	PLVVodMovieScalingModeAspectFit,
	PLVVodMovieScalingModeAspectFill,
	PLVVodMovieScalingModeFill
};
```

视频画面拉伸模式与 `UIView` 的 `contentMode` 定义类似，可参照其定义。

### 设置播放速度

```objective-c
/// 播放速度
@property (nonatomic, assign) double playbackRate;
```

播放器支持设置播放速度以实现倍速播放。正常播放速度为 1.0。开发者可以通过该值获取播放器当前的播放速度。

### 设置播放音量

```objective-c
/// 播放音量
@property (nonatomic, assign) double playbackVolume;
```

播放器支持设置播放音量。该音量区别于系统音量，可以感性认为该音量值为 0~系统当前音量。开发者可以通过该值获取播放器当前的播放音量。

### 设置开始播放时间

```objective-c
/// 开始播放时间
@property (nonatomic, assign) NSTimeInterval startPlaybackTime;
```

开发者设置了开始播放时间后，播放器开始播放时会跳转到该该时间。播放器中的 [记忆播放位置](#开启|关闭记忆播放位置) 功能也是通过设置该属性来实现。

### 播放进度跳转

```objective-c
/// 当前播放时间
@property (nonatomic, assign) NSTimeInterval currentPlaybackTime;
```

播放器通过设置 `currentPlaybackTime` 属性来进行 seek 操作。同样，开发者可以通过该值获取当前播放时间，进一步，通过与 `duration` 属性的计算，可得出当前的播放进度。

### 全屏与半屏切换

```objective-c
/// 当前是否全屏
@property (nonatomic, assign, readonly) BOOL fullscreen;

/// 旋转设备到指定方向
+ (void)rotateOrientation:(UIInterfaceOrientation)orientation;
```

播放器没有显式给出切换全屏的方法，取而代之的是以一种用户体验更佳的方式——使用旋转设备方向切换全屏/半屏。具体实现可参考 `PLVVodPlayerSkin` 的实现。

为了方便用户主动调用旋转设备方向，播放器提供了旋转设备方向的类方法 `+rotateOrientation:`，调用该方法可强制旋转设备到指定方向。

## 状态获取与回调

### 当前清晰度

```objective-c
/// 当前清晰度
@property (nonatomic, assign, readonly) PLVVodQuality quality;
```

该属性可获取当前播放视频的清晰度，播放器播放离线视频、在线视频都能提供准确的值。

### 用户播放时间

```objective-c
/// 用户播放时间
@property (nonatomic, assign, readonly) NSTimeInterval viewerWatchDuration;
```

该属性可获取 App 使用者播放当前视频的时间。该时长仅当用户播放中的时候才会统计，暂停时停留的时间并不会计算。

> 注意
> 
> 切换视频时，该值会进行归零。

### 用户停留时间

```objective-c
/// 用户停留时间
@property (nonatomic, assign, readonly) NSTimeInterval viewerStayDuration;
```

该属性可获取 App 使用者打开播放器，在该视频停留的时间。

> 注意
> 
> 切换视频时，该值会进行归零。

### 获取手势类型与回调

```objective-c
/// 识别手势类型
@property (nonatomic, assign, readonly) PLVVodGestureType gestureType;
/// 手势识别回调
@property (nonatomic, copy) void (^gestureCallback)(PLVVodPlayerViewController *player, UIGestureRecognizer *recognizer, PLVVodGestureType gestureType);
/// 手势识别时忽略的视图
@property (nonatomic, strong) NSArray *doNotReceiveGestureViews;

/// 手势识别类型
typedef NS_ENUM(NSInteger, PLVVodGestureType) {
	//// 未知
	PLVVodGestureTypeUnknown,
	/// 点击
	PLVVodGestureTypeTap,
	/// 双击
	PLVVodGestureTypeDoubleTap,
	/// 左滑
	PLVVodGestureTypeLeftPan,
	/// 右滑
	PLVVodGestureTypeRightPan,
	/// 左侧上滑
	PLVVodGestureTypeLeftSideUpPan,
	/// 左侧下滑
	PLVVodGestureTypeLeftSideDownPan,
	/// 右侧上滑
	PLVVodGestureTypeRightSideUpPan,
	/// 右侧下滑
	PLVVodGestureTypeRightSideDownPan
};
```

播放器支持识别 8 种手势，并把识别的手势类型与响应事件回调出来。开发者可根据实际需求实现手势事件。具体使用方式，可参考 `PLVVodSkinPlayerController` 中的实现。若不希望某些视图响应播放器的手势，可设置 `doNotReceiveGestureViews` 数组，添加忽略手势事件响应的视图。

### 获取时长

```objective-c
/// 媒体时长
@property (nonatomic, assign, readonly) NSTimeInterval duration;

/// 可播放时长
@property (nonatomic, assign, readonly) NSTimeInterval playableDuration;
```

通过 `currentPlaybackTime` 与 `duration` 的运算可得出当前的播放进度，通过 `playableDuration` 与 `duration` 可得出当前的缓冲进度。

### 获取当前时刻截图

```objective-c
/// 当前时刻的截图
- (UIImage *)snapshot;
```

播放器可通过 `-snapshot` 方法获得当前时刻的视频截图。

### 播放与播放器状态

```objective-c
/// 是否就绪播放
@property (nonatomic, assign, readonly) BOOL preparedToPlay;

/// 播放状态
@property (nonatomic, assign, readonly) PLVVodPlaybackState playbackState;

/// 加载状态
@property (nonatomic, assign, readonly) PLVVodLoadState loadState;

/// 是否播放结束
@property (nonatomic, assign, readonly) BOOL reachEnd;

/// 播放状态
typedef NS_ENUM(NSInteger, PLVVodPlaybackState) {
	PLVVodPlaybackStateStopped,
	PLVVodPlaybackStatePlaying,
	PLVVodPlaybackStatePaused,
	PLVVodPlaybackStateInterrupted,
	PLVVodPlaybackStateSeekingForward,
	PLVVodPlaybackStateSeekingBackward
};

/// 加载状态
typedef NS_OPTIONS(NSUInteger, PLVVodLoadState) {
	PLVVodLoadStateUnknown        = 0,
	PLVVodLoadStatePlayable       = 1 << 0,
	PLVVodLoadStatePlaythroughOK  = 1 << 1, // Playback will be automatically started in this state when shouldAutoplay is YES
	PLVVodLoadStateStalled        = 1 << 2, // Playback will be automatically paused in this state, if started
};
```

视频播放状态、载入状态以及播放器状态可直接从这些属性获取。若需状态回调，还需注册监听 IJKplayer 的事件通知。以下列出常用的通知名称。

```objective-c
/// 播放就绪通知
IJKMediaPlaybackIsPreparedToPlayDidChangeNotification

/// 媒体加载状态变更通知
IJKMoviePlayerLoadStateDidChangeNotification

/// 播放结束通知
IJKMoviePlayerPlaybackDidFinishNotification
IJKMoviePlayerPlaybackDidFinishReasonUserInfoKey

/// 播放状态变更通知
IJKMoviePlayerPlaybackStateDidChangeNotification

/// 第一帧渲染通知
IJKMoviePlayerFirstVideoFrameRenderedNotification
IJKMoviePlayerFirstAudioFrameRenderedNotification
IJKMoviePlayerFirstAudioFrameDecodedNotification
IJKMoviePlayerFirstVideoFrameDecodedNotification
IJKMoviePlayerOpenInputNotification

/// 跳转完成通知
IJKMPMoviePlayerAccurateSeekCompleteNotification
```

#### 便利状态

特别地，为了简化开发者的工作，播放器还提供了几个便利的简化状态。

```objective-c
/// 是否正在载入回调
@property (nonatomic, copy) void (^loadingHandler)(BOOL isLoading);
```

该回调从宏观上整合了播放器在所有资源的加载状态。其回调参数 `isLoading`，则表示播放器当时是否在载入中，开发者可直接在该回调中，进行 UI 的变更。

```objective-c
/// 播放器错误回调
@property (nonatomic, copy) void (^playerErrorHandler)(PLVVodPlayerViewController *player, NSError *error);
```

该属性回调了播放器在播放过程中所有错误，并以标准的 `NSError` 回调错误信息。开发者可以在该回调中做错误处理和错误信息的展示。

> __若是按照 `PLVVodPlayerSkinProtocol` 实现皮肤或使用 `PLVVodSkinPlayerController`，则基本不需要实现其状态回调，其回调实现已在播放器内部完成。__