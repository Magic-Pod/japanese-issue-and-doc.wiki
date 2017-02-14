# 実機にインストールされたアプリから直接調べる方法

Dalvik Debug Monitor(ddms)を使用します。

![ddms](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/ddms.png)

- Appiumに必要なAndroid環境の設定ができていれば、Android SDKの場所(ANDROID_HOMEの場所)の下に`tools/ddms`があるはずなので、コマンドラインから`<ANDROID_HOMEの場所>/tools/ddms`で起動します。
- 起動したら、実機をUSBでつなぎます。ddmsの画面に図の1のように端末が表示されるのでダブクリックします。
- 端末ログのフィルターに`tag:ActivityManager`と入力します。(図の2)
- その後、端末上でアプリを起動すると、図の3のように`Displayed <現在のパッケージ名>/<現在のアクティビティ名>: ***ms`とメッセージが表示されます。アプリの初期起動画面のパッケージ名・アクティビティ名が、Magic Podで指定するappPackageとappActivityになります。
  - アプリを起動してもログが出ない場合は、一度アプリを完全に終了した上で再度起動してください。