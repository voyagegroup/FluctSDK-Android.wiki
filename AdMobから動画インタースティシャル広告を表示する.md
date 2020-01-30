## AdMobから動画インタースティシャル広告を表示する

### AdMobのメディエーショングループのカスタムイベントでFluctSDKを使用する際の設定する内容
eCPMの値は弊社担当営業より指定された数字を入力ください。GroupIDとUnitIDは弊社担当営業にお問い合わせください。

| 設定項目 | 入力内容 |
|---------|--------|
| クラス名 | `jp.fluct.mediation.gma.FluctMediationInterstitialAdAdapter` |
| パラメータ | `グループID,ユニットID` |

### 広告の表示

[AdMobのガイド](https://developers.google.com/admob/android/interstitial)を参照してください。

### 配信オプションの設定とターゲティングについて
FluctSDKの[配信オプションの設定](https://github.com/voyagegroup/FluctSDK-Android/wiki/%E5%8B%95%E7%94%BB%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89%E5%BA%83%E5%91%8A%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%99%E3%82%8B#%E9%85%8D%E4%BF%A1%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A8%AD%E5%AE%9A)の機能と[ターゲティングについて](https://github.com/voyagegroup/FluctSDK-Android/wiki/%E5%8B%95%E7%94%BB%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89%E5%BA%83%E5%91%8A%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%99%E3%82%8B#%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)の機能をGoogle Mobile Ads SDKからご使用できます。

```java
FluctRewardedVideoSettings settings = new FluctRewardedVideoSettings.Builder()
    .appLovinActiveStatus(false) // AppLovinを配信停止
    .unityAdsActiveStatus(false) // UnityAdsを配信停止
    .testMode(true)  // テストモードON
    .debugMode(true) // デバッグモードON
    .build();

FluctAdRequestTargeting targeting = new FluctAdRequestTargeting();
targeting.setGender(FluctAdRequestTargeting.FluctGender.FEMALE);

AdRequest.Builder builder = new AdRequest.Builder();

Bundle fluctExtras = new Bundle();
fluctExtras.putParcelable("settings", settings);
fluctExtras.putParcelable("targeting", targeting);

builder.addCustomEventExtrasBundle(FluctMediationInterstitialAdAdapter.class, fluctExtras);

AdRequest request = builder.build();
```

### 子供向けアプリの取り扱い

子供向けの配信に関する配慮が必要な場合、各項目を有効にすることで適切な広告配信を行うことができます。  
詳細は [子供向けアプリの取り扱い](子供向けアプリの取り扱い) を参照してください。

#### tagForChildDirectedTreatment

Google Mobile Ads (AdMob) 向けに実装されている場合、FluctSDKにも設定されます。

```java
AdRequest.Builder builder = new AdRequest.Builder();

builder.tagForChildDirectedTreatment(true);

AdRequest request = builder.build();
```

#### tag_for_under_age_of_consent

`AdMobAdapter`向けの実装に加え、下記コードを記述してください。

```java
AdRequest.Builder builder = new AdRequest.Builder();

Bundle fluctExtras = new Bundle();
FluctAdRequestTargeting targeting = new FluctAdRequestTargeting();
targeting.setIsUnderAgeOfConsent(true);
fluctExtras.putParcelable("targeting", targeting);

builder.addCustomEventExtrasBundle(FluctMediationInterstitialAdAdapter.class, fluctExtras);

AdRequest request = builder.build();
```

#### max_ad_content_rating
[子供向けの配信に関する設定](子供向けアプリの取り扱い)が有効な場合、適切な値が自動で設定されます。  
`AdMobAdapter`向けの実装に加え、下記コードを記述してください。

```java
AdRequest.Builder builder = new AdRequest.Builder();

Bundle fluctExtras = new Bundle();
fluctExtras.putString("max_ad_content_rating", AdRequest.MAX_AD_CONTENT_RATING_G);

builder.addCustomEventExtrasBundle(FluctMediationInterstitialAdAdapter.class, fluctExtras);

AdRequest request = builder.build();
```

## 注意事項
- `FluctMediationRewardedVideoAdAdapter`および`FluctMediationInterstitialAdAdapter`は`Google Mobile Ads SDK`の`17.2.0`を対象としています。
