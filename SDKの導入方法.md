## app/build.gradle への追加

FluctSDK の maven リポジトリ url と dependencies に FluctSDK と Google Play Services (base) を追加します。
```gradle
repositories {
    // FluctSDK maven repository
    maven {
        url 'https://raw.github.com/voyagegroup/FluctSDK-Android/master/m2/repository/'
    }
}

dependencies {
    ...
    // FluctSDK
    compile 'jp.fluct:FluctSDK:+'
    // Google play services - base
    compile 'com.google.android.gms:play-services-base:+'
    ...
}
```
上記の記述ですと最新バージョンを使用するようになっていますが、バージョン番号を固定指定(例:4.0.0)にしてもらうと、問題発生時にサポートしやすくなります。

## app/src/main/AndroidManifest.xml へ追加
FluctSDK を使用する上で必要な uses-permission と Google play services version を追加します。
```xml
<manifest
    ...
    <!-- FluctSDK using permission -->
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

    <application
        ...
        <!-- Required Google play services definition for using FluctSDK -->
        <meta-data android:name="com.google.android.gms.version"
                   android:value="@integer/google_play_services_version"/>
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

---
## LICENSE
Copyright fluct, Inc. All rights reserved.
