# Node.jsで詳細ページを作ってみよう

## 目次

  1. 詳細ページを表示させてみよう
  1. メッセージを投稿しよう
  1. 

## 詳細ページを表示させてみよう

データベースとの連携はなんとなく理解できたと思うので、ここから詳細画面を作っていきましょう。

新規ページを作成する場合は最初に`app.js`でルーティングの設定します。

```JavaScript
// 中略
var users = require('./routes/users');
var boards = require('./routes/boards'); // ←追加

var app = express();
// 中略

// 中略
app.use('/users', users);
app.use('/boards', boards); // ←追加

// catch 404 and forward to error handler
app.use(function(req, res, next) {
// 中略
```

このあとに作る`routes/boards.js`を`/boards`というURLに紐付ける処理をしています。

では`routes/boards.js`を作成しましょう。

```JavaScript
var express = require('express');
var router = express.Router();
var moment = require('moment');
var connection = require('../mysqlConnection');

router.get('/:board_id', function(req, res) {
  var boardId = req.params.board_id;
  var query = 'SELECT * FROM boards WHERE board_id = ' + boardId;
  connection.query(query, function(err, rows) {
    res.render('board', {
        board: rows[0]
    });
  });
});

module.exports = router;
```

`app.js`で`routes/boards.js`は`/boards`というURLに紐付けをしたと思います。

それでは`routes/boards.js`内の処理に`router.get('/:board_id', ...`はどのようなURLに紐づくかを説明していきます。

|メソッド|ルーティング（app.js）|ルーティング（個別）|URL|
|:---:|---|---|---|
|GET|`app.use('/', routes);`|`router.get('/', ...`|localhost:3000|
|POST|`app.use('/', routes);`|`router.post('/', ...`|localhost:3000|
|POST|`app.use('/boards', boards);`|`router.post('/', ...`|localhost:3000/boards|
|GET|`app.use('/boards', boards);`|`router.get('/:board_id', ...`|localhost:3000/boards/2|

このように`app.js`と個別のjsの両方を用いてルーティングしているのがわかると思います。

そしてこの`:board_id`の取得方法が`req.params.board_id`です。

フォームから送られた場合は`req.body.board_id`となりますので、間違えないようにしましょう。

ちなみにrowsは1件しかデータが返ってこない場合でも必ず配列で返ってくるので、`rows[0]`で展開して渡すとView側で使いやすくなります。

次に`/views/board.ejs`というViewファイルの作成をします。

```HTML
<!DOCTYPE html>
<html>
<head>
<title><%= board.title %></title>
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="format-detection" content="telephone=no">
<link rel='stylesheet' href='/stylesheets/style.css'>
</head>
<body>
<div class="wrapper">
    <p class="board-title"><%= board.title %></p>
    <a href="/">トップへもどる</a>
</div>
</body>
</html>
```

これを作成したあとに、http://localhost:3000/boards/1のURLにアクセスしてみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/detail.png)

このような画面が出てきたらおkです。

## メッセージを投稿しよう

