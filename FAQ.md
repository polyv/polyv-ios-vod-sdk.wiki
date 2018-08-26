常见问题

1. demo 中使用私有 api 上架被拒
  
   问题：违反苹果审核条款 2.5.1 中的说明，关键字：`App-Prefs:root=` 

   解决：当前版本（2.4.0）及以下版本 demo 中使用了苹果私有 api，造成 App 审核被拒可修改以下代码（PLVVodPlayerSkin.m）
   ```
   NSURL *settingURL = [NSURL URLWithString:@"App-Prefs:root=Privacy&path=PHOTOS"];
   ```
   更新为
   ```
   NSURL *settingURL = [NSURL URLWithString:UIApplicationOpenSettingsURLString];
   ```

