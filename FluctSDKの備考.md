### サンプルアプリケーションについて

SampleAppフォルダ内のプロジェクトは、SDKが組み込まれた広告表示のサンプルアプリとなっております。

導入の際にあわせてご参考して頂きますようお願い致します。

<div align="center">
<img src="img/banner.png" />
　　　　　　　　
<img src="img/interstitial.png" />
</div>

### 取得情報について

FluctSDKでは下記情報を取得し、アプリ利用者に適切な広告を表示する目的で使用しています。

|   |               取得情報                |  備考 |
|:-:|:--------------------------------------| --------------- |
| 1 | OSのメジャーバージョン       | OS バージョン 4.1 の場合、「4」になります。
| 2 | アプリ Package Id          | 本 SDK を組み込んだ アプリ の パッケージ ID になります。
| 3 | 使用 FluctSDK バージョン | 組み込んだ FluctSDK のバージョン文字列となります。
| 4 | Google 広告追跡制限フラグ    | アプリ Google 設定 の 広告 > 広告のパーソナライズをオプトアウトするになります。
| 5 | Google 広告 ID<br>(Google Advertising ID)   | アプリ Google 設定 の 広告 > 広告 ID になります。

※ Google 広告 ID につきましての技術詳細は、[GooglePlayデベロッパーポリシー](https://play.google.com/intl/ja_ALL/about/monetization-ads/ads/ad-id/)を参照してください。  
※ 取得情報の取り扱いについては、弊社の[プライバシーポリシー](http://corp.fluct.jp/privacy/)を参照してください。
