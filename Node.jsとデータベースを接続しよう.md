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

前にも説明しましたが、ここではルーティングと呼ばれる、どこのURLにアクセス（GET or POST）された際に、何をするか（関数）を定義しています。
`router`には`get`メソッドや`post`メソッドがあり、第一引数にURL、第二引数にcallback関数をとります。

ここでは`'/'`というURL(`localhost:3000`)に`get`リクエストがきたときにcallback関数を実行するという流れです。

では内部の処理を見てみましょう。

`res.render('index', { title: 'Express' });`とかいてあります。`res`がいきなりでてきましたが、こいつはcallback関数に第二引数に渡されるオブジェクトです。試しに`console.log(res);`をしてみると大量のプロパティやメソッドをもっているのがわかると思います。





```
$ npm install --save moment
```

