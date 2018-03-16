# 皮肤定制

`PLVVodPlayerViewController` 是播放器基类，不带任何播放控件，用户需要带皮肤控件的播放器，可直接使用 `PLVVodSkinPlayerController`。

若需要自定义皮肤，可实现 `PLVVodPlayerSkinProtocol` 协议，创建皮肤，并设置到 `PLVVodPlayerViewController` 的 `playerControl` 属性。

其具体详细设置可参考 `PLVVodPlayerSkin` 的实现。

实现皮肤的基类没有限制，只需实现 `PLVVodPlayerSkinProtocol` 所需要的接口即可。

## `PLVVodPlayerSkinProtocol` 介绍

实现 `PLVVodPlayerSkinProtocol` 可获得以下的对象：

```objective-c
/// 弱引用的播放器
@property (nonatomic, weak) IBOutlet PLVVodPlayerViewController *delegatePlayer;
```

实现 `PLVVodPlayerSkinProtocol` 的皮肤可获得，弱引用的播放器对象，皮肤可对播放器进行方法调用和属性传值。

```objective-c
/// 清晰度个数
@property (nonatomic, assign) int qualityCount;

/// 当前清晰度
@property (nonatomic, assign) PLVVodQuality quality;
```

皮肤可根据清晰度个数和当前清晰度设置皮肤。

```objective-c
/// 当前是否播放本地视频
@property (nonatomic, assign) BOOL localPlayback;

/// 当前播放速率
@property (nonatomic, assign) double playbackRate;

/// 当前视频拉伸方式
@property (nonatomic, assign) NSInteger scalingMode;

/// 字幕名称
@property (nonatomic, strong) NSArray<NSString *> *subtitleKeys;

/// 选中的字幕名称
@property (nonatomic, copy) NSString *selectedSubtitleKey;
```

皮肤可根据该信息改变皮肤样式。

### 需实现信息

#### 指导页面隐藏导航栏 `shouldHideNavigationBar`

实现该属性，并设置其值。播放器会根据其值隐藏或显示播放器所在控制器的导航栏。

#### 指导状态栏样式 `shouldHideStatusBar`、`statusBarStyle`

实现该属性，并设置其值。播放器所在页面可获取根据该值实现 `-prefersStatusBarHidden` 和 `-preferredStatusBarStyle` 方法。

#### 消息修改回调

- `void (^qualityDidChangeBlock)(PLVVodQuality quality)`
	+ 清晰度修改回调
- `void (^selectedPlaybackRateDidChangeBlock)(double playbackRate)`
	+ 播放速率改变回调
- `void (^scalingModeDidChangeBlock)(NSInteger scalingMode)`
	+ 视频拉伸方式改变回调
- `void (^selectedSubtitleKeyDidChangeBlock)(NSString *selectedSubtitleKey)`
	+ 字幕改变回调

#### 标准控件

- `UIButton *playPauseButton`
	+ 播放/暂停按钮
- `UILabel *timeLabel`
	+ 时间标签
- `UIProgressView *bufferProgressView`
	+ 缓冲进度
- `UISlider *playbackSlider`
	+ 播放进度滑杆
- `UIButton *fullShrinkscreenButton`
	+ 全屏/半屏按钮
- `UISlider *brightnessSlider`
	+ 亮度滑杆
- `UISlider *volumeSlider`
	+ 音量滑杆
