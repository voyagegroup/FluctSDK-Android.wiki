# 広告表示用JavaScriptタグを用いた広告実装

fluctの広告タグをWebViewにロードして配信する際におけるターゲティングパラメータの連携方法について說明します。
この方法での広告実装の場合は、FluctSDK-Androidを導入する必要はありません。

## 概要

fluctの管理画面で作成した `fluct広告表示用JavaScriptタグ` （以下 `fluct広告タグ` ）をWebView内の広告を表示したい箇所に配置することによって、JavaScriptを用いた広告の表示を行うことができます。  
この広告配信方法では広告効果を高めるためにターゲティングパラメータをfluct広告タグに付与する実装をしていただく必要があります。

実装のサンプル： [SampleApp](https://github.com/voyagegroup/FluctSDK-Android/tree/master/SampleApp/java/JavaScript)

### fluct広告タグの例

```html
<!--      fluct グループ名「テストサイト（スマホアプリ）_320×50_アプリ_インライン_テストページ」      -->
<script type="text/javascript" src="https://cdn-fluct.sh.adingo.jp/a.js?G=`SOME_GROUP_ID`"></script>
<!--      fluct ユニット名「テストサイト（スマホアプリ）_320×50_アプリ_インライン_テストページ」     -->
<script type="text/javascript">
//<![CDATA[
if(typeof(adingoFluct)!="undefined") adingoFluct.showAd(`SOME_UNIT_ID`);
//]]>
</script>
```

※ `SOME_GROUP_ID` と `SOME_UNIT_ID` は枠毎に設定されるIDです。

### ターゲティングパラメータの種類

`ifa`, `lmt`, `bundle` の3つの値をネイティブのコードを用いて取得する必要があります。

* `ifa`
    * 広告識別子（ `ADID` ）を表す
    * UUIDv4の文字列（例： `201F2EB1-8041-9E39-CD07-FCBBA5A29B41` ）
    * [Documentation - AdvertisingIdClient.Info](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient.Info.html#getId())
* `lmt`
    * `Limit Ad Tracking` を表す
    * ユーザが設定した、追跡型広告（ターゲティング広告）の制限の可否を示す
    * `0` または `1` の数値
        * `0`： 追跡型広告を __許可__
        * `1`： 追跡型広告を __拒否__
    * __注意事項__
        * `lmt` の値が `1` の場合は広告のターゲティングを利用できませんが、広告効果を高めることが出来るため取得した `ifa` 及び `lmt` は付与してください
    * [Documentation - AdvertisingIdClient.Info](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient.Info.html#isLimitAdTrackingEnabled())
* `bundle`
    * `Package Name` の値
    * アプリを一意に特定するためのID
    * 一般的に `com.example.exampleapp` のようにドメインを逆転させたものにアプリのIDを付加した形式の文字列
    * [Documentation - Context](https://developer.android.com/reference/android/content/Context.html#getPackageName())

## 実装

詳細な実装方法は[サンプルアプリ](https://github.com/voyagegroup/FluctSDK-Android/tree/master/SampleApp/java/JavaScript)を参照してください

### build.gradleへの追加

ターゲティングパラメータを取得するために `build.gradle` のdependenciesにGoogle Play Servicesを追加します

```
dependencies {
    ...
    // Google play services
    implementation 'com.google.android.gms:play-services-base:15.0.1'
    implementation 'com.google.android.gms:play-services-ads-identifier:15.0.1'
}
```

### 実装手順

1. 広告タグをWebViewに読み込む実装を追加
1. ターゲティングパラメータをJavaScriptからアクセス可能にする
1. ターゲティングパラメータを取得
1. 広告タグにターゲティングパラメータを格納するスクリプトを追加

#### 1. 広告タグをWebViewに読み込む実装を追加

```java
private void showAd() {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT) {
        WebView.setWebContentsDebuggingEnabled(true); // Debug用
    }
    WebView webview = mWebView.get();
    if (webview == null) {
        return;
    }

    webview.getSettings().setDomStorageEnabled(true);
    webview.getSettings().setJavaScriptEnabled(true);
    // require API level over 17
    webview.addJavascriptInterface(this, "Android");
    webview.loadUrl("file:///android_asset/base.html");
}
```

#### 2. ターゲティングパラメータをJavaScriptからアクセス可能にする

```java
// ADID, Limit Ad Trackingは非同期で取得するのでstaticの変数を定義しておく
public static String adid = "";
public static String limitAdTracking = "";

@JavascriptInterface
public String getAdId() {
    return adid;
}

@JavascriptInterface
public String getLimitAdTracking() {
    return limitAdTracking;
}

@JavascriptInterface
public String getPackage() {
    Context context = mContext.get();
    if (context != null) {
        return context.getPackageName();
    }
    return "";
}
```

#### 3. ターゲティングパラメータを取得

AdvertisingIdClient.Infoの取得はBackground Threadから行うようにしてください（[詳細情報](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient#public-methods)

```java
static class ShowAdAsyncTask extends AsyncTask<Context, Void, AdvertisingIdClient.Info> {
    private final WeakReference<Context> mContext;
    private final WeakReference<WebView> mWebView;

    ShowAdAsyncTask(Context context, WebView webView) {
        mContext = new WeakReference<>(context);
        mWebView = new WeakReference<>(webView);
    }

    @Override
    protected AdvertisingIdClient.Info doInBackground(Context... contexts) {
        AdvertisingIdClient.Info adInfo = null;
        Context context = mContext.get();
        try {
            adInfo = AdvertisingIdClient.getAdvertisingIdInfo(context);
        } catch (GooglePlayServicesNotAvailableException |
                GooglePlayServicesRepairableException | IOException e) {
            e.printStackTrace();
        }

        return adInfo;
    }

    @Override
    protected void onPostExecute(AdvertisingIdClient.Info info) {
        super.onPostExecute(info);

        if (info != null) {
            adid = info.getId();
            limitAdTracking = info.isLimitAdTrackingEnabled()? "1" : "0";
        }

        showAd();
    }
    ...
```

#### 4. 広告タグにターゲティングパラメータを格納するスクリプトを追加

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <script type="text/javascript">
      // ネイティブ側で定義したメソッドをコールして、グローバル変数 fluctAdParam にターゲティングパラメータを格納する
      if (window.fluctAdParam == undefined) {
        window.fluctAdParam = {'ifa' : Android.getAdId(), 'lmt' : Android.getLimitAdTracking(), 'bundle' : Android.getPackage()};
      }
  </script>

<!--      fluct グループ名「JSタグテスト用（スマホアプリ）_320×50_アプリ_インライン_JSタグテスト」      -->
  <script type="text/javascript" src="https://cdn-fluct.sh.adingo.jp/a.js?G=1000000606"></script>
</head>
<body>
<!--      fluct ユニット名「JSタグテスト用（スマホアプリ）_320×50_アプリ_iOS_インライン_JSタグテスト」     -->
  <span style="text-align: center">
    <script type="text/javascript">
        //<![CDATA[
        if(typeof(adingoFluct)!="undefined") adingoFluct.showAd('1000000932');
        //]]>
    </script>
  </span>
  <p>fluct ad sample</p>
  <p>fluct ad sample</p>
  <p>fluct ad sample</p>
</body>
</html>
```

---

## ターゲティングパラメータの確認方法

1. Chromeのinspectから対象の広告(WebView)のhtmlを確認（[詳細情報](https://developers.google.com/web/tools/chrome-devtools/remote-debugging/webviews?hl=ja)
1. ネットワークタブで `sh.adingo.jp` へのリクエストパラメータに `ifa`, `lmt`, `bundle` の値が正しく入っているか確認
