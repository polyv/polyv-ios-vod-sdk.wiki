# SDK 配置

本文档详细介绍了 SDK 的配置，主要围绕 `PLVVodSettings` 和 `PLVVodDownloadManager` 两个单例类进行叙述。

由于 `PLVVodSettings` 和 `PLVVodDownloadManager` 都是单例对象，为了方便与准确，可以直接在 `AppDelegate` 的 `-application:didFinishLaunchingWithOptions:` 方法中进行配置。

## `PLVVodSettings`

SDK 全局设置，可通过该类配置账号、日志、以及涉及影响整个 SDK 功能的一些全局配置。

### 获取 SDK 版本

访问全局变量 `PLVVodSdkVersion`。

版本号组成：`<主版本号>.<次版本号>.<补丁号>+<构建日期>`
如：2.0.1+170928

### 配置账号信息

账号信息由方法设置，从属性访问。每次设置账号信息都会重新生成 `PLVVodSettings` 对象。设置账号可使用以下方法：

```objective-c
/**
 通过 userid、readtoken、writetoken、secretkey 配置账号

 @param userid userid
 @param readtoken readtoken
 @param writetoken writetoken
 @param secretkey secretkey
 @return 新的 PLVVodSettings 静态对象
 */
+ (instancetype)settingsWithUserid:(NSString *)userid readtoken:(NSString *)readtoken writetoken:(NSString *)writetoken secretkey:(NSString *)secretkey;

/**
 使用加密串配置账号

 @param configString 加密串
 @param error 解密、配置过程的错误
 @return 新的 PLVVodSettings 静态对象
 */
+ (instancetype)settingsWithConfigString:(NSString *)configString error:(NSError **)error ;
/**
 使用加密串、加密秘钥、加密向量配置账号

 @param configString 加密串
 @param key 加密秘钥
 @param iv 加密向量
 @param error 解密、配置过程的错误
 @return 新的 PLVVodSettings 静态对象
 */
+ (instancetype)settingsWithConfigString:(NSString *)configString key:(NSString *)key iv:(NSString *)iv error:(NSError **)error;
```

如 Demo 中的配置：

```objective-c
PLVVodSettings *settings = [PLVVodSettings settingsWithConfigString:vodKey key:decodeKey iv:decodeIv error:&error];
NSLog(@"settings: %@", settings);
```

配置后，可直接通过 `PLVVodSettings` 对象的 `userid`、`readtoken`、`writetoken`、`secretkey` 只读属性访问。

### 配置额外的日志统计信息

用户若希望在保利威视的点播日志系统中加入终端用户（App 的使用者）信息，可配置以下属性：

- `PLVVodSettings` 对象的 `viewerId` 字符串属性。该属性用于指定观看者 ID。
- `PLVVodSettings` 对象的 `viewerName` 字符串属性。该属性用于指定观看者昵称。
- `PLVVodPlayerViewController` 播放器对象的 `viewlogExtraParams` 字典属性。该属性用与指定 viewlog 的部分参数。
	+ viewlog 的其他参数，param1~param5 和 key1~key5 参数值需要 UrlSafeBase64 编码。

### 日志等级

点播 SDK 内部使用自建的日志等级系统，开发者可以根据自己的需要设置个性化 的日志等级。

```objective-c
/// 日志输出等级，默认为 PLVVodLogLevelWithoutDebug
@property (nonatomic, assign) PLVVodLogLevel logLevel;

/// 日志等级
typedef NS_OPTIONS(NSUInteger, PLVVodLogLevel) {
	PLVVodLogLevelSilent= 0,		// 禁用日志输出
	PLVVodLogLevelError	= 1 << 0,	// 只输出错误日志
	PLVVodLogLevelWarn	= 1 << 1,	// 只输出警告日志
	PLVVodLogLevelInfo	= 1 << 2,	// 只输出信息日志
	PLVVodLogLevelDebug	= 1 << 3,	// 只输出调试日志
	PLVVodLogLevelWithoutDebug = PLVVodLogLevelError | PLVVodLogLevelWarn | PLVVodLogLevelInfo,
	PLVVodLogLevelAll	= 0xFFFFFFFF,
};
```

由于日志等级使用位运算符定义，因此开发者可以使用 `|`(位运算符：或)进行组合使用。

### 多账户

```objective-c
/// 是否启用多账户，默认 NO。开启后可播放、下载除了配置的账号以外的其他账号的非加密视频。
@property (nonatomic, assign, getter=isMutilAccount) BOOL mutilAccount;
```

开启后，播放器、下载器不会去校验视频是否属于某个账户，也因此，可以播放和下载除了配置的账号以外的其他账号的非加密视频。

否则关闭后，若播放、下载其他账户的视频，则会直接拒绝。

### HTTPDNS

HTTPDNS 是基于 http 协议实现较为准确、安全的 DNS 解析机制，其原理是用 http 协议获取域名解析替代 DNS 解析，然后直接使用 IP 访问资源。HTTPDNS 绕过了运行商的 LocalDNS，避免域名劫持，用户在客户端的域名解析不会遭受域名解析异常的困扰。

__原则上，我们的建议是仅当目标客户端确实出现了域名解析异常或出现域名劫持导致无法播放、下载时，才开启该功能。__

```objective-c
/// 是否启动 HTTPDNS，默认 NO。使用该功能，需开启允许 http 请求。
@property (nonatomic, assign) BOOL enableHttpDNS;
```

点播 SDK 支持 HTTPDNS，该功能默认关闭，开启后，需要在 `info.plist` 配置允许 http 的访问。

```xml
<!-- 允许HTTP连接 -->
<key>NSAppTransportSecurity</key>
<dict>
	<key>NSAllowsArbitraryLoads</key>
	<true/>
</dict>
```

HTTPDNS 功能由内部实现，功能开启后便可使用。关于 HTTPDNS 的几个功能点：

- HTTPDNS 域名解析使用异步域名解析，因此若在第一次访问时，域名解析结果还没到达，会使用原域名的 URL 进行访问，第二次访问当有解析结果缓存后才会进行 IP 替换。
- HTTPDNS 功能进行了持久化缓存，并在由 SDK 内部进行管理，每次网络解析的结果都会更新到本地缓存，在解析结果返回前，优先使用缓存记录。
- 域名解析结果在 `PLVVodLogLevelDebug` 日志等级中输出。

## `PLVVodDownloadManager`

下载器管理类，该类为单例，实现了队列管理，关于下载的全局配置，也是由该类管理。

### 配置下载目录

```objective-c
/// 下载目录
@property (nonatomic, copy) NSString *downloadDir;
```

下载目录默认为 App 沙盒目录下的 `Library/Caches/PolyvVodCache`。用户可修改为自定义的目录。修改下载目录后，之后的离线视频检索只会从新的目录中去查找，因此上一个目录的离线视频将无法索引。

### 使用蜂窝移动网络进行下载

```objective-c
/// 是否允许使用蜂窝移动网络进行下载，默认开启
@property (nonatomic, assign) BOOL allowsCellularAccess;
```

关闭后 NSURLSession 将不允许使用蜂窝移动网络进行下载。

### 后台下载

```objective-c
/// 是否启用后台下载，默认开启
@property (nonatomic, assign) BOOL enableBackgroundDownload;
```

点播 SDK 使用 NSURLSession 实现后台下载，添加下载任务时，点播 SDK 默认创建后台下载任务。关闭该功能后，点播 SDK 添加下载任务时只创建普通下载任务。

要完全实现后台下载，还需要按照 [接入指南](./GetStarted) 正确配置 `AppDelegate`。

### 自动启动

```objective-c
/// 添加任务后是否自动启动，默认 NO
@property (nonatomic, assign) BOOL autoStart;
```

开启该功能后，添加到队列的下载任务会自动启动。否则，需要调用 `-startDownload` 才开始队列下载。
