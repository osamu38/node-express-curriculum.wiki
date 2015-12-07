# Node.js（Express）の基本

## 目次

  1. Node.js（Express）の基本
  1. Node.jsでの開発効率をあげるための便利なmodule、nodemon

## Node.js（Express）の基本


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


<dl>
  <dt>bin（サーバーサイド）</dt>
  <dd>binの中にwwwというファイルが存在します。このwwwファイルをターミナルから<code>node ./bin/www</code>と叩くことによってサーバーを起動させ、アプリケーションがスタートします。</dd>
  <dt>node_modules（サーバーサイドとクライアントサイド）</dt>
  <dd>Expressで使うmoduleやあなたが<code>npm install</code>したmoduleが入る場所。作業をする上でこのディレクトリをいじることはない。</dd>
  <dt>public（クライアントサイド）</dt>
  <dd>静的なファイルの保管場所。中を見ると<code>images</code>や<code>javascripts</code>や<code>stylesheets</code>などのフォルダがあり、<code>images</code>には画像を置き、<code>javascripts</code>にはクライアントサイドのJavaScriptファイルを置きます。<code>stylesheets</code>にはCSSファイルを置きます。</dd>
  <dt>routes（サーバーサイド）</dt>
  <dd>
このディレクトリでは<strong>どのURLにリクエストがきた時に何をするか</strong>を定義します。例えば<code>index.js</code>では

```JavaScript
router.get('/', function(req, res, next) {
  res.render('index', { title: 'Express' });
});
```

このように書いてあります。これは<code>'/'</code>に対してリクエストがきた時に<code>'index'</code>をレンダリング（描画）しています。
  </dd>
  <dt>views（クライアントサイド寄りのサーバーサイド）</dt>
  <dd>

ここには<code>index.ejs</code>や<code>error.ejs</code>などのファイルが置いてあると思います。これらは画面側を作る上で必要なviewファイルです。既にhtmlを勉強している人ならわかると思いますが、<code>index.html</code>と変わりません。唯一の違いはサーバーサイドからこのファイルに対して動的な値を渡すことが出来ます。
<code>routes</code>の中の<code>index.js</code>の6行目で

```JavaScript
res.render('index', { title: 'Express' });
```

と書いてあります。これは<code>index.ejs</code>ファイルに対して<code>title</code>というkeyで<code>Express</code>というvalueを渡しています。
そのため、<code>index.ejs</code>内で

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

にある<code><%= title %></code>部分に<code>Express</code>という値が渡るため、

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

<img src="https://raw.githubusercontent.com/osamu38/node-express-curriculum/master/images/browser_view.png">

このように表示されます。このように動的な値を表示できるviewファイルをtemplate engineと呼びます。

ちなみに今回は<a href="http://www.embeddedjs.com/" target="_blank">EJS</a>というtemplate engineを使っていますが、他にも種類はたくさんあり、<a href="http://jade-lang.com/" tarfet="_blank">Jade</a>や<a href="http://ectjs.com/">ECT</a>等があります。僕的にはECTはパフォーマンスが良いのでオススメですね！

  </dd>
  <dt>app.js（サーバーサイド）</dt>
  <dd>app.jsはExpressの設定周りを担っています。ここでは書ききれないほど色々なことをしています。例えば、使用するtemplate engineの定義などもここでやっています。</dd>
  <dt>package.json（サーバーサイドとクライアントサイド）</dt>
  <dd>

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

  </dd>
</dl>

## Node.jsでの開発効率をあげるための便利なmodule、nodemon

Node.jsで開発する際にサーバーサイドのソースを更新するとその度に`control + c`でサーバーを停止させ、`DEBUG=node-test:* npm start`でサーバーを起動するのは非常に面倒です。なのでソースコードを保存した際に、自動で再起動をかけてくれるmodule、<a href="https://github.com/remy/nodemon" target="_blank">nodemon</a>を導入しましょう。

```
$ npm install -g nodemon (nodemonをグローバルインストール)
$ nodemon [your node app] (あなたが最初にmkdirで作ったディレクトリを監視)
```

実は<a href="http://gulpjs.com/" target="_blank">gulp</a>というNode.js製のタスクランナーを導入すると、ソースコードを保存した際にサーバーを再起動させ、その後ブラウザを自動でリロードをすることも可能です。もし興味があれば<a href="https://github.com/nabeliwo" target="_blank">なべちゃん</a>が書いた記事、<a href="http://engineer.blue-corporation.jp/dev/gulp-nodemon-browser-sync/" target="_blank">gulpでnodemonとbrowser-syncを使ってサーバーの再起動からのブラウザ更新(ライブリロード)をする</a>を参考にしてみてください。

<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%A8%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%82%92%E9%80%A3%E6%90%BA%E3%81%95%E3%81%9B%E3%81%9D%E3%81%86">Node.jsとデータベースを連携させそう</a>