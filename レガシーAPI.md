### :boom: 本APIの新規枠発行は停止しています。バナー/インステ広告の利用については弊社サポートにお問い合わせ下さい。

## レガシーバナーAPI

### バナー広告表示

特定サイズでの広告表示となります。

#### レイアウトXMLでの実装方法

配置するレイアウトに FluctAdBanner を追加します。

```xml
<jp.fluct.fluctsdk.FluctAdBanner
        xmlns:app="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:fluctMediaId="メディアID" />
```

ここで メディアID を指定する実装が、推奨実装方法となります。  
固定値で指定する場合、最低でも 幅 320dp、 高さ 50dp の表示領域は確保するようにしてください。

#### コードでの実装方法

Activity, Fragment などの適切な場所に、処理を記述します。  
AndroidManifest.xml に定義してあるメディア ID を使用して FluctView を作成する場合は、以下のようになります。

```java
RelativeLayout layout = (RelativeLayout)inflater.inflate(R.layout.fragment_activity, container, false);

// FluctAdBanner を作成
FluctAdBanner fluctAdBanner = new FluctAdBanner(getContext());
FluctAdBanner.Settings settings = fluctAdBanner.getViewSettings();
settings.setMediaId("メディアID");

// レイアウトパラメータ を作成
RelativeLayout.LayoutParams params = new RelativeLayout.LayoutParams(
                                              ViewGroup.LayoutParams.MATCH_PARENT,
                                              ViewGroup.LayoutParams.WRAP_CONTENT);
params.addRule(RelativeLayout.ALIGN_PARENT_TOP);

// レイアウトに追加
layout.addView(fluctAdBanner, params);
```
※1 貴社アプリ広告枠用のメディアIDに置き換えてください。  
※2 高さは自動的に調整されますので、 height の値は ViewGroup.LayoutParams.WRAP_CONTENT を指定してください。 固定値で指定する場合、最低でも 幅 320dp、 高さ 50dp の表示領域は確保するようにしてください。

### コールバック関数の実装

バナー広告の各状態のコールバックを受け取ることが可能です。(任意）
`FluctAdBanner.ErrorType.NoAd` の取得には、広告設定が別途必要になります。  
ご希望の場合は、担当者までお問い合わせください。


```java
FluctAdBanner fluctAdBanner = (FluctAdBanner) findViewById(R.id.banner);
fluctAdBanner.setCallbacks(new FluctAdBanner.Callbacks() {
    @Override
    public void onDisplayDone() {
        // TODO: 表示された
    }

    @Override
    public void onTapped() {
        // TODO: タップされた
    }

    @Override
    public void onError(FluctAdBanner.Error error) {
        switch (error.getType()){
            case InvalidRequest:
                // TODO: メディアIDが無効
                break;
            case InternalError:
                // TODO: 内部的な問題が発生した
                break;
            case NetworkError:
                // TODO: ネットワーク接続に問題が発生した
                break;
            case NoAd:
                // TODO: 表示する広告がない
                // NoAd取得には、広告設定が別途必要になります。担当者までお問い合わせください。
                break;
        }
    }
});
```

#### 拡大表示方法

バナーの表示方法について設定することができます。（任意）
UseExpanding の設定を変更することでバナーの拡大表示のON/OFFを切り替えることができます。  
デフォルトでは、拡大表示ONです。

コードでの指定
```java
FluctAdBanner fluctAdBanner = new FluctAdBanner(getContext());
FluctAdBanner.Settings settings = fluctAdBanner.getViewSettings();
settings.setUseExpanding(false);　// 拡大表示をさせない
```

XMLでの指定
```xml
<jp.fluct.fluctsdk.FluctAdBanner
      xmlns:app="http://schemas.android.com/apk/res-auto"
      android:layout_width="match_parent"
      android:layout_height="wrap_content"
      app:fluctMediaId="0000005617"

      <!-- 拡大表示をさせない -->
      app:fluctUseExpanding="false" />
```

#### サイズタイプの変更

サイズタイプを変更するための設定になります。
担当者から依頼があった場合のみ、下記のように設定をお願いいたします。

コードでの指定
```java
FluctAdBanner fluctAdBanner = new FluctAdBanner(getContext());
FluctAdBanner.Settings settings = fluctAdBanner.getViewSettings();

// サイズタイプを指定する
settings.setSizeType(sizeType);

// サイズタイプがFreeFormの場合に設定お願いします
settings.setCustomDPWidth(adWidth);
settings.setCustomDPHeight(adHeight);
```

XMLでの指定
```xml
<jp.fluct.fluctsdk.FluctAdBanner
      xmlns:app="http://schemas.android.com/apk/res-auto"
      android:layout_width="match_parent"
      android:layout_height="wrap_content"
      app:fluctMediaId="0000005617"

      <!-- サイズタイプを指定する -->
      app:fluctSizeType="banner"

      <!-- フリーフォームの場合に適用されます -->
      app:fluctCustomWidth="320dp"
      app:fluctCustomHeight="50dp" />
```

#### FluctSDK v4.1.0 未満を使用している場合

※ FluctViewクラスは非推奨のため、FluctSDKを最新バージョンに更新して、  
上記の実装方法を参考にFluctAdBannerクラスをご利用ください。

## レガシーインタースティシャルAPI

### インタースティシャル広告

_本インタースティシャル広告用APIの新規枠発行は停止しています。インタースティシャル広告の利用については弊社サポートにお問い合わせ下さい。_

インタースティシャル広告を表示します。  
インタースティシャル広告は、コードにてのみ実装をする事ができます。  
広告表示は、固定のdp値にて表示されます。  
表示後、Backボタン、広告のクローズボタン、画面の回転にて表示が閉じられます。

#### 実装方法

インタースティシャル広告 を使用する場合、以下の Activity 設定を追加します。
```xml
<!-- Required Activity definition for using FluctInterstitial -->
<activity
        android:name="jp.fluct.fluctsdk.FluctInterstitialActivity"
        android:configChanges="orientation|keyboardHidden|screenSize"
        android:theme="@android:style/Theme.Translucent.NoTitleBar"
        android:launchMode="singleTask">
</activity>
```

表示する Activity / Fragment で FluctInterstitial を使用します。

FluctInterstitialクラスを初期化

```java
FluctInterstitial mInterstitial;

...

mInterstitial = new FluctInterstitial(this, "メディアID");
```

インタースティシャル広告を表示

```java
// 通常起動
mInterstitial.showInterstitialAd();

// 引数にカラーコードを渡すことで、広告の背景色を変更することができます
// ※ 透過は非対応です
mInterstitial.showInterstitialAd(0xFF0000);
```
インタースティシャル広告を閉じる

```java
mInterstitial.dismissInterstitialAd();
```

FluctInterstitial を破棄状態/終了化

```java
mInterstitial.destroy();
mInterstitial = null;
```

#### コールバック関数の実装

バナー広告の各状態のコールバックを受け取ることが可能です。(任意）

```java
mInterstitial = new FluctInterstitial(this, "メディアID");
mInterstitial.setCallback(new FluctInterstitial.Callback() {
    @Override
    public void onDisplayDone(boolean displayed) {
        if (!displayed) {
            // TODO: 表示率に基づき表示されなかった
        } else {
            // TODO: 表示された
        }
    }

    @Override
    public void onTap() {
        // TODO: タップされた
    }

    @Override
    public void onClose() {
        // TODO: 閉じられた
    }

    @Override
    public void onError(FluctInterstitial.FluctInterstitialError fluctInterstitialError) {
        if (FluctInterstitial.ErrorType.InternalError == fluctInterstitialError.getType()) {
            // TODO: 内部的な問題が発生
        } else if (FluctInterstitial.ErrorType.InvalidRequest == fluctInterstitialError.getType()) {
            // TODO: メディアIDが無効です
        } else if (FluctInterstitial.ErrorType.NetworkError == fluctInterstitialError.getType()) {
            // TODO: ネットワーク接続に問題が発生
        }
    }
});
```
※ 貴社アプリ広告枠用のメディアIDに置き換えてください。

### メディアID

広告を表示する際には、弊社システムで 貴社アプリ広告枠 を識別するため発行される **メディア ID** が必要となります。貴社アプリ広告枠毎の **メディア ID** は弊社担当営業にお問い合わせください。
公開前に実際の広告を表示する必要がある場合も、表示された広告をタップしないでください。

アプリの開発時およびテスト時には、必ず下記の **テスト用 メディア ID** を使用してください。
バナー広告用のメディアID : **0000005617**
インタースティシャル広告用のメディアID : **0000000108**

#### メディアID の設定方法

下記の方法でメディアIDを設定することができます。
- **広告クラスに記述**
  バナー広告実装・インタースティシャル広告実装にあるサンプルコードをご参照ください。
- **レイアウトXMLに記述**
  バナー広告実装にあるサンプルコードをご参照ください。
- **AndroidManifest.xmlのメタ情報に記述**
  下記の「AndroidManifest.xml で定義する方法」をご参照ください。

使用優先順としては コンストラクタ引数 > レイアウト定義 > meta-data 定義 となります。

##### AndroidManifest.xml で定義する方法
こちらは任意の実装となります。

```xml
<application
    ...
    <meta-data android:name="FLUCT_MEDIA_ID" android:value="メディアID"/>
```

---
### LICENSE
Copyright fluct, Inc. All rights reserved.
