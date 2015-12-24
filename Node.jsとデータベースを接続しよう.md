# Node.jsとデータベースを接続しよう

## 目次

  1. フォームをつくろう
  1. フォームからデータを受け取ろう
  1. MySQLを使ってみよう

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

これでデータを送るためのフォームができましたね。

`form`の`action`というのはデータを送るURL先です。今回だと`/`ですね。

`form`の`method`というのはデータを送るときの形式です。今回は`post`ですね。

## フォームからデータを受け取ろう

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

ここでは`'/'`というURL（`localhost:3000`）に`get`リクエストがきたときにcallback関数を実行するという流れです。

では内部の処理を見てみましょう。

`res.render('index', { title: 'Express' });`とかいてあります。`res`がでてきましたが、こいつはcallback関数の第二引数に渡されるオブジェクトです。試しに`console.log(res);`をしてみると大量のプロパティやメソッドをもっているのがわかると思います。

この`res`には`render`メソッドがあり、第一引数にViewファイル、第二引数にオブジェクトをとります。`render`は第一引数に渡したViewファイルに第二引数のオブジェクトを渡した状態で描画するメソッドです。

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

実際にフォームに値を入力して**ボードを作成**を押したあとにサーバーで値が取得されているか見てみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_1.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_2.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form_3.png)

ちゃんと`Gizumo`という文字列が取得できていますね！クライアント（index.ejs）で作ったフォームからサーバーに値を送ることができました。





```
$ npm install --save moment
```
