Magic Podを利用するには、あらかじめ以下のものをPCにインストールしておく必要があります。

なお、PCは現在Macにのみ対応しています。Windowsは未対応です。

## iOSアプリをテストする場合

現状、セットアップが簡単な「iOSシミュレータ」での利用を推奨しております。<sup>[注1](#注意点)</sup>

### Xcode

iOSアプリなどを開発するためのツールです。[こちらの記事](http://pc-karuma.net/mac-app-xcode-install/)を参考に、最新版をインストールします。
<sup>[注2](#注意点)</sup>

![Xcode起動画面](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/XCodeWelcome.png)

図のような画面が表示できれば、インストールは完了です。

### Xcodeコマンドラインツール

Xcodeに付随する様々なコマンドラインツールです。

Xcodeをインストール後、MacのLaunchpadからターミナルを開き、`xcode-select --install`というコマンドを実行するとインストールできます。(図1)

![Xcodeコマンドラインツールのインストール](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/XcodeCommandLineTool.png)

図1 Xcodeコマンドラインツールのインストール

### テストしたいアプリのappファイル

iOSネイティブアプリがテスト可能です(ハイブリッドアプリについては動作未検証です)。

テストの際には、アプリの実体である「appファイル」が必要です<sup>[注3](#注意点)</sup>。以下の手順でアプリのソースコードから生成・取得してください。

1. Xcodeでアプリのプロジェクトを開きます。
1. ビルド対象を適当なiOSシミュレータに変更します。(図2の **[1]** )
1. ビルドを行います。(図2の **[2]** )
1. ビルドが成功すると、Productsフォルダの下にappファイルが生成されています。(図2の **[3]** )
1. ファイルを右クリックして「Show in Finder」を選択すると、appファイルのある場所を開くことができます。(図2の **[4]** )

![appファイルの生成・取得](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/GenerateApp.png)

図2 appファイルの生成・取得

## Androidアプリをテストする場合

現状、セットアップが簡単な「Android実端末」での利用を推奨しております。<sup>[注4](#注意点)</sup>

### Java8

MacのLaunchpadからターミナルを開いて`java -version`を実行し(図3)、`java version "1.8.***"`という表記が確認できればOKです。

Macであれば最初からJava8がインストールされているはずですが、もしインストールされていない場合は、[こちらの記事](http://eng-entrance.com/java-install-jdk-mac)に従って最新版のJava(JDK)をインストールしてください。

![Javaのインストールチェック](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/JavaInstallCheck.png)

図3 Javaのインストールチェック

### Android SDK一式(tools, platform-tools, build-tools, API)

Androidの開発キットです。Android SDKをインストールするには、Android Studioを利用する方法が簡単です。

まず、[ダウンロードサイト](https://developer.android.com/studio/index.html)からAndroid Studioをダウンロードし、インストールを行います。インストールが完了後、Android Studioを起動すると図4の画面になるので「Standard」の構成を選びます。

![Android SDKのインストール(「Standard」を選択)](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/AndroidSDK1.png)

図4 Android SDKのインストール(「Standard」を選択)

<br><br>

続いて、図5の標準の構成でAndroid SDKのインストールを行います。

![Android SDKのインストール(インストール構成)](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/AndroidSDK2.png)

図5 Android SDKのインストール(インストール構成)

<br><br>

インストールが完了し、図6の画面が表示されたらAndroid SDKのインストールは成功です。

![Android SDKのインストール(完了画面)](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/AndroidSDK3.png)

図6 Android SDKのインストール(完了画面)

### Android端末

Android端末を用意し、開発者向けの設定をONにする必要があります。

まず、Android端末の「設定」アプリ(図7)から「端末情報」を選択し、「ビルド番号」(図8)を7回連続でタップします。

![「設定」アプリ](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/SettingApp.png)

図7 「設定」アプリ

![「端末情報」の「ビルド番号」](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/buildNumber.png)

図8 「端末情報」の「ビルド番号」

<br><br>

すると「設定」の一覧に「開発者向けオプション」(図9)が表示されるので、移動します。移動先で、「開発者向けオプション」「スリープモードにしない」「USBデバッグ」の3つの設定をONにしておいてください。

難しい場合は、[こちら](http://www.atmarkit.co.jp/ait/articles/1602/19/news044.html)の記事が参考になります。

![「設定」の「開発者向けオプション」](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/DevOpt.png)

図9 「設定」の「開発者向けオプション」

### USBケーブル

Android端末とPCのUSB端子をつなぐケーブルです。[こちらの画像](https://www.google.co.jp/search?q=Android+USB%E3%82%B1%E3%83%BC%E3%83%96%E3%83%AB&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjrzf_HlZ7TAhVFS7wKHepzD244ChD8BQgGKAE&biw=1168&bih=662)にあるような形のものです。テスト実行時には、このケーブルを使ってPCから端末を操作します。

### テストしたいアプリ

Androidネイティブアプリまたはハイブリッドアプリがテスト可能です。

テスト対象の端末にあらかじめインストールしておくか、アプリの実体である「apkファイル」をご用意ください。

## 注意点

- [注1](#iosアプリをテストする場合): 実機で利用したいというリクエストがあれば、手順を追記いたします。
- [注2](#xcode): テスト対象アプリのバージョンがiOS9.3よりも古い場合、最新版ではなく対応する古いバージョンのXcodeをインストールする必要があります。
- [注3](#テストしたいアプリのappファイル): Magic PodのテストはPC上で行われるので、appファイルがサーバにアップロードされることはありません。
- [注4](#androidアプリをテストする場合): エミュレータで利用したいというリクエストがあれば、手順を追記いたします。
