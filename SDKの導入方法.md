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
    implementation 'jp.fluct:FluctSDK:5.8.0'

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

## メディアID
広告を表示する際には、弊社システムで 貴社アプリ広告枠 を識別するため発行される **メディア ID** が必要となります。貴社アプリ広告枠毎の **メディア ID** は弊社担当営業にお問い合わせください。  
公開前に実際の広告を表示する必要がある場合も、表示された広告をタップしないでください。  

アプリの開発時およびテスト時には、必ず下記の **テスト用 メディア ID** を使用してください。  
バナー広告用のメディアID : **0000005617**  
インタースティシャル広告用のメディアID : **0000000108**

### メディアID の設定方法

下記の方法でメディアIDを設定することができます。
- **広告クラスに記述**
  バナー広告実装・インタースティシャル広告実装にあるサンプルコードをご参照ください。
- **レイアウトXMLに記述**
  バナー広告実装にあるサンプルコードをご参照ください。
- **AndroidManifest.xmlのメタ情報に記述**
  下記の「AndroidManifest.xml で定義する方法」をご参照ください。

使用優先順としては コンストラクタ引数 > レイアウト定義 > meta-data 定義 となります。

#### AndroidManifest.xml で定義する方法
こちらは任意の実装となります。

```xml
<application
    ...
    <meta-data android:name="FLUCT_MEDIA_ID" android:value="メディアID"/>
```

## グループID / ユニットID

ネイティブ広告及び動画リワード広告を表示する際には、弊社システムで貴社アプリ広告枠を識別するため発行される **グループ ID** 及び **ユニットID** が必要となります。<br>
貴社アプリ広告枠毎の **グループ ID** 及び **ユニットID** は弊社担当営業にお問い合わせください。<br>

---
## LICENSE
Copyright fluct, Inc. All rights reserved.
