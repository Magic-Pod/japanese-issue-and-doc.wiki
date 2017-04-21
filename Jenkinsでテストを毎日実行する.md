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

# Magic Pod Desktopのセットアップ

Jenkinsと同じMac PCにMagic Pod Desktopを配置し、右クリックして「開く」から起動します。起動したら、認証情報を入力してログインしておきます(いったんログインすればPCに認証情報が保存されるので、次回からはログインの作業は不要です)。

作業が完了したら、Magic Pod Desktopを終了します。起動したままにすると、テストの実行が失敗してしまいます。

# 設定ファイルの編集

テスト実行に必要な設定ファイルmagic_pod_config.jsonを編集します。

Magic Pod DesktopがインストールされたPCには`/Users/<ユーザー名>/Library/Application Support/magic_pod_desktop/magic_pod_config.json`があるので、これを適当な場所にコピーし、ファイルをテキストエディタで開いて次のように変更します。

- 「workDir」の値を"magic-pod-work"に変更します。これで、一時ファイルを配置する作業ディレクトリが「magic-pod-work」(現在ディレクトリからの相対パス)になります。
- 「testNumber」の値を""にします。これでプロジェクトの全てのテストが実行されます。
- 「xmlTestOutput」の値をtrueにします。これで、テスト結果が、Jenkinsが読み込むためのXMLファイルとして作業ディレクトリに出力されます。
- appファイルまたはapkファイルを指定してテスト実行している場合、「capabilities」の「app」に絶対パスで指定された場所に、appファイルまたはapkファイルを配置してください。
- 設定ファイル内では、${HOME}のようにして環境変数の値を参照することができます。appファイル、apkファイル、workDirのパスは、環境変数を使って指定するのがおすすめです。

設定ファイルの例は図1の通りです。

```
{
  "owner": "MyOrg",
  "project": "MyProject",
  "capabilities": {
    "platformName": "iOS",
    "platformVersion": "10.3",
    "deviceName": "iPhone 7 Plus",
    "app": "${HOME}/magic_pod_demo_app.app",
    "automationName": "XCUITest"
  },
  "xmlTestOutput": true,
  "externalAppium": false,
  "debug": false,
  "serverUrl": "https://magic-pod.com",
  "workDir": "magic-pod-work",
  "testNumber": "",
  "envVars": [],
  "appiumServerUrl": ""
}
```

図1 magic_pod_config.jsonの例

# ビルド手順「シェルの実行」の追加

作成したJobの「設定」をクリックして設定画面に移動し、「ビルド手順の追加」から「シェルの実行」を選択して追加します(図2)。

追加したら、「シェルスクリプト」の欄に`"<Magic Pod Desktop.app へのパス>/Contents/MacOS/command.sh" run --magic_pod_config=<magic_pod_config.jsonへのパス>`のようにスクリプトを記述します(図3)。

![「シェルの実行」の追加](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/AddShellExec.png)

図2 「シェルの実行」の追加

![「シェルスクリプト」の設定](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/BuildSetting.png)

図3 「シェルスクリプト」の設定

# ビルド後の処理「JUnitテスト結果の集計」の追加

同様に、 「ビルド後の処理」から「JUnitテスト結果の集計」を選んで追加し、図4のように「テスト結果XML」に`magic-pod-work/*.xml`と記述します(workDirを別の場所にしている場合は、その場所に応じたパスを指定してください)。


![「JUnitテスト結果の集計」の設定](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/PostBuildsetting.png)

図4 「JUnitテスト結果の集計」の設定

# JOBの実行

設定を保存し、JOBを実行してみてください。JOBが完了すると、結果画面にテストごとの結果へのリンクが作成されます(図5)。

![テスト結果へのリンク](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/JenkinsTestResult.png)

図5 テスト結果へのリンク

# テスト結果のメール・チャット通知

テストの実行結果は、メールやSlackなどのチャットで通知することができます。

メール通知を行うには、[Jenkinsでビルドが失敗したらGmailに通知する方法](http://blog.kakakikikeke.tk/2014/04/jenkinsgmail.html)の手順に従い、「メールサーバの設定」と「ジョブ側の設定」を行ってください。これで、テスト失敗時にメールが送信されるようになります。

Slackへの通知を行うには、[Jenkinsのビルド結果をSlackに通知させる](http://qiita.com/unsoluble_sugar/items/a42795d108624fcd02d4)の手順に従いSlackとJenkinsの設定を行ってください。

# テストを定期的に実行する

テストを定期的に実行するには、[Jenkinsでジョブを定期的に実行する](http://confrage.jp/jenkins%E3%81%A7%E3%82%B8%E3%83%A7%E3%83%96%E3%82%92%E5%AE%9A%E6%9C%9F%E7%9A%84%E3%81%AB%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B/)の設定を行ってください。

例えば毎日12時頃にテストを実行したいなら、「スケジュール」に`H 12 * * *`と記載すれば良いでしょう。

# さらなる改善

ここで紹介した設定は、ごく基本的なものです。本格的な運用にあたっては、以下のようなさらなる改善が考えられます。

- Jenkinsサーバに固定IPを割り当てて、社内の誰でも見られるように
- Jenkinsの「拡張E-mail通知」の機能を使い、さらにメール送信の方法を細かく指定
