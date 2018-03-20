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

![播放流图](http://repo.polyv.net/ios/documents/vodsdk/Asset/player_flow.svg)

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
player.autoContinue = YES;

// 设置 `PLVVodVideo` 对象
[player setVideo:video quality:quality];
```

#### 开启|关闭广告

```objective-c
/// 是否开启广告，默认 NO
@property (nonatomic, assign) BOOL enableAd;
```

开启广告后，将根据播放逻辑应用点播后台设置的视频、图片广告。在片头播放之前播放片头广告，暂停播放暂停广告，播放结束播放片尾广告。

> 注意
> 
> 片头广告播放完成后，自动播放片头，若没有片头，或关闭了片头，则自动播放正片。此时不会应用自动播放（`autoplay`）的设置。

#### 开启|关闭片头

```objective-c
/// 是否播放片头，默认 NO
@property (nonatomic, assign) BOOL enableTeaser;
```

开启片头后，将根据播放器逻辑应用点播后台设置的视频、图片片头。播放完片头后会自动播放正片。

> 注意
> 
> 此时不会应用自动播放（`autoplay`）的设置。

#### 开启|关闭记忆播放位置

```objective-c
/// 是否开启记忆播放位置，默认 NO
@property (nonatomic, assign) BOOL rememberLastPosition;
```

记忆播放位置，顾名思义启用后会记录该视频上一次最后的播放位置。这里的“上一次”指上一次销毁播放器或切换视频的时机。仅当该属性为 `YES` 时，才会记录并更新上一次播放位置。

> 注意
> 
> 视频播放完成后，会清除该视频记录的播放位置。

#### 开启|关闭本地视频优先播放

```objective-c
/// 本地视频优先播放，默认为 YES
@property (nonatomic, assign) BOOL localPrior;
```

播放器支持传入 `PLVVodVideo` 对象；而 `PLVVodLocalVideo` 对象是 `PLVVodVideo` 的子类，表达了本地视频数据模型的对象，一样可以传入播放器播放。另一方面，`PLVVodVideo` 对象在经过下载后，可以转为 `PLVVodLocalVideo` 对象，也即是在线视频数据模型转为离线视频模型。

这时就会产生一个问题，当传入 `PLVVodVideo` 对象播放视频时，如果该视频已下载，那么到底是播在线的呢，还是播离线的视频呢？这个属性就是用于解决这个问题的。

当该属性为 `YES`，则在播放器内部会自动检索对应 `PLVVodVideo` 对象的离线视频，若存在则播放离线视频，否则播放在线视频。

当该属性为 `NO`，则根据传入的 `PLVVodVideo` 对象相应地播放视频，若传入 `PLVVodVideo` 对象则播放在线视频，若传入 `PLVVodLocalVideo` 对象则播本地离线视频，找不到资源则播放失败。

开发者可以根据播放器的 `localPlayback` 属性判断当前播放的到底是在线视频还是离线视频。

#### 设置跑马灯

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

#### 切换清晰度

```objective-c
/**
 切换码率，若码率不符合则自动切换到附近的清晰度

 @param quality 清晰度
 */
- (void)switchQuality:(PLVVodQuality)quality;
```

播放器支持切换来自点播后台所提供的清晰度。切换清晰度，应只调用 `-switchQuality:` 方法。若需要知道该视频支持哪些清晰度，可读取 `PLVVodVideo` 对象的 `qualityCount` 属性，以获取可用的清晰度数量。

#### 切换线路

```objective-c
/// 路由线路，仅对加密视频有效，传入 POVVodVideo 对象中 availableRouteLines 数组的元素
@property (nonatomic, copy) NSString *routeLine;
```

切换线路指切换视频所访问的 CDN 服务商，加密的点播视频保利威视提供了多种线路切换，设置该属性即可完成线路的切换。线路来源可从 `PLVVodVideo` 对象的 `availableRouteLines` 选取。

#### 设置皮肤

```objective-c
/// 播放控制
@property (nonatomic, strong) IBOutlet id<PLVVodPlayerSkinProtocol> playerControl;
```

播放器皮肤需要外部自定义（可参考 `PLVVodPlayerSkin` 的实现），只需遵守并实现 `PLVVodPlayerSkinProtocol` 的接口即可作为皮肤传入播放器，不限定实现的类型。具体皮肤的定制，可参考 [皮肤定制](./SkinCustomization)。

#### 开启|关闭后台播放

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

## 状态获取与对调