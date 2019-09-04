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