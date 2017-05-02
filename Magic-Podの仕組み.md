Magic Podがどのような仕組みで動いているか分かると、Magic Podでできること・できないことの判断が容易にできるようになり、エラーが起きた時の原因究明も行いやすくなります。

Magic Podのテスト作成・実行の仕組みは、「Magic Pod Desktopで画面情報をアップロードする場合」と「画面キャプチャファイルをドラッグ&ドロップする場合」で異なります。ここではそれぞれの仕組みについて簡単に説明します。

# Magic Pod Desktopで画面情報をアップロードする場合

Magic Pod Desktopで画面情報をアップロードする場合([参考](https://github.com/Magic-Pod/japanese-issue-and-doc/wiki/%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%82%AC%E3%82%A4%E3%83%89#%E7%AB%AF%E6%9C%AB%E3%81%AE%E7%94%BB%E9%9D%A2%E3%82%AD%E3%83%A3%E3%83%97%E3%83%81%E3%83%A3%E3%82%92%E5%8F%96%E5%BE%97))、図の①のように、実は画面キャプチャと同時にUIツリー情報(画面要素の位置やシステム名などの情報)も同時にアップロードされています。Magic PodのAIは、サーバ上で画面キャプチャを解析して画面要素を検出し、さらに各画面要素に対応するシステム要素が何かを、UIツリーから計算します(図の②)。

![画面情報のアップロードと解析](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/mechanism/DesktopUpload.png)

その後、ユーザーがテストを作成すると(図の③)、選んだ画面要素とコマンドに応じて、システムで実行可能な形式の「テストスクリプト」と「UIマップファイル」が生成されます(図の④)。UIマップファイルとは、画面要素の名前と対応するシステム要素の情報が記載されたファイルです。

![「テストスクリプト」と「UIマップファイル」の生成](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/mechanism/GenerateTestScript.png)

あとはユーザーがテストを実行すると、図の⑤のように、自動テストツールAppiumが、システム情報を使ってテストを実行します<sup>[注1](#注意点)</sup>。テストの実行後、デスクトップのMagicPodディレクトリを見ると、test以下に「テストスクリプト」が、test/base/ui以下に「UIマップファイル」が置かれているのが分かるでしょう。

![テスト実行](https://github.com/Magic-Pod/japanese-issue-and-doc/blob/master/wiki-images/mechanism/RunTest.png)

# 画面キャプチャファイルをドラッグ&ドロップする場合

画面キャプチャファイルを直接テスト編集ページにドラッグ&ドロップした場合、画面要素に対応するシステム要素が何かは、テスト作成時には分かりません。この場合、対応するシステム要素はテストの実行時に計算されます。計算されたシステム要素の名前はPC上に保存され、2回目のテスト実行からはこの保存された値を使って高速に動作します。

# 注意点

- [注1](#magic-pod-desktop%E3%81%A7%E7%94%BB%E9%9D%A2%E6%83%85%E5%A0%B1%E3%82%92%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88): テストの実行には、[Mocha](https://mochajs.org/)というテストツールも利用しています。