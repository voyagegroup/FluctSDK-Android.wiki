# Google Mobile Ads SDKのカスタムイベントクラスの導入方法

## 実装サンプル

本記事における実装内容のサンプルは、下記リポジトリを参照してください。

- https://github.com/voyagegroup/GMA-Mediation-FluctSDK-Android
- https://github.com/voyagegroup/GMA-Mediation-FluctSDK-Android-DynamicCodeLoading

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
    implementation 'jp.fluct.mediation.gma:gma-mediation:1.5.1'
}
```

## 実装方法

### 動画リワード



<details>
<summary>貴社Google Ad Managerアカウントにて直接設定を行う場合</summary>

貴社アプリ広告枠毎の **グループID** 及び **ユニットID** は弊社担当営業にお問い合わせください。

| 設定項目 | 入力内容 |
|---------|--------|
| クラス名 | `jp.fluct.mediation.gma.FluctMediationRewardedVideoAdAdapter` |
| パラメータ | `グループID,ユニットID` |

</details>

貴社アプリ広告枠毎の **広告ユニットID** (Ad Unit ID) は弊社担当営業にお問い合わせください。  
Google Mobile Ads SDKの動画リワードの実装方法は下記のリンクを参照ください。

なお、`RewardedVideoAd`インスタンス取得時のContextには現在のActivityを設定してください。

#### AdMob

[動画リワード広告  |  Android  |  Google Developers](https://developers.google.com/admob/android/rewarded-video)

#### Google Ad Manager

[Rewarded Video Ads  |  Mobile Ads SDK for Android  |  Google Developers](https://developers.google.com/ad-manager/mobile-ads-sdk/android/rewarded-video)

### 動画インタースティシャル

<details>
<summary>貴社Google Ad Managerアカウントにて直接設定を行う場合</summary>

貴社アプリ広告枠毎の **グループID** 及び **ユニットID** は弊社担当営業にお問い合わせください。

| 設定項目 | 入力内容 |
|---------|--------|
| クラス名 | `jp.fluct.mediation.gma.FluctMediationInterstitialAdAdapter` |
| パラメータ | `グループID,ユニットID` |

</details>

貴社アプリ広告枠毎の **広告ユニットID** (Ad Unit ID) は弊社担当営業にお問い合わせください。  
Google Mobile Ads SDKのインタースティシャル広告の実装方法は下記のリンクを参照ください。

なお、`InterstitialAd`インスタンス生成時のContextには現在のActivityを設定してください。

#### AdMob

[インタースティシャル広告  |  Android  |  Google Developers](https://developers.google.com/admob/android/interstitial)

#### Google Ad Manager

[Interstitial Ads  |  Mobile Ads SDK for Android  |  Google Developers](https://developers.google.com/ad-manager/mobile-ads-sdk/android/interstitial)

### 子供向けアプリの取り扱い

子供向けの配信に関する配慮が必要な場合、各項目を有効にすることで適切な広告配信を行うことができます。  
詳細は [子供向けアプリの取り扱い](子供向けアプリの取り扱い) を参照してください。

#### tagForChildDirectedTreatment

Google Mobile Ads向けに実装されている場合、FluctSDKにも設定されます。

##### 動画リワード

```java
PublisherAdRequest.Builder builder = new PublisherAdRequest.Builder();

builder.tagForChildDirectedTreatment(true);

PublisherAdRequest request = builder.build();
```

##### 動画インタースティシャル


```java
AdRequest.Builder builder = new AdRequest.Builder();

builder.tagForChildDirectedTreatment(true);

AdRequest request = builder.build();
```

#### tag_for_under_age_of_consent

`AdMobAdapter`向けの実装に加え、下記コードを記述してください。

##### 動画リワード

```java
PublisherAdRequest.Builder builder = new PublisherAdRequest.Builder();

Bundle fluctExtras = new Bundle();
fluctExtras.putBoolean("is_under_age_of_consent", true);

builder.addCustomEventExtrasBundle(FluctMediationRewardedVideoAdAdapter.class, fluctExtras);

PublisherAdRequest request = builder.build();
```

##### 動画インタースティシャル

```java
AdRequest.Builder builder = new AdRequest.Builder();

Bundle fluctExtras = new Bundle();
fluctExtras.putBoolean("is_under_age_of_consent", true);

builder.addCustomEventExtrasBundle(FluctMediationInterstitialAdAdapter.class, fluctExtras);

AdRequest request = builder.build();
```

#### max_ad_content_rating

- `for_everyone`
- `less_than_13`
- `less_than_15`

上記いずれかを設定することができます。[子供向けの配信に関する設定](子供向けアプリの取り扱い)が有効な場合、適切な値が自動で設定されます。  
`AdMobAdapter`向けの実装に加え、下記コードを記述してください。

##### 動画リワード

```java
PublisherAdRequest.Builder builder = new PublisherAdRequest.Builder();

Bundle fluctExtras = new Bundle();
fluctExtras.putString("max_ad_content_rating", "for_everyone");

builder.addCustomEventExtrasBundle(FluctMediationRewardedVideoAdAdapter.class, fluctExtras);

PublisherAdRequest request = builder.build();
```

##### 動画インタースティシャル

```java
AdRequest.Builder builder = new AdRequest.Builder();

Bundle fluctExtras = new Bundle();
fluctExtras.putString("max_ad_content_rating", "for_everyone");

builder.addCustomEventExtrasBundle(FluctMediationInterstitialAdAdapter.class, fluctExtras);

AdRequest request = builder.build();
```

### 注意事項

- `FluctMediationRewardedVideoAdAdapter`および`FluctMediationInterstitialAdAdapter`は最新版の`FluctSDK`のみをサポートしています。過去のバージョンを使用している場合は更新を行ってください
- `FluctMediationRewardedVideoAdAdapter`および`FluctMediationInterstitialAdAdapter`は`Google Mobile Ads SDK`の`16.0.0`を対象としています。
