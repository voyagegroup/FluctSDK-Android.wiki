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
    implementation 'com.applovin:applovin-sdk:9.9.0'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-applovin:6.1.0'
    // endregion

    // region maio
    implementation 'com.maio:android-sdk:1.1.10'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-maio:6.1.0'
    // endregion

    // region nend
    implementation 'net.nend.android:nend-sdk:5.1.1'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-nend:6.1.0'
    // endregion

    // region Unity Ads
    implementation 'com.unity3d.ads:unity-ads:3.3.0'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-unityads:6.1.0'
    // endregion

    // region AdColony
    implementation 'com.adcolony:sdk:4.1.0'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-adcolony:6.1.0'
    // endregion

    // region Tapjoy
    implementation 'com.tapjoy:tapjoy-android-sdk:12.3.4@aar'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-tapjoy:6.1.0'
    // endregion

    // region AdCorsa
    implementation 'com.glossom:glossom-ads-android:2.0.0'
    implementation 'jp.fluct.mediation:rewardedvideo-mediation-adcorsa:6.1.0'
    // endregion
    ⋮
}
```

## 3. マニフェストを編集する

`AndroidManifest.xml`へ追加するメディエーション先ごとに対応した記述を追加してください。

### AdColony

```xml
⋮
<!-- Optional -->
<uses-permission android:name="android.permission.VIBRATE" />
⋮
<!-- Optional: `usesCleartextTraffic` is required to take full advantage for AdColony. -->
<application
    ⋮
    android:usesCleartextTraffic="true">
    ⋮
    <activity
        android:name="com.adcolony.sdk.AdColonyInterstitialActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:hardwareAccelerated="true" />

    <activity
        android:name="com.adcolony.sdk.AdColonyAdViewActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:hardwareAccelerated="true" />
    ...
</application>
```

### Tapjoy

```xml
⋮
<!-- Optional -->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
⋮
<activity
    android:name="com.tapjoy.TJAdUnitActivity"
    android:configChanges="orientation|keyboardHidden|screenSize"
    android:hardwareAccelerated="true"
    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />
<activity
    android:name="com.tapjoy.TJContentActivity"
    android:configChanges="orientation|keyboardHidden|screenSize"
    android:theme="@android:style/Theme.Translucent.NoTitleBar"
    android:hardwareAccelerated="true" />
⋮
```

## 4. FluctSDKのProguard設定を追加する

下記を追加してください。

```
-keep class jp.fluct.mediation.** { *; }

-keep class android.support.** { *; }
-keep interface android.support.** { *; }
-dontwarn android.support.**
```

## 5. メディエーション先のProguard設定を追加する

追加するメディエーション先ごとに対応したProguard設定を追加してください。

### AppLovin

```
-dontwarn com.applovin.**
-keep class com.applovin.** { *; }
```

### nend

```
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**
```

### Unity Ads

```
-keep class com.unity3d.ads.** { *; }

# Keep all classes in Unity Services package
-keep class com.unity3d.services.** {
   *;
}

-dontwarn com.google.ar.core.**
```

### AdColony

```
# For communication with AdColony's WebView
-keepclassmembers class * {
    @android.webkit.JavascriptInterface <methods>;
}

# Keep ADCNative class members unobfuscated
-keepclassmembers class com.adcolony.sdk.ADCNative** {
    *;
}

# For removing warnings due to lack of Multi-Window support
-dontwarn android.app.Activity
```

### Tapjoy

```
-keep class com.tapjoy.** { *; }
-keep class com.moat.** { *; }
-keepattributes JavascriptInterface
-keep class * extends java.util.ListResourceBundle {
protected Object[][] getContents();
}
-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
public static final *** NULL;
}
-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
@com.google.android.gms.common.annotation.KeepName *;
}
-keepnames class * implements android.os.Parcelable {
public static final ** CREATOR;
}
-keep class com.google.android.gms.ads.identifier.** { *; }
-dontwarn com.tapjoy.**
```

## アドネットワーク各社SDKが端末から取得するデータについて

### Tapjoy
アプリにMACアドレスの取得を許可するパーミッションが付与されている場合、Tapjoy SDKは不正防止の観点から端末のMACアドレスを取得します（Tapjoyの[FAQ参照](https://dev.tapjoy.com/faq/what-information-is-sent-to-tapjoy/)）。Tapjoy SDKによる端末のMACアドレス取得を望まない場合は、パーミッションを付与しないかTapjoy SDKをメディエーションに含めないでください。
