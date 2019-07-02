# Google Mobile Ads SDKのカスタムイベントクラスの導入方法

## FluctSDKのインストール

[SDKの導入方法](SDKの導入方法)を参照してください

## 動画リワード広告の導入

[動画リワード広告の導入方法](動画リワード広告の導入方法)を参照してください。  
動画リワード広告と動画インタースティシャル広告どちらの場合も必要です。

## Google Mobile Ads SDKのインストール

### AdMob

[スタートガイド  |  Android  |  Google Developers](https://developers.google.com/admob/android/quick-start)を参照してください

### Google Ad Manager

[Get Started  |  Mobile Ads SDK for Android  |  Google Developer](https://developers.google.com/ad-manager/mobile-ads-sdk/android/quick-start)を参照してください

## アダプターのインストール

`build.gradle`へ依存関係を追加してください

```groovy
dependencies {
    implementation 'jp.fluct.mediation.gma:gma-mediation:1.1.0'
}
```

## 実装方法



### 動画リワード

貴社アプリ広告枠毎の **グループID** 及び **ユニットID** は弊社担当営業にお問い合わせください。

| 設定項目 | 入力内容 |
|---------|--------|
| クラス名 | `jp.fluct.mediation.gma.FluctMediationRewardedVideoAdAdapter` |
| パラメータ | `グループID,ユニットID` |

Google Mobile Ads SDKの動画リワードの実装方法は下記のリンクを参照ください。

#### AdMob

[動画リワード広告  |  Android  |  Google Developers](https://developers.google.com/admob/android/rewarded-video)

#### Google Ad Manager

[Rewarded Video Ads  |  Mobile Ads SDK for Android  |  Google Developers](https://developers.google.com/ad-manager/mobile-ads-sdk/android/rewarded-video)

### 動画インタースティシャル

貴社アプリ広告枠毎の **グループID** 及び **ユニットID** は弊社担当営業にお問い合わせください。

| 設定項目 | 入力内容 |
|---------|--------|
| クラス名 | `jp.fluct.mediation.gma.FluctMediationInterstitialAdAdapter` |
| パラメータ | `グループID,ユニットID` |

Google Mobile Ads SDKのインタースティシャル広告の実装方法は下記のリンクを参照ください。

#### AdMob

[インタースティシャル広告  |  Android  |  Google Developers](https://developers.google.com/admob/android/interstitial)

#### Google Ad Manager

[Interstitial Ads  |  Mobile Ads SDK for Android  |  Google Developers](https://developers.google.com/ad-manager/mobile-ads-sdk/android/interstitial)

### 注意事項

- `FluctMediationRewardedVideoAdAdapter`および`FluctMediationInterstitialAdAdapter`は最新版の`FluctSDK`のみをサポートしています。過去のバージョンを使用している場合は更新を行ってください
- `FluctMediationRewardedVideoAdAdapter`および`FluctMediationInterstitialAdAdapter`は`Google Mobile Ads SDK`の`16.0.0`を対象としています。
