## 概要

本手順書はAdMobメディエーションにおいて、AdMobカスタムイベントを利用してFluctの広告を表示するためのものとなります。  
AdMobカスタムイベントの導入ガイドと合わせてご参照ください。

[AdMob カスタムイベント導入ガイド](https://developers.google.com/mobile-ads-sdk/docs/admob/android/custom-events?hl=ja)

※本実装では広告クリック数はAdMob管理画面には反映されません  
(インプレッション数は連携されます)


## 前提条件

- FluctSDKがアプリに導入済みであること

FluctSDKの導入ができていない場合は、[SDKの導入方法](https://github.com/voyagegroup/FluctSDK-Android/wiki/SDK%E3%81%AE%E5%B0%8E%E5%85%A5%E6%96%B9%E6%B3%95)の下記手順を行ってください。

* app/build.gradle への追加
* app/src/main/AndroidManifest.xml へ追加

## 導入手順

### ステップ 1：アプリへ FluctSDKAdMobAdapter.jar を追加する

1. プロジェクト内の app/libs に FluctSDKAdMobAdapter.jar を追加する
  <div align="center">
  <img src="img/folder_mediation.png" />
  </div>

2. app/build.gradle に jarファイル 読み込み処理を追加する

```xml
dependencies {
    // libs内のjarファイルを読み込む
    compile fileTree(dir: 'libs', include: ['*.jar'])

    ...    
}
```


### ステップ 2：AdMobのカスタムイベントを作成する

AdMob管理画面にてカスタムイベントを作成し、下記項目を設定してください。

- ClassName : カスタムイベント実装クラス名を設定
  - バナー：jp.fluct.customevent.FluctCustomEventBanner
  - インタースティシャル：jp.fluct.customevent.FluctCustomEventInterstitial  
- Label : AdMob管理画面上のレポートに表示される名称。任意の名称を設定
- Parameter : メディアIDを設定（メディアIDは弊社営業担当までお問い合わせください）

有効CPMの値を配信したい比率に合わせて設定してください。


## ステップ 3：広告の表示確認をする

AdMobの仕様に沿って広告表示処理を行ってください。  
ステップ2で設定した有効CPMの値に応じた比率で、Fluctの広告が表示されるようになります。

- [バナー広告](https://developers.google.com/mobile-ads-sdk/docs/admob/android/quick-start?hl=ja#modify_the_manifest_file)
- [インタースティシャル広告](https://developers.google.com/mobile-ads-sdk/docs/admob/android/interstitial?hl=ja)
