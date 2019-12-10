
## FluctSDKのインストール

[SDKの導入方法](SDKの導入方法)を参照してください

## 動画リワード広告の導入

[動画リワード広告の導入方法](動画リワード広告の導入方法)を参照してください。  

## MoPub SDKを追加する

[Get Started with the MoPub SDK for Android | MoPub Android SDK | MoPub Developers](https://developers.mopub.com/publishers/android/get-started/)を参照してください。

## アダプターのインストール

```groovy
dependencies {
    implementation 'jp.fluct.mediation.mopub:mopub-adapter:1.0.0'
}
```

## 実装方法

先んじてNetworkの設定が必要になります。
[MoPubのNetworkにfluctを追加する方法](MoPubのNetworkにfluctを追加する方法)を参照してください。

### 広告表示

[Rewarded Video Ads | MoPub Android SDK | MoPub Developers](https://developers.mopub.com/publishers/android/rewarded-video/)を参照してください。

### 子供向けアプリの取り扱い

子供向けの配信に関する配慮が必要な場合、各項目を有効にすることで適切な広告配信を行うことができます。
詳細は [子供向けアプリの取り扱い](子供向けアプリの取り扱い) を参照してください。

#### tagForChildDirectedTreatment

```java
FluctMediationSettings mediationSettings = new FluctMediationSettings();
mediationSettings.isChildDirectedTreatmentRequired = true;
MoPubRewardedVideos.loadRewardedVideo("ad_unit_id", mediationSettings);
```

#### tag_for_under_age_of_consent 

```java
FluctMediationSettings mediationSettings = new FluctMediationSettings();
mediationSettings.isUnderAgeOfConsent = true;
MoPubRewardedVideos.loadRewardedVideo("ad_unit_id", mediationSettings);
```

#### max_ad_content_raiging

[子供向けの配信に関する設定](子供向けアプリの取り扱い)が有効な場合、適切な値が自動で設定されます。  

```java
FluctMediationSettings mediationSettings = new FluctMediationSettings();
mediationSettings.maxAdContentRating = MaxAdContentRating.FOR_EVERYONE;
MoPubRewardedVideos.loadRewardedVideo("ad_unit_id", mediationSettings);
```

### ログ

もしカスタムイベントがしっかり動作した場合、以下のようなログがMoPubから出力されます。

```
I/MoPub: [com.mopub.mobileads.MoPubRewardedVideoManager][onAdSuccess] SDK Log - Loading custom event with class name jp.fluct.mediation.mopub.FluctRewardedVideoCustomEvent
I/MoPub: [jp.fluct.mediation.mopub.FluctRewardedVideoCustomEvent][loadWithSdkInitialized] Adapter FluctRewardedVideoCustomEvent Log - Creating a Fluct Rewarded Video Instance.
I/MoPub: [jp.fluct.mediation.mopub.FluctRewardedVideoCustomEvent][loadWithSdkInitialized] Adapter FluctRewardedVideoCustomEvent attempting to load ad
I/MoPub: [jp.fluct.mediation.mopub.FluctRewardedVideoCustomEvent][onLoaded] Adapter FluctRewardedVideoCustomEvent successfully loaded ad
I/MoPub: [jp.fluct.mediation.mopub.FluctRewardedVideoCustomEvent][showVideo] Adapter FluctRewardedVideoCustomEvent attempting to show ad
I/MoPub: [jp.fluct.mediation.mopub.FluctRewardedVideoCustomEvent][onOpened] Adapter FluctRewardedVideoCustomEvent successfully showed ad
I/MoPub: [jp.fluct.mediation.mopub.FluctRewardedVideoCustomEvent][onOpened] Adapter FluctRewardedVideoCustomEvent did appear
I/MoPub: [jp.fluct.mediation.mopub.FluctRewardedVideoCustomEvent][onShouldReward] Adapter FluctRewardedVideoCustomEvent should reward user with 0 
I/MoPub: [jp.fluct.mediation.mopub.FluctRewardedVideoCustomEvent][onClosed] Adapter FluctRewardedVideoCustomEvent did disappear
```

上記のログが出ていない場合はNetworkの設定に不備があるので[MoPubのNetworkにfluctを追加する方法](MoPubのNetworkにfluctを追加する方法)を参考に値の確認をお願いします。
