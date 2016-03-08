# Node.jsとExpressの基本

## 目次

  * Node.jsの基本
  * Expressの基本
  * Node.jsでの開発効率をあげるための便利なmodule、nodemon

## Node.jsの基本

Node.jsはクライアントのJavaScriptと基本的には一緒ですが、少し違う部分があるので知っておきましょう。

* サーバーサイドのソースをいじってもサーバーを再起動しないと、反映されない
* `console.log();`で表示される場所がターミナル
* `require`を使って他の~.jsを利用できる
* `this`の参照の違い

などがあります。他にも違いはあるのですが、ひとまずここらへんを理解しておきましょう。

## Expressの基本

今回はExpressというFrameworkを利用して作業します。
Expressを利用するとあなたが作成した任意のディレクトリ以下に

* `bin`
* `node_modules`
* `public`
* `routes`
* `views`
* `app.js`
* `package.json`

というディレクトリ及びファイルが追加されます。ではこのディレクトリやファイルが何をしているか説明します。

#### bin（サーバーサイド）
binの中に`www`というファイルが存在します。この`www`をターミナルから`node ./bin/www`と叩くことによってサーバーを起動させ、アプリケーションがスタートします。

#### node_modules（サーバーサイドとクライアントサイド）
Expressで使うmoduleやあなたが`npm install`したmoduleが入る場所。作業をする上でこのディレクトリをいじることはない。

#### public（クライアントサイド）
静的なファイルの保管場所。中を見ると`images`や`javascripts`や`stylesheets`などのフォルダがあり、`images`には画像を置き、`javascripts`にはクライアントサイドのJavaScriptファイルを置きます。`stylesheets`にはCSSファイルを置きます。

#### routes（サーバーサイド）
このディレクトリでは**どのURLにリクエストがきた時に何をするか**を定義します。例えば`index.js`では


```JavaScript
router.get('/', function(req, res, next) {
  res.render('index', { title: 'Express' });
});
```

このように書いてあります。これは`/`に対してリクエストがきた時に`views/index.ejs`をレンダリング（描画）しています。

#### views（クライアントサイド寄りのサーバーサイド）

ここには`index.ejs`や`error.ejs`などのファイルが置いてあると思います。これらは画面側を作る上で必要なViewファイルです。既にhtmlを勉強している人ならわかると思いますが、`index.html`と変わりません。唯一の違いはサーバーサイドからこのファイルに対して動的な値を渡すことが出来ます。
`routes`の中の`index.js`の6行目で

```JavaScript
res.render('index', { title: 'Express' });
```

と書いてあります。これは`index.ejs`ファイルに対して`title`というkeyで`Express`というvalueを渡しています。
そのため、`index.ejs`内の

```HTML
<!DOCTYPE html>
<html>
  <head>
    <title><%= title %></title>
    <link rel='stylesheet' href='/stylesheets/style.css' />
  </head>
  <body>
    <h1><%= title %></h1>
    <p>Welcome to <%= title %></p>
  </body>
</html>
```

`<%= title %>`部分に`Express`という値が渡るため、

```HTML
<!DOCTYPE html>
<html>
  <head>
    <title>Express</title>
    <link rel='stylesheet' href='/stylesheets/style.css' />
  </head>
  <body>
    <h1>Express</h1>
    <p>Welcome to Express</p>
  </body>
</html>
```

となり

![](https://raw.githubusercontent.com/osamu38/node-express-curriculum/master/images/browser_view.png)

このように表示されます。このように動的な値を表示できるViewファイルをtemplate engineと呼びます。

ちなみに今回は<a href="http://ejs.co/" target="_blank">EJS</a>というtemplate engineを使っていますが、他にも種類はたくさんあり、<a href="http://jade-lang.com/" tarfet="_blank">Jade</a>や<a href="http://ectjs.com/">ECT</a>等があります。僕的にはECTはパフォーマンスが良いのでオススメですね！

#### app.js（サーバーサイド）
`app.js`はExpressの設定周りを担っています。ここでは書ききれないほど色々なことをしています。template engineの定義などもここでやっています。

#### package.json（サーバーサイドとクライアントサイド）
アプリケーションで使うnpmモジュールの管理をしています。なのでアプリケーションを作る上で必要なmoduleがあれば必ずここに記述しなければいけません。でも毎回`npm install`するたびにpackage.jsonに記述するのは非常に手間です。
なので`npm install`するときは`--save`もしくは`--save-dev`オプションを追加してみてください。

`--save`を追加するとpackage.jsonの`"dependencies"`に`npm install`したタイミングでmoduleを記述してくれます。

`--save-dev`を追加するとpackage.jsonの`"devDependencies"`に`npm install`したタイミングでmoduleを記述してくれます。

`"dependencies"`と`"devDependencies"`はどのような違いがあるかと言うと、`"dependencies"`は本番でも使うmodule、`"devDependencies"`は開発環境のときにしか使わないmoduleです。

例）
```
$ npm install --save mysql (mysqlは本番でも使うmoduleなので--save)
$ npm install --save-dev gulp (gulpは開発環境にしか使わないmoduleなので--save-dev)
```

npmの使い方についてわかりやすく説明してある記事を見つけたので、詳しく知りたい人は<a href="http://qiita.com/yoh-nak/items/8446bf12094c729d00fe">npmコマンドの使い方</a>をみてください。

## Node.jsでの開発効率をあげるための便利なmodule、nodemon

Node.jsで開発する際にサーバーサイドのソースを更新するとその度に`control + c`でサーバーを停止させ、`DEBUG=node-test:* npm start`でサーバーを起動するのは非常に面倒です。なのでソースコードを保存した際に、自動で再起動をかけてくれるmodule、<a href="https://github.com/remy/nodemon" target="_blank">nodemon</a>を導入しましょう。

```
$ npm install -g nodemon (nodemonをグローバルインストール)
$ nodemon node-test (ディレクトリを監視)
```

実は<a href="http://gulpjs.com/" target="_blank">gulp</a>というNode.js製のタスクランナーを導入すると、ソースコードを保存した際にサーバーを再起動させ、その後ブラウザを自動でリロードをすることも可能です。もし興味があれば<a href="https://github.com/nabeliwo" target="_blank">なべちゃん</a>が書いた記事、<a href="http://engineer.blue-corporation.jp/dev/gulp-nodemon-browser-sync/" target="_blank">gulpでnodemonとbrowser-syncを使ってサーバーの再起動からのブラウザ更新(ライブリロード)をする</a>を参考にしてみてください。

##### 今後は`nodemon node-test`でサーバーを起動し、`npm install ~`するときだけ`controll + c`でサーバーを停止します。
##### `npm install ~`したあとは`nodemon node-test`でサーバーを起動してください。

前のページ：<a href="https://github.com/osamu38/node-express-socketio-sample/wiki/Node.js%E3%82%92%E5%A7%8B%E3%82%81%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86">Node.jsを始めてみよう</a>

次のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/MySQL%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%82%92%E6%A7%8B%E7%AF%89%E3%81%97%E3%82%88%E3%81%86">MySQLを使ってデータベースを構築しよう</a>