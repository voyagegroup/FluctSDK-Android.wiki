## app/build.gradle への追加

FluctSDK の maven リポジトリ url と dependencies に FluctSDK と Google Play Services (base) を追加します。
```gradle
repositories {
    // FluctSDK maven repository
    maven {
        url 'https://voyagegroup.github.io/FluctSDK-Android/m2/repository'
    }
}

dependencies {
    ...
    // FluctSDK
    implementation 'jp.fluct:FluctSDK:5.10.0'

    // Google play services
    implementation 'com.google.android.gms:play-services-base:16.0.1'
    implementation 'com.google.android.gms:play-services-ads-identifier:16.0.0'
}
```

<details>
<summary>バージョン5.7.0以下をお使いの場合</summary>

v5.7.0以下の場合、下記のMavenリポジトリを指定してください。

```groovy
repositories {
    // FluctSDK maven repository
    maven {
        url 'https://raw.github.com/voyagegroup/FluctSDK-Android/master/m2/repository/'
    }
}
```

</details>

## app/src/main/AndroidManifest.xml へ追加
FluctSDK を使用する上で必要な uses-permission を追加します。

```xml
<manifest
    ...
    <!-- FluctSDK using permission -->
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
```

---
## LICENSE
Copyright fluct, Inc. All rights reserved.
