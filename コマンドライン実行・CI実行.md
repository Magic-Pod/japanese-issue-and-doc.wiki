# コマンドライン実行

作成したテストを、コマンドラインから実行することが可能です。

- Magic Pod Desktopのアプリが起動している場合は終了しておきます。
- Magic Pod Desktopのあるディレクトリで、コマンドラインから`"Magic Pod Desktop.app/Contents/MacOS/command.sh" run`を実行すると、Magic Pod Desktopの現在の設定に基づき、テストが実行されます。テストが成功した場合プロセスの返り値は0、失敗した場合は1になります。
- Magic Pod Desktopの現在の設定は、`/Users/<ユーザー名>/Library/Application Support/magic_pod_desktop/magic_pod_config.json`に保存されているので、Magic Pod Desktopとmagic_pod_config.jsonを別のMac PCに移動し、`"Magic Pod Desktop.app/Contents/MacOS/command.sh" run --magic_pod_config=<magic_pod_config.jsonのパス>`でテストを実行すれば、別のPCでもテストを実行できます。
  - 認証情報だけはmagic_pod_config.jsonには保存されていないので、[Authenticate](https://github.com/Magic-Pod/japanese-issue-and-doc/wiki/%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97#magic-pod-desktop%E3%81%AB%E5%BF%85%E8%A6%81%E3%81%AA%E6%83%85%E5%A0%B1%E3%82%92%E5%85%A5%E5%8A%9B)の作業だけは別PCでも行う必要があります。
  - magic_pod_config.jsonはJSONファイルなので、手作業で直接編集も可能です。
- LinuxやWindowsでのテスト実行は現在未実装ですが、対応可能なので必要な場合はリクエストください。

# CI実行

## Jenkins

- `/Users/<ユーザー名>/Library/Application Support/magic_pod_desktop/magic_pod_config.json`を適当な場所にコピーし、ファイルをテキストエディタで開いて以下のように変更します。
  - 「workDir」の値を"magic-pod-work"に変更します。これで、一時ファイルを配置する作業ディレクトリが「magic-pod-work」(現在ディレクトリからの相対パス)になります。
  - 「xmlTestOutput」の値をtrueにします。これで、テスト結果がXMLファイルとして作業ディレクトリに出力されます。
- Jenkinsのジョブを次のように設定します。
  - 「ビルド」の「シェルの実行」にて、`"<Magic Pod Desktop.app へのパス>/Contents/MacOS/command.sh" run --magic_pod_config=<magic_pod_config.jsonへのパス>`のようにスクリプトを記述します(図1)。
  - 「ビルド後の処理」の「JUnitテスト結果の集計」にて、「テスト結果XML」を`magic-pod-work/*.xml`と記述します(図2)。
- テストを実行すると、ジョブの結果画面にテストごとの結果へのリンクが作成されます(図3)。

![「シェルの実行」の設定](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/BuildSetting.png)

図1 「シェルの実行」の設定

![「JUnitテスト結果の集計」の設定](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/PostBuildsetting.png)

図2 「JUnitテスト結果の集計」の設定

![テスト結果へのリンク](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/JenkinsTestResult.png)

図3 テスト結果へのリンク

## 他のCIサービス

TravisCIやCircleCIなど、他のCIサービスでもMagic Podのテスト実行が可能です。希望される方はリクエストください。