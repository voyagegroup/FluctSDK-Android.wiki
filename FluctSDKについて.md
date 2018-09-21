## 概要

### 動作開発環境
* 開発環境
  * Android Studio 1.0 以降
* 対象OS
  * Android レベル 16 (Jelly Bean) 以降

### パッケージ内容
```
├── m2/repository/jp/fluct/FluctSDK（FluctSDK本体）
├── LICENSE （SDKのライセンス）
├── README.md （SDKの更新情報）
└── SampleApp (FluctSDKサンプルアプリ)
    ├── java  (java言語のプロジェクト)
    └── kotlin (Kotlin言語のプロジェクト)
```

### バナー広告について

Webで一般的なバナー型の広告を表示します。
標準サイズは 320 x 50 (dp)です。
<div align="center">
<img src="img/banner.png" />
</div>


### バナー広告の拡大機能について
バナー広告をレイアウトのサイズに合わせて拡大します。

#### ポートレート
<div align="center">
<img src="img/smart-banner-portrait.png" />
</div>

#### ランドスケープ
<div align="center">
<img src="img/smart-banner-landscape.png" />
</div>

### インタースティシャル広告について

アプリケーションの画面全体を覆うように表示する広告です。
<div align="center">
<img src="img/interstitial.png" />
</div>

### ネイティブ広告について

ネイティブ広告ではアプリのコンテンツに馴染んだ広告を表示します。

### 動画リワード広告について

アプリ内で使用可能なアイテムやポイントをユーザーに付与する代わりに、約15〜30秒の動画広告を表示します。
