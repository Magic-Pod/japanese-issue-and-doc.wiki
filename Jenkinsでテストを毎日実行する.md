テストができたら毎日実行するように設定しましょう。そうすることで、開発期間中に発生した問題をすばやく検出できます。毎日と言わずソースコードに変更が入るたびに実行しても良いのですが、最初のステップとしてまずは1日1回テストを実行してみましょう。

ここでは、CI(継続的インテグレーション)ツールJenkinsを使って、テストを定期的に実行する方法を説明します。Magic Podのテストの実行にはMac PCが必要なので、今回はMac PC上に手軽にJenkinsをセットアップして試す方法を説明します。

# セットアップ

- [こちらの手順](https://github.com/Magic-Pod/japanese-issue-and-doc/wiki/iOS%E3%83%BBAndroid%E7%92%B0%E5%A2%83%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97#java8)に従い、Java8をインストールします。
- 続いて、[Jenkinsをインストールして使ってみよう](http://www.buildinsider.net/enterprise/jenkins/001)の記事に従い、JenkinsをMac PC上にセットアップします。
  - 記事の内容に従い、「管理者パスワードの入力」「推奨プラグインのインストール」「初期ユーザー登録」を行ってください。図1の画面が表示されます。
  - さらに、同じ記事の[「実行してみよう」](http://www.buildinsider.net/enterprise/jenkins/001#firstrunjenkins)のセクションに従い、「Jobの登録」と「Jobの実行」を行ってみてください。Jobが成功すれば、セットアップは完了です(図2)。

![Jenkinsの起動画面](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/JenkinsWelcome.png)

図1 Jenkinsの起動画面

![Jobの成功画面](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/JenkinsJobSuccess.png)

図2 Jobの成功画面

# Magic Podテスト実行Jobの作成

セットアップが完了したら、いよいよテスト実行のJobを作成してみましょう。

# Jobの作成

まずは、先ほどと同様、適当な名前で「フリースタイル」のJobを作成します。

# 設定ファイルの編集

- `/Users/<ユーザー名>/Library/Application Support/magic_pod_desktop/magic_pod_config.json`を適当な場所にコピーし、ファイルをテキストエディタで開いて以下のように変更します。
  - 「workDir」の値を"magic-pod-work"に変更します。これで、一時ファイルを配置する作業ディレクトリが「magic-pod-work」(現在ディレクトリからの相対パス)になります。
  - 「xmlTestOutput」の値をtrueにします。これで、テスト結果がXMLファイルとして作業ディレクトリに出力されます。
  - 設定ファイル内では、${HOME}のようにして環境変数の値を参照することができます。appファイルやapkファイルのパスは、環境変数を使って指定するのが良いでしょう。

