## AdMobのSDKからバナー広告を表示する

### AdMobのメディエーショングループのカスタムイベントでFluctSDKを使用する際の設定する内容
eCPMの値は弊社担当営業より指定された数字を入力ください。GroupIDとUnitIDは弊社担当営業にお問い合わせください。

| 設定項目 | 入力内容 |
|---------|--------|
| クラス名 | `jp.fluct.mediation.gma.FluctMediationBannerAdAdapter` |
| パラメータ | `グループID,ユニットID` |

### 広告の表示

[AdMobのガイド](https://developers.google.com/admob/android/banner)を参照してください。

## 注意事項

- `FluctMediationBannerAdAdapter`は`Google Mobile Ads SDK`の`17.2.0`以上を対象としています。
