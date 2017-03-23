# 実機にインストールされたアプリから調べる方法

Dalvik Debug Monitor(ddms)を使用します。

![ddms](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/DalvikDebugMonitor.png)

- Appiumに必要なAndroid環境の設定ができていれば、Android SDKの場所(`/Users/<ユーザー名>/Library/Android/sdk`またはANDROID_HOMEの場所)の下に`tools/ddms`があるはずなので、コマンドラインから`<Android SDKの場所>/tools/ddms`で起動します。新しい環境だと`tools/monitor`という名前なので、こちらを起動してください。
- 起動したら、実機をUSBケーブルでつなぎます。ddmsの画面に図の **[1]** のように端末が表示されるのでダブルクリックします。
- 端末ログのフィルターに`tag:ActivityManager`と入力します。(図の **[2]** )
- その後、端末上でアプリを操作すると、新しいアプリや画面に遷移した際に、図の **[3]** のように`Displayed <現在のパッケージ名>/<現在のアクティビティ名>: ***ms`とログが出力されます。これでアプリの初期起動画面のパッケージ名・アクティビティ名を調べ、これをMagic Podで指定するappPackageとappActivityとして利用してください。
  - アプリを起動してもログが出ない場合は、一度アプリを完全に終了した上で再度起動してください。