テストができたら毎日実行するように設定しましょう。そうすることで、開発期間中に発生した問題をすばやく検出できます。毎日と言わずソースコードに変更が入るたびに実行しても良いのですが、最初のステップとしてまずは1日1回テストを実行してみましょう。

ここでは、CI(継続的インテグレーション)ツールJenkinsを使って、テストを定期的に実行する方法を説明します。Magic Podのテストの実行にはMac PCが必要なので、今回はMac PC上に手軽にJenkinsをセットアップする方法を説明します。

# Java8のインストール

[こちら](https://github.com/Magic-Pod/japanese-issue-and-doc/wiki/iOS%E3%83%BBAndroid%E7%92%B0%E5%A2%83%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97#java8)の手順に従い、Java8をインストールしてください。

# Jenkinsのダウンロード

1. [Jenkinsのダウンロードサイト](https://jenkins.io/download/)から、「Long-term Support」の「Generic Java package(.war)」をダウンロードします。(実用上は「Mac OS X」のパッケージをダウンロードする方が良いですが、今回は環境の汚れない手軽な方法を使います。)
1. ダウンロードしたjenkins.warファイルを適当なディレトリに配置し、MacのLaunchpadからターミナルを開いてファイルを置いたディレクトリに移動します。たとえばデスクトップの場合、`cd ~/Desktop`というコマンドで移動可能です(図1)。
1. 移動後、`java -jar jenkins.war`を実行すると、Jenkinsが起動します(図1)。
1. ブラウザからhttp://localhost:8080 にアクセスすると、Jenkinsの画面が開きます。

TODO 図1

