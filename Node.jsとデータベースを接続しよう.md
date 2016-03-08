# Node.jsとデータベースを接続しよう

## 目次

  * フォームをつくろう
  * フォームからデータを受け取ろう
  * Moment.jsで日付を取得してみよう
  * データベースと接続しよう

## フォームをつくろう

データベースとのやりとりをする前にHTML側でリクエストを送るためのフォームを作りましょう。

`views/index.ejs`を以下のように書き換えます。

```HTML
<!-- 中略 -->
<body>
<div class="wrapper">
    <form action="/" method="post" class="board-form">
        タイトル: <input type="text" name="title" class="input" required><br>
        <br>
        <button type="submit" class="submit">ボード作成</button>
    </form>
</div>
</body>
<!-- 中略 -->
```

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form.png)

これでリクエストを送るためのフォームができましたね。

`form`の`action`というのはリクエストを送るURLです。今回だと`/`です。

`form`の`method`というのはリクエストを送るときの形式です。今回だと`post`です。

## フォームからリクエストを受け取ろう

`routes/index.js`を開いてください。

```JavaScript
var express = require('express');
var router = express.Router();

/* GET home page. */
router.get('/', function(req, res, next) {
  res.render('index', { title: 'Express' });
});

module.exports = router;
```

前にも説明しましたがここではルーティングと呼ばれる、どのURLにリクエスト（GET or POST）がきたときに何をするか（関数）を定義しています。
`router`には`get`メソッドや`post`メソッドがあり、第一引数にURL、第二引数にcallback関数をとります。

ここでは`/`というURL（`localhost:3000/`）に`get`リクエストがきたときにcallback関数を実行するという流れです。

では内部の処理を見てみましょう。

`res.render('index', { title: 'Express' });`とかいてあります。`res`がでてきましたが、こいつはcallback関数の第二引数に渡されたオブジェクトです。試しに`console.log(res);`をしてみると大量のプロパティやメソッドをもっているのがわかると思います。

この`res`には`render`メソッドがあり、第一引数にViewファイル、第二引数にオブジェクトをとります。`render`は第一引数に渡したViewファイルに対して第二引数のオブジェクトを渡した状態で描画するメソッドです。

ちなみにViewファイルは`views`フォルダの中の`~.js`です。この`~`の部分を第一引数に渡してあげましょう。なぜこのフォルダと紐付いているかというと、`app.js`の13行目の`app.set('views', path.join(__dirname, 'views'));`で`views`をViewフォルダとして設定しているからです。

ではこのソースにpostされた場合の処理を追加してみましょう。

`routes/index.js`を以下のように書き換えます。

```JavaScript
// 中略
/* GET home page. */
router.get('/', function(req, res, next) {
  res.render('index', { title: 'Express' });
});

router.post('/', function(req, res, next) {
  var title = req.body.title;
  console.log(title);
});
// 中略
```

フォームから送られたリクエストは`req.body.[name属性]`といった形で取得することができます。今回の場合はinputタグのname属性は`title`なので、`req.body.title`で取得することができます。そのパラメータを`console.log`でターミナルに出力するといった流れです。

実際にフォームに値を入力して**ボード作成**を押したあとにサーバーで値が取得されているか見てみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_1.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_2.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_3.png)

ちゃんと`Gizumo`という文字列が取得できていますね！クライアント（`index.ejs`）で作ったフォームからサーバーに値を送ることができました。

ちなみに今の状態だとブラウザ側でずっと読み込み中になると思いますが、これはPOSTリクエストが終わっていないためです。もしリクエストを単純に終えたい場合は`res.end();`を`console.log(title);`の下に書けば終わります。

## Moment.jsで日付を取得してみよう

boardsテーブルには`title`以外にも`created_at`というDATETIME型のカラムもあるので次はこの部分をやってみます。

まずDATETIME型がよくわかってないと思うのでどのような型かと言いますと`2015-12-09 21:11:47`ような形式の日付の型です。

JavaScriptでは日付を取得することはできますが、このような形に整形するのは少し面倒なので、日付用のライブラリ<a href="http://momentjs.com/">Moment.js</a>を導入しましょう。

```
$ npm install --save moment
```

`routes/index.js`を以下のように書き換えます。

```JavaScript
var express = require('express');
var router = express.Router();
var moment = require('moment'); // 追加

/* GET home page. */
router.get('/', function(req, res, next) {
  res.render('index', { title: 'Express' });
});

router.post('/', function(req, res, next) {
  var title = req.body.title;
  var createdAt = moment().format('YYYY-MM-DD HH:mm:ss'); // 追加
  console.log(title);
  console.log(createdAt); // 追加
});

module.exports = router;
```

`$ npm install --save moment`したあとに`var moment = require('moment');`でinstallしたライブラリを使用することができます。

そして`var createdAt = moment().format('YYYY-MM-DD HH:mm:ss');`でDATETIME型の現在時刻が取得できます。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_4.png)

このような形で取得できていれば大丈夫です。Node.jsではnpmを使うことによって簡単に他のライブラリを使用することができます。

あとはboardsテーブルには`board_id`というのカラムもあるのですが、これはデータの挿入時に勝手に追加されるカラムなので、気にしないで大丈夫です。

## データベースと接続しよう

Node.jsでデータベース（MySQL）に接続するためには接続するためのライブラリをいれてあげないといけません。なので<a href="https://github.com/felixge/node-mysql">mysql</a>というライブラリを入れましょう。

```
$ npm install --save mysql
```

これで`mysql`ライブラリを使用する準備はできましたが、接続するための関数は様々な箇所で使うため汎用的な関数にしなければいけません。
なので今回は`mysqlConnection.js`という自前のjsファイルを作成し、それを`routes/index.js`でrequireできるような形で実装しましょう。

#### 汎用的なデータベース接続モジュールを作成しよう

`mysqlConnection.js`を作成します。

```JavaScript
var mysql = require('mysql');

var dbConfig = {
  host: '127.0.0.1',
  user: 'root',
  password: '',
  database: 'bulletin_board'
};

var connection = mysql.createConnection(dbConfig);

module.exports = connection;
```

先ほど`var moment = require('moment')`したように`var mysql = require('mysql')`をします。これでnpmでインストールしたmysqlが使えるようになります。

そして`mysql.connection()`でデータベースの情報をオブジェクトにして引数に渡し、その返り値を`connection`という変数に代入します。

最後に`module.exports = connection;`で外部から`require`できる形にします。

これで`mysqlConnection.js`は完成です。データベースに接続するモジュールが完成しましたね！

#### データベースにデータを入れてみよう

`routes/index.js`を以下のように書き換えます。

```JavaScript
// 中略
var moment = require('moment');
var connection = require('../mysqlConnection'); // 追加

/* GET home page. */
router.get('/', function(req, res, next) {
  res.render('index', { title: 'Express' });
});

router.post('/', function(req, res, next) {
  var title = req.body.title;
  var createdAt = moment().format('YYYY-MM-DD HH:mm:ss');
  var query = 'INSERT INTO boards (title, created_at) VALUES ("' + title + '", ' + '"' + createdAt + '")';
  connection.query(query, function(err, rows) {
    res.redirect('/');
  });
});

module.exports = router;
```

では作った`mysqlConnection.js`をさっそく利用しましょう。

`var connection = require('../mysqlConnection');`　このように`require`で呼び出すことができます。しかし今回の場合は自作したモジュールなので`require`するときにパスを通してあげないといけないです。`routes/index.js`から見て`mysqlConnection.js`はひとつ上の階層なので`require('../mysqlConnection');`のようにしてパスを通してあげましょう。また`.js`の部分は省略できます。

データベースに接続する前にMySQLのクエリーを作りましょう。クエリーの書き方は既に勉強していると思うので割愛しますが、素でMySQLを書くのと違い、文字列を`+`を使って結合します。

では`connection.query();`について説明します。`connection`の`query`メソッドは第一引数にMySQLのクエリー、第二引数にcallback関数をとります。この第一引数のクエリーを実行することによって、データがデータベースに蓄積されます。そしてcallback関数が実行されます。

callback関数内では`res.redirect('/');`をしています。`res.redirect()`は第一引数にURLをとります。そしてこのURLに移動するだけです。今回だと`'/'`なので`localhost:3000/`に移動するだけですね！

では実際に動かしてみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_5.png)

ボード作成を押して、Sequel Proを見てみると、、、

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/insert_database.png)

おお！データベースにデータを追加することができました！意外と簡単でしたかね？練習も兼ねて追加で3件ぐらい投稿してみてください。

前のページ：<a href="https:https://github.com/osamu38/node-express-curriculum/wiki/MySQL%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%82%92%E6%A7%8B%E7%AF%89%E3%81%97%E3%82%88%E3%81%86">MySQLを使ってデータベースを構築しよう</a>

次のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%A7%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E5%8F%96%E5%BE%97%E3%81%97%E3%81%A6%E7%94%BB%E9%9D%A2%E3%81%AB%E8%A1%A8%E7%A4%BA%E3%81%95%E3%81%9B%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86">Node.jsでデータベースからデータを取得して表示させてみよう</a>