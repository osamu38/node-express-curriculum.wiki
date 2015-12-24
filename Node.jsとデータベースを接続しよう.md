# Node.jsとデータベースを接続しよう

## 目次

  1. フォームをつくろう
  1. フォームからデータを受け取ろう
  1. Moment.jsで日付を取得してみよう
  1. データベースと接続しよう

## フォームをつくろう

データベースとのやりとりをする前にHTML側でデータを送るためのフォームを作りましょう。

`views/index.ejs`を以下のように書き換えます。

```HTML
<body>
<form action="/" method="post">
    タイトル: <input type="text" name="title"><br>
    <br>
    <button type="submit">ボード作成</button>
</form>
</body>
```

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form.png)

これでリクエストを送るためのフォームができましたね。

`form`の`action`というのはリクエストを送るURL先です。今回だと`/`です。

`form`の`method`というのはリクエストを送るときの形式です。今回だと`post`です。

## フォームからリクエストを受け取ろう

次にいじるのは`routes/index.js`です。

```JavaScript
var express = require('express');
var router = express.Router();

/* GET home page. */
router.get('/', function(req, res) {
  res.render('index', { title: 'Express' });
});

module.exports = router;
```

前にも説明しましたがここではルーティングと呼ばれる、どのURLにリクエスト（GET or POST）がきたときに何をするか（関数）を定義しています。
`router`には`get`メソッドや`post`メソッドがあり、第一引数にURL、第二引数にcallback関数をとります。

ここでは`'/'`というURL（`localhost:3000/`）に`get`リクエストがきたときにcallback関数を実行するという流れです。

では内部の処理を見てみましょう。

`res.render('index', { title: 'Express' });`とかいてあります。`res`がでてきましたが、こいつはcallback関数の第二引数に渡されたオブジェクトです。試しに`console.log(res);`をしてみると大量のプロパティやメソッドをもっているのがわかると思います。

この`res`には`render`メソッドがあり、第一引数にViewファイル、第二引数にオブジェクトをとります。`render`は第一引数に渡したViewファイルに対して第二引数のオブジェクトを渡した状態で描画するメソッドです。

ちなみにViewファイルは`views`の中の`~.js`です。この`~`の部分を第一引数に渡してあげましょう。なぜこのフォルダと紐付いているかというと、`app.js`の13行目の`app.set('views', path.join(__dirname, 'views'));`で`views`をViewフォルダとして設定しているからです。

ではこのソースにpostされた場合の処理を追加してみましょう。

```JavaScript
/* GET home page. */
router.get('/', function(req, res) {
  res.render('index', { title: 'Express' });
});

router.post('/', function(req, res) {
  var title = req.body.title;
  console.log(title);
});

module.exports = router;
```

フォームから送られたリクエストは`req.body.[name属性]`といった形で取得することができます。今回の場合はinputタグのname属性は`title`なので、`req.body.title`で取得することができます。そのパラメータを`console.log`でターミナルに出力するといった流れです。

実際にフォームに値を入力して**ボード作成**を押したあとにサーバーで値が取得されているか見てみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_1.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_2.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_3.png)

ちゃんと`Gizumo`という文字列が取得できていますね！クライアント（`index.ejs`）で作ったフォームからサーバーに値を送ることができました。

## Moment.jsで日付を取得してみよう

boardsテーブルには`title`以外にも`created_at`というDATETIME型のカラムもあるので次はこの部分をやってみます。

まずDATETIME型がよくわかってないと思うのでどのような型かと言いますと`2015-12-09 21:11:47`ような形式の日付の型です。

JavaScriptでは日付を取得することはできますが、このような形に整形するのは少し面倒なので、日付用のライブラリ<a href="http://momentjs.com/">Moment.js</a>を導入しましょう。

```
$ npm install --save moment
```

```JavaScript
var express = require('express');
var router = express.Router();
var moment = require('moment'); // 追加

/* GET home page. */
router.get('/', function(req, res) {
  res.render('index', { title: 'Express' });
});

router.post('/', function(req, res) {
  var title = req.body.title;
  var createdAt = moment().format("YYYY-MM-DD HH:mm:ss"); // 追加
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


