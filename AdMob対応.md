## AdMob でアプリストアのリンクを追加する

```sh
open https://apps.admob.com/v2/home
```

## `NSUserTrackingUsageDescription` をコピー

```sh
open packages/obento/ios/Runner/Info.plist
open packages/$NEW_PACKAGE/ios/Runner/Info.plist
```

## ビルドして xcstrings の`NSUserTrackingUsageDescription`を修正

```sh

open packages/obento/ios/Runner/InfoPlist.xcstrings
open packages/$NEW_PACKAGE/ios/Runner/InfoPlist.xcstrings
```

## App Store Connect にアプリのプライバシーをアップロードする

```sh
grind upload-app-privacy-details --package=$NEW_PACKAGE
```
