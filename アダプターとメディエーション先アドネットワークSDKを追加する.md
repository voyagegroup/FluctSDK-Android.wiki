## 1. リポジトリを追加する

追加するメディエーション先ごとに対応したMavenリポジトリを追加してください。

```groovy
repositories {
    ⋮
    // AppLovin, Unity Ads
    jcenter()
    ⋮
    // maio
    maven { url 'https://imobile-maio.github.io/maven' }
    ⋮
    // nend
    maven { url 'http://fan-adn.github.io/nendSDK-Android-lib/library' }
    ⋮
    // AdColony
    maven { url 'https://adcolony.bintray.com/AdColony' }
    ⋮
    // Tapjoy
    maven { url 'https://tapjoy.bintray.com/maven' }
    ⋮
    // AdCorsa
    maven { url 'https://github.com/glossom-dev/GlossomAds-Android/raw/master' }
    ⋮
}
```

## 2. 依存関係を追加する

追加するメディエーション先のSDKおよびFluctSDKのメディエーションアダプターを追加してください。

```groovy
dependencies {
    ⋮
    // region AppLovin
    implementation 'com.applovin:applovin-sdk:9.11.6'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-applovin:7.3.2'
    // endregion

    // region maio
    implementation 'com.maio:android-sdk:1.1.10'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-maio:7.3.2'
    // endregion

    // region nend
    implementation 'net.nend.android:nend-sdk:5.1.1'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-nend:7.3.2'
    // endregion

    // region Unity Ads
    implementation 'com.unity3d.ads:unity-ads:3.3.0'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-unityads:7.3.2'
    // endregion

    // region AdColony
    implementation 'com.adcolony:sdk:4.1.0'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-adcolony:7.3.2'
    // endregion

    // region Tapjoy
    implementation 'com.tapjoy:tapjoy-android-sdk:12.4.2@aar'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-tapjoy:7.3.2'
    // endregion

    // region AdCorsa
    implementation 'com.glossom:glossom-ads-android:2.0.0'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-adcorsa:7.3.2'
    // endregion
    ⋮
}
```

## 3. マニフェストを編集する

必要に応じ、`AndroidManifest.xml`へ追加するメディエーション先ごとに対応した記述を追加してください。

### AdColony

```xml
⋮
<!-- Optional -->
<uses-permission android:name="android.permission.VIBRATE" />
⋮
```

### Tapjoy

```xml
⋮
<!-- Optional -->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
⋮
```

## Proguard設定について

v6.2.0以降、SDK導入時のProguard設定追加は不要になりました。

## アドネットワーク各社SDKが端末から取得するデータについて

### Tapjoy
アプリにMACアドレスの取得を許可するパーミッションが付与されている場合、Tapjoy SDKは不正防止の観点から端末のMACアドレスを取得します（Tapjoyの[FAQ参照](https://dev.tapjoy.com/faq/what-information-is-sent-to-tapjoy/)）。Tapjoy SDKによる端末のMACアドレス取得を望まない場合は、パーミッションを付与しないかTapjoy SDKをメディエーションに含めないでください。
