flutter 打包ios时 先执行如下命令
再按ios 打包方式打包
``` sh
xcodebuild archive -workspace ./ios/Runner.xcworkspace \
    -scheme Runner \
    -destination generic/platform=iOS \
    -configuration Release \
    -archivePath ./ios/Runner.xcarchive

xcodebuild -exportArchive \
    -archivePath ./ios/Runner.xcarchive \
    -exportPath ./ \
    -exportOptionsPlist ./ios/ExportOption_Prd.plist
```

## panache_web 新项目开始前先使用它设计一下主题是一个不错的选择
https://rxlabz.github.io/panache_web/#/editor
