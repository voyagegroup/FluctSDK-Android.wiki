## バナーの表示

### 広告表示

[Banner Ads | MoPub Android SDK | MoPub Developers](https://developers.mopub.com/publishers/android/banner/)を参照してください。

### ログ

もしカスタムイベントがしっかり動作した場合、以下のようなログがMoPubから出力されます。

```
12-17 14:37:06.843 28433-28433/jp.fluct.fluctsdk.exmaple.android.mopubadapter I/MoPub: [jp.fluct.mediation.mopub.FluctBannerCustomEvent][loadBanner] Adapter FluctBannerCustomEvent Log - Creating a fluct adView.
12-17 14:37:06.844 28433-28433/jp.fluct.fluctsdk.exmaple.android.mopubadapter I/MoPub: [jp.fluct.mediation.mopub.FluctBannerCustomEvent][loadBanner] Adapter FluctBannerCustomEvent attempting to load ad
12-17 14:37:07.076 28433-28433/jp.fluct.fluctsdk.exmaple.android.mopubadapter I/MoPub: [jp.fluct.mediation.mopub.FluctBannerCustomEvent][onLoaded] Adapter FluctBannerCustomEvent successfully loaded ad
```

上記のログが出ていない場合はNetworkの設定に不備があるので[MoPubのNetworkにfluctを追加する方法](MoPubのNetworkにfluctを追加する方法)を参考に値の確認をお願いします。