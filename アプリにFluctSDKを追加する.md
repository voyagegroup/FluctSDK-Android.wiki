## 1. リポジトリを追加する

FluctSDKのMavenリポジトリURLと、Google Maven Repositoryを追加してください。

```groovy
repositories {
    google()

    ⋮

    maven { url 'https://voyagegroup.github.io/FluctSDK-Android/m2/repository' }
}
```

<details>
<summary>バージョン5.7.0以下をお使いの場合</summary>

v5.7.0以下の場合、下記のMavenリポジトリを指定してください。

```groovy
repositories {
    maven { url 'https://raw.github.com/voyagegroup/FluctSDK-Android/master/m2/repository/' }
}
```

</details>

## 2. 依存関係を追加する

アプリにFluctSDKとGoogle Play Servicesを追加してください。

```groovy
dependencies {
    ⋮
    implementation 'jp.fluct:FluctSDK:7.2.3'
    implementation 'com.google.android.gms:play-services-base:16.0.1'
    implementation 'com.google.android.gms:play-services-ads-identifier:16.0.0'
    ⋮
}
```

## 3. パーミッションを追加する

AndroidManifest.xmlに下記パーミッションを追加してください。

```xml
<manifest ...>
    ⋮
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    ⋮
</manifest>
```

アプリがAPI 19未満をサポートする場合、上記に加え下記を記述してください。

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18"/>
```
