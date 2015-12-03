# Node.jsとデータベースを連携させそう

## 目次

  1. Node.jsでの開発効率をあげるための便利なmodule、nodemon
  1. MySQLを立ち上げよう


#### Node.jsでの開発効率をあげるための便利なmodule、nodemon

Node.jsで開発する際にサーバーサイドのソースを更新するとその度にサーバーを`control + c`で停止させ、`DEBUG=node-test:* npm start`をするのは非常に面倒です。なのでソースコードを保存した際に、自動で再起動をかけてくれるmodule、<a href="https://github.com/remy/nodemon" target="_blank">nodemon</a>を導入しましょう。

```
$ npm install -g nodemon (nodemonをグローバルインストール)
$ nodemon [your node app] (あなたが最初にmkdirで作ったディレクトリを監視)
```

実は<a href="http://gulpjs.com/" target="_blank">gulp</a>というNode.js製のタスクランナーを導入すると、ソースコードを保存した際にサーバーを再起動させ、その後ブラウザを自動でリロードをすることも可能です。もし興味があれば<a href="https://github.com/nabeliwo" target="_blank">なべちゃん</a>が書いた記事、<a href="http://engineer.blue-corporation.jp/dev/gulp-nodemon-browser-sync/" target="_blank">gulpでnodemonとbrowser-syncを使ってサーバーの再起動からのブラウザ更新(ライブリロード)をする</a>を参考にしてみてください。

#### MySQLを立ち上げよう

話が横道に逸れてしまいましたが、MySQLを導入したいと思います。既にMySQLかMAMPをinstallしている人は導入を省いてください。