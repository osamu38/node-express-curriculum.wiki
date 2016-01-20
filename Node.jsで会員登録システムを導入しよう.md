# Node.jsで会員登録システムを導入しよう

## 目次

1. 会員登録システムを知ろう
1. データベースを会員登録用に変更しよう
1. 新規登録機能を実装しよう
1. ログイン機能を実装しよう
1. ログインしたユーザーを表示させてみよう
1. ボードとメッセージにユーザーを紐付けよう
1. ログアウト機能を実装しよう
1. 部品を共通化しよう（おまけ）

## 会員登録システムを知ろう

ついにきましたね！会員登録！

会員登録はそこまで複雑なシステムではありません。ただ**セッション**という機能は新しく覚える必要があります。

セッションはサーバーサイドで値を保持できる機能です。

クライアントのJavaScriptを使ってる場合、ページを超えての値の保持はできません。ですがサーバーサイドではセッションを使うことによって可能になります。

つまりセッションに値が保持されている場合はログイン状態。ない場合は非ログイン状態と判断することができます。

処理の流れは以下のようになります。

|ページ|HTML|Node.js|データベース|
|---|---|---|---|
|新規登録|ユーザー情報を入力しPOST|||
|新規登録||POSTされたデータをデータベースになげる||
|新規登録|||データベースにユーザー情報を追加|
|新規登録||ログインページにリダイレクト||
|ログイン|ユーザー情報を入力してPOST|||
|ログイン||POSTされたデータをデータベースになげる||
|ログイン|||データベースにユーザー情報があるか検索|
|ログイン||ある場合はセッションにユーザーIDを保存||
|ログイン||トップにリダイレクト||
|トップ||セッションにあるユーザーIDをデータベースになげる①||
|トップ|||データベースにユーザー情報があるか検索②|
|トップ||ある場合はViewにユーザー情報を渡す③||
|トップ|ユーザー情報をViewに表示④|||

このあとは違うページに遷移してもセッションにユーザーIDがあるので、①〜④の流れで動きます。

## データベースを会員登録用に変更しよう

会員登録システムを実装する上でユーザーの情報を保持する必要があるため、usersテーブルが必要になります。またそれに伴ってboardsテーブルとmessagesテーブルに`user_id`を紐付けてあげましょう。

### users

|カラム|型|長さ|符号ﾅｼ|ｾﾞﾛﾌｨﾙ|ﾊﾞｲﾅﾘ|ﾇﾙ許可|キー|デフォルト|追加情報|
|---|---|---|---|---|---|---|---|---|---|
|user_id|INT|11|false|false|false|false|PRI||auto_increment|
|user_name|VARCHAR|255|false|false|false|false|||None|
|email|VARCHAR|255|false|false|false|false|||None|
|password|VARCHAR|255|false|false|false|false|||None|
|created_at|DATETIME||false|false|false|false|||None|

### boards（user_idを追加）

|カラム|型|長さ|符号ﾅｼ|ｾﾞﾛﾌｨﾙ|ﾊﾞｲﾅﾘ|ﾇﾙ許可|キー|デフォルト|追加情報|
|---|---|---|---|---|---|---|---|---|---|
|user_id|INT|11|false|false|false|false|||None|

### messages（user_idを追加）

|カラム|型|長さ|符号ﾅｼ|ｾﾞﾛﾌｨﾙ|ﾊﾞｲﾅﾘ|ﾇﾙ許可|キー|デフォルト|追加情報|
|---|---|---|---|---|---|---|---|---|---|
|user_id|INT|11|false|false|false|false|||None|


## 新規登録機能を実装しよう

ではさっそく新規登録機能を実装しましょう。

`app.js`を以下のように書き換えます。

```JavaScript
// 中略
var boards = require('./routes/boards');
var register = require('./routes/register'); // 追加

var app = express();
// 中略



// 中略
app.use('/boards', boards);
app.use('/register', register); // 追加

// catch 404 and forward to error handler
app.use(function(req, res, next) {
// 中略
```

`routes/register.js`を作成します。

```JavaScript
var express = require('express');
var router = express.Router();
var moment = require('moment');
var connection = require('../mysqlConnection');

router.get('/', function(req, res, next) {
  res.render('register', {
    title: '新規会員登録'
  });
});

router.post('/', function(req, res, next) {
  var userName = req.body.user_name;
  var email = req.body.email;
  var password = req.body.password;
  var createdAt = moment().format('YYYY-MM-DD HH:mm:ss');
  var query = 'INSERT INTO users (user_name, email, password, created_at) VALUES ("' + userName + '", ' + '"' + email + '", ' + '"' + password + '", ' + '"' + createdAt + '")';
  connection.query(query, function(err, rows) {
    res.redirect('/login');
  });
});

module.exports = router;
```

ここも特別なことをしていませんね。最後に`/login`にリダイレクトしていますが、まだ作っていないのでエラー画面が出ると思いますが、気にしないでください。

このままの処理でも大丈夫のように思えるのですが、同じメールアドレスで複数のアカウントを作ることが可能になってしまいます。そのため同じメールアドレスがある場合に登録できない処理を追加しましょう。

`routes/register.js`を以下のように書き換えます。

```JavaScript
// 中略
router.post('/', function(req, res, next) {
  var userName = req.body.user_name;
  var email = req.body.email;
  var password = req.body.password;
  var createdAt = moment().format('YYYY-MM-DD HH:mm:ss');
  var emailExistsQuery = 'SELECT * FROM users WHERE email = "' + email + '" LIMIT 1'; // 追加
  var registerQuery = 'INSERT INTO users (user_name, email, password, created_at) VALUES ("' + userName + '", ' + '"' + email + '", ' + '"' + password + '", ' + '"' + createdAt + '")'; // 変更
  connection.query(emailExistsQuery, function(err, email) {
    var emailExists = email.length === 1;
    if (emailExists) {
      res.render('register', {
        title: '新規会員登録',
        emailExists: '既に登録されているメールアドレスです'
      });
    } else {
      connection.query(registerQuery, function(err, rows) {
        res.redirect('/login');
      });
    }
  });
});
// 中略
```

`var emailExistsQuery = 'SELECT * FROM users WHERE email = "' + email + '" LIMIT 1';`

これはPOSTされたメールアドレスと一致するユーザー情報を1件返すクエリーです。

そして次の行で`var emailExists = email.length === 1;`とありますが、`email`の配列の要素が1件ある（既に同じメールアドレスが存在する）場合に`emailExists`は`true`になり、そうでない（同じメールアドレスが存在しない）場合は`false`になります。

つまりこの下のif文は

**既に同じメールアドレスが存在する場合**

```JavaScript
      res.render('register', {
        title: '新規会員登録',
        emailExists: '既に登録されているメールアドレスです'
      });
```

**同じメールアドレスが存在しない場合**

```JavaScript
      connection.query(registerQuery, function(err, rows) {
        res.redirect('/login');
      });
```

といったように処理を分けています。

これでメールアドレスの重複チェックが完了しました。ではViewファイルの実装をやりましょう。

`views/register.ejs`を作成します。

```HTML
<!DOCTYPE html>
<html>
<head>
<title<%= title %></title>
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="format-detection" content="telephone=no">
<link rel='stylesheet' href='/stylesheets/style.css'>
</head>
<body>
<div class="wrapper">
    <p class="main-title"><%= title %></p>
    <form action="/register" method="post" class="board-form">
        <span class="label">ユーザー名</span><input type="text" name="user_name" class="input" required><br>
        <br>
        <span class="label">Eメール</span><input type="email" name="email" class="input" required><br>
        <br>
        <span class="label">パスワード</span><input type="password" name="password" class="input" required><br>
        <br>
        <button type="submit" class="submit">新規会員登録</button>
    </form>
    <% if (typeof emailExists !== 'undefined') { %>
        <p class="error"><%= emailExists %></p>
    <% } %>
    <a href="/" class="btn">トップへもどる</a>
</div>
</body>
</html>
```

View画面もこれで完了。ではさっそく`/register`にアクセスして、ユーザー登録してみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/register.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/register_finished.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/user_record.png)

無事ユーザー登録完了できましたね！

では次に既に登録しているメールアドレスと同じアドレスで登録してみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/register_finished.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/fail_register.png)

うんうん。警告がちゃんとされていますね！これで会員登録の実装は完了です。この調子でログイン機能を実装しましょう。

## ログイン機能を実装しよう

ログイン機能を実装する前にNode.jsでセッションを利用するためのmodule、`express-session`を導入しましょう。

```
$ npm install express-session --save
```

`app.js`を以下のように書き換えます。

```JavaScript
// 中略
var bodyParser = require('body-parser');
var session = require('express-session'); // 追加

var routes = require('./routes/index');
var users = require('./routes/users');
var boards = require('./routes/boards');
var register = require('./routes/register');
var login = require('./routes/login');　// 追加

var app = express();
// 中略



// 中略
app.use(express.static(path.join(__dirname, 'public')));
app.use(session({
  secret: 'keyboard cat',
  resave: false,
  saveUninitialized: true
}));

app.use('/', routes);
app.use('/users', users);
app.use('/boards', boards);
app.use('/register', register);
app.use('/login', login); // 追加

// catch 404 and forward to error handler
app.use(function(req, res, next) {
// 中略
```

ここではセッションが使えるように`app.js`に色々と設定していますが（ついでにログインページのルーティングも設定しています）、何を設定しているかは今説明しても少し難しいので、特に説明しません。

知りたい人は<a href="https://github.com/expressjs/session">ここ</a>を見てください。

`routes/login.js`を作成します。

```JavaScript
var express = require('express');
var router = express.Router();
var connection = require('../mysqlConnection');

router.get('/', function(req, res, next) {
  if (req.session.user_id) {
    res.redirect('/');
  } else {
    res.render('login', {
      title: 'ログイン'
    });
  }
});

router.post('/', function(req, res, next) {
  var email = req.body.email;
  var password = req.body.password;
  var query = 'SELECT user_id FROM users WHERE email = "' + email + '" AND password = "' + password + '" LIMIT 1';
  connection.query(query, function(err, rows) {
    var userId = rows.length? rows[0].user_id: false;
    if (userId) {
      req.session.user_id = userId;
      res.redirect('/');
    } else {
      res.render('login', {
        title: 'ログイン',
        noUser: 'メールアドレスとパスワードが一致するユーザーはいません'
      });
    }
  });
});

module.exports = router;
```

まず先にPOSTの処理から説明していきます。

`var query = 'SELECT user_id FROM users WHERE email = "' + email + '" AND password = "' + password + '" LIMIT 1';`

今回のqueryはEメールとパスワードが一致しているユーザーを1件だけ返すSQLです。

`var userId = rows.length? rows[0].user_id: false;`

`userId`という変数にユーザーのユーザーのデータが返ってきた場合のみ`user_id`を代入しており、データが返ってこない（該当するユーザーが存在しない）場合は`false`を代入しています。

なので次のif文の条件式では

**該当するユーザーがいる場合**

```JavaScript
      req.session.user_id = userId;
      res.redirect('/');
```

ここでは`'/'`にリダイレクトする前にセッションにユーザーIDを保存しています。←**超重要**

**該当するユーザーがいない場合**

```JavaScript
      res.render('login', {
        title: 'ログイン',
        noUser: 'メールアドレスとパスワードが一致するユーザーはいません'
      });
```

ここでは、Viewファイルに対してエラー用の文言を渡しています。

次にGETの処理を説明します。

ログインページは既にログインしているユーザーが来るページではありません。そのため既にログインしている（`req.session.user_id`がある）ユーザーは`/`にリダイレクトするような処理を入れています。

ログインするためのロジックはこれで完了したので、次にViewの実装をしましょう。

`views/login.ejs`を作成します。

```HTML
<!DOCTYPE html>
<html>
<head>
<title><% title %></title>
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="format-detection" content="telephone=no">
<link rel='stylesheet' href='/stylesheets/style.css'>
</head>
<body>
<div class="wrapper">
    <p class="main-title"><%= title %></p>
    <form action="/login" method="post" class="board-form">
        <span class="label">Eメール</span><input type="email" name="email" class="input" required><br>
        <br>
        <span class="label">パスワード</span><input type="password" name="password" class="input" required><br>
        <br>
        <button type="submit" class="submit">ログイン</button>
    </form>
    <% if (typeof noUser !== 'undefined') { %>
        <p class="error"><%= noUser %></p>
    <% } %>
    <a href="/" class="btn">トップへもどる</a>
</div>
</body>
</html>
```

基本的にはいつも通りですが、if文の書き方が少しだけ特殊です。

まぁこんな風に書けばいいのかーぐらいに思っておいてください。

ではさっそくViewができたので`localhost:3000/login`にアクセスしてみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/login.png)

画面の方は大丈夫そうですね！

ではさっそくログインしてみます。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/login_2.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/new_design.png)

うまく`/`にリダイレクトされていますね。この状態で`/login`にアクセスしても`/`にリダイレクトされると思うので試してみてください。

では次にメールアドレスを異なったものを入力してPOSTしてみます。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/login_3.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/login_4.png)

うんうん。エラー用の文言がちゃんと表示されているのがわかると思います。

## ログインしたユーザーを表示させてみよう

ここまで確認ができたのでトップページが表示される前に`user_id`をもとにユーザー名をトップに表示させる処理を導入したいと思います。

`app.js`を以下のように書き換えます。

```JavaScript
// 中略
var login = require('./routes/login');

var setUser = require('./setUser'); // 追加

var app = express();
// 中略



// 中略
}));

app.use('/', setUser, routes); // 変更
app.use('/users', users);
app.use('/boards', setUser, boards); // 変更
app.use('/register', register);
// 中略
```

`app.use('/', setUser, routes);`

`routes`の前に`setUser`が渡されていますね。こうすることによって`routes`の処理が実行される前に`setUser`を実行します。

`boards`でも同様に`setUser`を渡しておきます。

`setUser.js`を作成します。

```JavaScript
var connection = require('./mysqlConnection');

module.exports = function(req, res, next) {
  var userId = req.session.user_id;
  if (userId) {
    var query = 'SELECT user_id, user_name FROM users WHERE user_id = ' + userId;
    connection.query(query, function(err, rows) {
      if (!err) {
        res.locals.user = rows.length? rows[0]: false;
      }
    });
  }
  next();
};
```

ここではセッションに`user_id`がセットされているか確認します。

セッションに`user_id`がある場合は`user_id`をもとにユーザーの情報を取得してViewファイルに対して値を渡します。

ここで`res.locals.user = ~`という処理がありますが、これは今まで`res.render('index', { user: user });`のようにViewファイルに値を渡していましたが、実はこのように渡すことも可能です。

セッションに`user_id`がない場合は何もしません。

最後に`next();`で次の処理（`routes`や`boards`）にいきます。

`views/index.ejs`を以下のように書き換えます。

```HTML
<!-- 中略 -->
    </ul>
    <% if (typeof user !== 'undefined') { %>
        <span class="login-user"><%= user.user_name %>さんとしてログインしています</span>
    <% } %>
</div>
<!-- 中略 -->
```

`views/board.ejs`を以下のように書き換えます。

```HTML
<!-- 中略 -->
    <a href="/" class="btn">トップへもどる</a>
    <% if (typeof user !== 'undefined') { %>
        <span class="login-user"><%= user.user_name %>さんとしてログインしています</span>
    <% } %>
</div>
<!-- 中略 -->
```

ではViewファイルも対応したので、ログインした状態で`/`や`/boards`にアクセスしてみましょう。

![](https://raw.githubusercontent.com/osamu38/node-express-curriculum/master/images/login_index.png)
![](https://raw.githubusercontent.com/osamu38/node-express-curriculum/master/images/login_board.png)

右下にログインしてるユーザーが表示されていますね。今までではログインしている状態を見た目でわからなかったですが、このように表示されているとわかりやすいですね。

これで会員登録の機能自体は完了ですが、ボードやメッセージにも誰が投稿してるかを紐付けてみましょう。

## ボードとメッセージにユーザーを紐付けよう

`routes/index.js`を以下のように書き換えます。

```JavaScript
  // 中略
  var title = req.body.title;
  var userId = req.session.user_id? req.session.user_id: 0; // 追加
  var createdAt = moment().format('YYYY-MM-DD HH:mm:ss');
  var query = 'INSERT INTO boards (user_id, title, created_at) VALUES ("' + userId + '", ' + '"' +  title + '", ' + '"' + createdAt + '")'; // 変更
  connection.query(query, function(err, rows) {
  // 中略
```

ログインしているユーザーはsessionにユーザーIDを保持しているため、`req.session.user_id`で取得できます。ログインしていない場合は`0`を代入しています。`userId`はデータベースに入れるのでクエリーも修正しています。

ではさっそくログインしている状態で投稿してみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/index_login_post.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/index_login_post_2.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/login_user_post_board.png)

4回目の投稿の`user_id`に`1`がセットされていますね。これでボードにユーザーIDを紐付けられました。

ではこの`user_id`をもとにユーザ名を取得し、ボードにユーザー名を表示させましょう。

`routes/index.js`を以下のように書き換えます。

```JavaScript
// 中略
router.get('/', function(req, res) {
  var query = 'SELECT B.board_id, B.user_id, B.title, ifnull(U.user_name, \'名無し\') AS user_name, DATE_FORMAT(B.created_at, \'%Y年%m月%d日 %k時%i分%s秒\') AS created_at FROM boards B LEFT OUTER JOIN users U ON B.user_id = U.user_id ORDER BY B.created_at DESC'; // 変更
  connection.query(query, function(err, rows) {
  // 中略
```

少し長いクエリーになってしまいましたが、ここでは2つのテーブル（`boards`と`users`）を`user_id`をもとに紐付ける処理を記述してあります。

またログインされていない状態での投稿は`user_id`が`0`になるため、紐付けられるユーザーアカウントは存在しません。そのため`user_name`が`null`になってしまうので、MySQLの`ifnull`を使って、`null`の場合は「名無し」に変更するような処理をしています。

これでユーザー名が取得できたのでViewファイルで変更しましょう。

`views/index.ejs`を以下のように書き換えます。

```HTML
                    <!-- 中略 -->
                    <p class="board__title"><%= boardItem.title %></p>
                    <p class="board__date"><%= boardItem.user_name %> <%= boardItem.created_at %></p><!-- 変更 --> 
                </a>
　　　　　　　　　<!-- 中略 -->
```

この状態で`/`にアクセスすると...

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/index_login_user_name.png)

ボード作成者の名前が表示されていますね。では次にメッセージに`user_id`を紐付けてみましょう。この処理はボードに`user_id`を紐付ける作業とほぼ同じなので説明は省きます。

`views/board.ejs`を以下のように書き換えます。

```HTML
                          <!-- 中略 -->
                          <p class="message__title"><%= messageItem.message %></p>
                          <p class="message__date"><%= messageItem.user_name %> <%= messageItem.created_at %></p><!-- 変更 -->
                      </div>
                      <!-- 中略 -->
```

`routes/boards.js`を以下のように書き換えます。

```JavaScript
  // 中略
  var getBoardQuery = 'SELECT * FROM boards WHERE board_id = ' + boardId;
  var getMessagesQuery = 'SELECT M.message, ifnull(U.user_name, \'名無し\') AS user_name, DATE_FORMAT(M.created_at, \'%Y年%m月%d日 %k時%i分%s秒\') AS created_at FROM messages M LEFT OUTER JOIN users U ON M.user_id = U.user_id WHERE M.board_id = ' + boardId + ' ORDER BY M.created_at ASC'; // 変更
  connection.query(getBoardQuery, function(err, board) {
  // 中略



  // 中略
  var boardId = req.body.board_id;
  var userId = req.session.user_id? req.session.user_id: 0; // 追加
  var createdAt = moment().format('YYYY-MM-DD HH:mm:ss');
  var query = 'INSERT INTO messages (message, board_id, user_id, created_at) VALUES ("' + message + '", ' + '"' + boardId + '", ' + '"' + userId + '", ' + '"' + createdAt + '")'; // 変更
  connection.query(query, function(err, rows) {
  // 中略
```

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/board_login_post.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/board_login_post_2.png)
![](https://github.com/osamu38/node-express-curriculum/blob/master/images/login_user_post_message.png)

## ログアウト機能を実装しよう

ログアウト機能は非常に簡単です。ただセッションを破棄すればいいだけです。

`app.js`を以下のように書き換えます。

```JavaScript
// 中略
var login = require('./routes/login');
var logout = require('./routes/logout'); // 追加

var setUser = require('./setUser');
// 中略



// 中略
app.use('/login', login);
app.use('/logout', logout); // 追加

// catch 404 and forward to error handler
app.use(function(req, res, next) {
// 中略
```

`routes/logout.js`を作成します。

```JavaScript
var express = require('express');
var router = express.Router();

router.get('/', function(req, res, next) {
  req.session.destroy();
  res.redirect('/login');
});

module.exports = router;
```

ロジックはこれだけです。`/logout`にアクセスすると`req.session.destroy();`でセッションを破棄するので、ログアウトされている状態になります。

このようにして会員登録機能は実装されているというのがわかったでしょうか？ちなみにサーバーを再起動するとセッションが消えてしまうので、注意しましょう！

## 部品を共通化しよう（おまけ）

ここまで作ったらあとは会員登録やログインなどのページへのリンクを設定します。ですが`views/index.ejs`や`views/board.ejs`、また違うページのすべてにリンクを設定するのは手間がかかります。

なのでそういった部品を共通化するためのモジュール、<a href="https://github.com/RandomEtc/ejs-locals" target="_blank">ejs-locals</a>を導入してみましょう。

```
$ npm install ejs-locals --save
```

`views/layout.ejs`を作成します

```HTML
<!DOCTYPE html>
<html>
<head>
<title><%= title %></title>
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="format-detection" content="telephone=no">
<link rel='stylesheet' href='/stylesheets/style.css'>
</head>
<body>
<div class="wrapper">
    <%- body -%>
    <% if (typeof user !== 'undefined') { %>
        <a href="/logout" class="btn">ログアウト</a>
    <% } else { %>
        <a href="/register" class="btn">会員登録</a>
        <a href="/login" class="btn">ログイン</a>
    <% } %>
</div>
</body>
</html>
```

それに伴って作ったejsファイルを一通り変更します。

`views/index.ejs`を以下のように書き換えます。

```HTML
    <% layout('layout') %>
    <form action="/" method="post" class="board-form">
        タイトル: <input type="text" name="title" class="input" required><br>
        <br>
        <input type="hidden" name="user_id" class="input" value="<% if (typeof user !== 'undefined') { %><%= user.user_id%><% } %>">
        <button type="submit" class="submit">ボード作成</button>
    </form>
    <ul class="main-list">
        <% boardList.forEach(function(boardItem) { %>
            <li class="main-list__item">
                <a href="/boards/<%= boardItem.board_id %>" class="board">
                    <p class="board__title"><%= boardItem.title %></p>
                    <p class="board__date"><%= boardItem.user_name %> <%= boardItem.created_at %></p>
                </a>
            </li>
        <% }); %>
    </ul>
    <% if (typeof user !== 'undefined') { %>
        <span class="login-user"><%= user.user_name %>さんとしてログインしています</span>
    <% } %>
```

`views/board.ejs`を以下のように書き換えます。

```HTML
    <% layout('layout') %>
    <p class="main-title"><%= board.title %></p>
    <% if (messageList.length) { %>
      <div class="white-bg">
          <ul class="main-list">
              <% messageList.forEach(function(messageItem) { %>
                  <li class="main-list__item">
                      <div class="message">
                          <p class="message__title"><%= messageItem.message %></p>
                          <p class="message__date"><%= messageItem.user_name %> <%= messageItem.created_at %></p>
                      </div>
                  </li>
              <% }); %>
          </ul>
      </div>
    <% } %>
    <form action="/boards" method="post" class="board-form">
        <input type="text" name="message" class="input" required>
        <input type="hidden" name="board_id" value="<%= board.board_id %>">
        <input type="hidden" name="user_id" class="input" value="<% if (typeof user !== 'undefined') { %><%= user.user_id%><% } %>">
        <button type="submit" class="submit">投稿</button>
    </form>
    <% if (typeof user !== 'undefined') { %>
        <span class="login-user"><%= user.user_name %>さんとしてログインしています</span>
    <% } %>
    <a href="/" class="btn">トップへもどる</a>
```

`views/register.ejs`を以下のように書き換えます。

```HTML
    <% layout('layout') %>
    <p class="main-title">新規会員登録</p>
    <form action="/register" method="post" class="board-form">
        <span class="label">ユーザー名</span><input type="text" name="user_name" class="input" required><br>
        <br>
        <span class="label">Eメール</span><input type="email" name="email" class="input" required><br>
        <br>
        <span class="label">パスワード</span><input type="password" name="password" class="input" required><br>
        <br>
        <button type="submit" class="submit">新規会員登録</button>
    </form>
    <% if (typeof emailExists !== 'undefined') { %>
        <p class="error"><%= emailExists %></p>
    <% } %>
    <a href="/" class="btn">トップへもどる</a>
```

`views/login.ejs`を以下のように書き換えます。

```HTML
    <% layout('layout') %>
    <p class="main-title">ログイン</p>
    <form action="/login" method="post" class="board-form">
        <span class="label">Eメール</span><input type="email" name="email" class="input" required><br>
        <br>
        <span class="label">パスワード</span><input type="password" name="password" class="input" required><br>
        <br>
        <button type="submit" class="submit">ログイン</button>
    </form>
    <% if (typeof noUser !== 'undefined') { %>
        <p class="error"><%= noUser %></p>
    <% } %>
    <a href="/" class="btn">トップへもどる</a>
```
