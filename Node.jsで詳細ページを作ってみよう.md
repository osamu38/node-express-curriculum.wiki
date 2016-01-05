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

`routes/boards.js`内の処理で`router.get('/:board_id', ...`といった記述がありますが、どのようなURLに紐づくかを説明していきます。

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

このような画面が出てきたらおkです。こちらが詳細ページとなります。

## メッセージを投稿しよう

では`/views/board.ejs`にメッセージを投稿するようのフォームを設置しましょう。

```HTML
    <!-- 中略 -->
    <p class="board-title"><%= board.title %></p>
    <form action="/boards" method="post" class="board-form">
        <input type="text" name="message" class="input">
        <input type="hidden" name="board_id" value="<%= board.board_id %>">
        <button type="submit" class="submit">投稿</button>
    </form>
    <a href="/">トップへもどる</a>
    <!-- 中略 -->
```

前に作ったフォームと違うところは、`<input type="hidden" name="board_id" value="<%= board.board_id %>">`でしょう。

サーバーサイドで取得した値をinputタグのtype属性にhiddenを指定して見えない状態にした上で`board.board_id`を渡しています。こうすることによって、画面側に見えない形でデータのやりとりをすることが可能です。

```JavaScript
var express = require('express');
var router = express.Router();
var moment = require('moment'); // 追加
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

router.post('/', function(req, res) {
  var message = req.body.message;
  var boardId = req.body.board_id;
  var createdAt = moment().format("YYYY-MM-DD HH:mm:ss");
  var query = 'INSERT INTO messages (message, board_id, created_at) VALUES ("' + message + '", ' + '"' + boardId + '", ' + '"' + createdAt + '")';
  connection.query(query, function(err, rows) {
    res.redirect('/boards/' + boardId);
  });
});

module.exports = router;
```

特殊なことはしていませんね。では実際にPOSTしてみましょう。

