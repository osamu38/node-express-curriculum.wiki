# Node.jsで詳細ページを作ってみよう

## 目次

  1. 
  1. Expressの基本
  1. Node.jsでの開発効率をあげるための便利なmodule、nodemon

## ほげほげ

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
  var query = 'SELECT *, DATE_FORMAT(created_at, \'%Y年%m月%d日 %k時%i分%s秒\') AS created_at FROM boards WHERE board_id = ' + boardId;
  connection.query(query, function(err, rows) {
    res.render('board', {
        board: rows[0]
    });
  });
});

router.post('/', function(req, res) {
  var boardId = req.params.board_id;
  var query = 'SELECT *, DATE_FORMAT(created_at, \'%Y年%m月%d日 %k時%i分%s秒\') AS created_at FROM boards WHERE board_id = ' + boardId;
  connection.query(query, function(err, rows) {
    res.redirect('/boards/' + boardId);
  });
});

module.exports = router;
```

`app.js`で`routes/boards.js`は'/boards'というURLに紐付けをしたと思いますが、今回`routes/boards.js`内の処理に`router.get('/:board_id', ...`とあります。これは`/boards/3`のURLにアクセスがきたときとなります。

そしてこの`:board_id`の取得方法が`req.params.board_id`です。フォームから送られた場合は`req.body.board_id`となりますので、間違えないようにしましょう。


次にViewファイルの作成をします。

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
    <ul class="main-list">
        <% messageList.forEach(function(messageItem) { %>
            <li class="main-list__item">
                <div class="message">
                    <p class="message__title"><%= messageItem.message %></p>
                    <p class="message__date"><%= messageItem.created_at %></p>
                </div>
            </li>
        <% }); %>
    </ul>
    <form action="/boards" method="post" class="board-form">
        <input type="text" name="message" class="input">
        <input type="hidden" name="board_id" value="<%= board.board_id %>">
        <button type="submit" class="submit">投稿</button>
    </form>
</div>
</body>
</html>
```




