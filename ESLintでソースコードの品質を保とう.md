# ESLintでソースコードの品質を保とう

## 目次

* ESLintとは
* なぜESLintが必要なのか
* ESLintを導入してみよう
* ESLintを実行してみよう

## ESLintとは

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/eslint_top.png)

> ESLintは特定のスタイルガイドラインに準拠していない問題のパターンやコードを検索するために使用される静的解析の一種です。

ソースコードの中でルールから外れている記述があればエラーを出してくれるので、ソースコードの品質を上げつつもバグも減らせる、一石二鳥なツールです。

## なぜESLintが必要なのか

#### 僕が思うESLintが必要だと思うパターン

* どんな現場にも書き方のルールがある（そもそもルールが曖昧だったりする）
* 納期が厳しいとルールに則っていない記述が増える
* `// TODO あとで直す` ←直さない
* ルールを守らない人が増える
* カオス
* そろそろ直したいな。でもルールってなんだっけ
* そうだ！ESLintだ！←いまここ

ESLintはこのような負の連鎖をなくそうという試みです。

## ESLintを導入してみよう

ESLintの利点として「自分でルールを作る」ことができるのですが、自分でルールを作るのは面倒なので、<a href="https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb" target="_blank">airbnb</a>のルールを使ってみます。

```
$ npm install -g eslint eslint-config-airbnb eslint-plugin-react
```

`.eslintrc`を作成します。

```JSON
{
  "extends": "airbnb",
  "env": {
    "browser": true,
    "node": true
  },
  "rules": {
    "func-names": 0,
    "comma-dangle": 0,
    "space-before-function-paren": 0,
    "new-cap": 0
  }
}
```

これだけで準備は完了です。

## ESLintを実行してみよう

ではさっそく実行してみましょう。

```
$ eslint ./

.
.
.

/Users/osamu38/Desktop/work/node-test/setUser.js
  1:1   error  Unexpected var, use let or const instead                         no-var
  4:3   error  Unexpected var, use let or const instead                         no-var
  6:5   error  All 'var' declarations must be at the top of the function scope  vars-on-top
  6:5   error  Unexpected var, use let or const instead                         no-var
  6:17  error  Unexpected string concatenation                                  prefer-template
  7:29  error  Unexpected function expression                                   prefer-arrow-callback
  9:9   error  Assignment to function parameter 'res'                           no-param-reassign
  9:38  error  Infix operators must be spaced                                   space-infix-ops

✖ 124 problems (124 errors, 0 warnings)
```

### 124 problems だと...

全体的にlintをかけたので、エラーの数が多くなってしまいました。

では次に一番エラーの多かった`routes/boards.js`のみに対象を絞ってlintしてみましょう。


```
$ eslint routes/boards.js

/Users/osamu38/Desktop/work/node-test/routes/boards.js
   1:1   error  Unexpected var, use let or const instead        no-var
   2:1   error  Unexpected var, use let or const instead        no-var
   3:1   error  Unexpected var, use let or const instead        no-var
   4:1   error  Unexpected var, use let or const instead        no-var
   5:1   error  Unexpected var, use let or const instead        no-var
   6:1   error  Unexpected var, use let or const instead        no-var
   7:1   error  Unexpected var, use let or const instead        no-var
  14:26  error  Unexpected function expression                  prefer-arrow-callback
  15:3   error  Unexpected var, use let or const instead        no-var
  16:3   error  Unexpected var, use let or const instead        no-var
  16:23  error  Unexpected string concatenation                 prefer-template
  17:1   error  Line 17 exceeds the maximum line length of 100  max-len
  17:3   error  Unexpected var, use let or const instead        no-var
  17:26  error  Unexpected string concatenation                 prefer-template
  18:35  error  Unexpected function expression                  prefer-arrow-callback
  19:40  error  Unexpected function expression                  prefer-arrow-callback
  19:49  error  'err' is already declared in the upper scope    no-shadow
  29:56  error  Unexpected function expression                  prefer-arrow-callback
  30:3   error  Unexpected var, use let or const instead        no-var
  31:3   error  Unexpected var, use let or const instead        no-var
  32:3   error  Unexpected var, use let or const instead        no-var
  33:3   error  Unexpected var, use let or const instead        no-var
  33:35  error  Infix operators must be spaced                  space-infix-ops
  34:3   error  Unexpected var, use let or const instead        no-var
  35:36  error  Unexpected function expression                  prefer-arrow-callback
  36:5   error  Unexpected var, use let or const instead        no-var
  37:1   error  Line 37 exceeds the maximum line length of 100  max-len
  37:5   error  Unexpected var, use let or const instead        no-var
  37:17  error  Unexpected string concatenation                 prefer-template
  38:29  error  Unexpected function expression                  prefer-arrow-callback
  38:43  error  'rows' is defined but never used                no-unused-vars
  39:20  error  Unexpected string concatenation                 prefer-template

✖ 32 problems (32 errors, 0 warnings)
```

それでも32個もエラーが出てしまいましたが、これを1つずつ解決していきましょう。

16個が`Unexpected var, use let or const instead`というエラーが表示されています。

これは`var`なんか使わずに`let`か`const`使えよという意味です。

`routes/boards.js`を開いてください。

```JavaScript
var express = require('express');
var router = express.Router();
var moment = require('moment');
var multer = require('multer');
var connection = require('../mysqlConnection');
var upload = multer({ dest: './public/images/uploads/' });
var cloudinary = require('cloudinary');
cloudinary.config({
  cloud_name: '[CLOUD_NAME]',
  api_key: '[API_KEY]',
  api_secret: '[API_SECRET]'
});

router.get('/:board_id', function(req, res) {
  var boardId = req.params.board_id;
  var getBoardQuery = 'SELECT * FROM boards WHERE board_id = ' + boardId;
  var getMessagesQuery = 'SELECT M.message, M.image_path, ifnull(U.user_name, \'名無し\') AS user_name, DATE_FORMAT(M.created_at, \'%Y年%m月%d日 %k時%i分%s秒\') AS created_at FROM messages M LEFT OUTER JOIN users U ON M.user_id = U.user_id WHERE M.board_id = ' + boardId + ' ORDER BY M.created_at ASC';
  connection.query(getBoardQuery, function(err, board) {
    connection.query(getMessagesQuery, function(err, messages) {
      res.render('board', {
        title: board[0].title,
        board: board[0],
        messageList: messages
      });
    });
  });
});

router.post('/:board_id', upload.single('image_file'), function(req, res) {
  var path = req.file.path;
  var message = req.body.message;
  var boardId = req.params.board_id;
  var userId = req.session.user_id? req.session.user_id: 0;
  var createdAt = moment().format('YYYY-MM-DD HH:mm:ss');
  cloudinary.uploader.upload(path, function(result) {
    var imagePath = result.url;
    var query = 'INSERT INTO messages (image_path, message, board_id, user_id, created_at) VALUES ("' + imagePath + '", ' + '"' + message + '", ' + '"' + boardId + '", ' + '"' + userId + '", ' + '"' + createdAt + '")';
    connection.query(query, function(err, rows) {
      res.redirect('/boards/' + boardId);
    });
  });
});

module.exports = router;
```

確かに`var`しかありません。この変数は基本的に変更するものではないため、`const`に変更しましょう。

`routes/boards.js`を以下のように書き換えます。

```JavaScript
const express = require('express');
const engine = require('ejs-locals');
const path = require('path');
const logger = require('morgan');
const cookieParser = require('cookie-parser');
const bodyParser = require('body-parser');
const session = require('express-session');

const routes = require('./routes/index');
const users = require('./routes/users');
const boards = require('./routes/boards');
const register = require('./routes/register');
const login = require('./routes/login');
const logout = require('./routes/logout');

const setUser = require('./setUser');

const app = express();
// 中略



// 中略
app.use(function(req, res, next) {
  const err = new Error('Not Found');
  err.status = 404;
// 中略
```

変更したのでもう一度lintしてみましょう。

```
$ eslint app.js

/Users/osamu38/Desktop/work/node-test/app.js
  29:31  error    A space is required after '{'              object-curly-spacing
  29:47  error    A space is required before '}'             object-curly-spacing
  35:26  error    Missing trailing comma                     comma-dangle
  46:9   warning  Missing function expression name           func-names
  46:9   error    Unexpected function expression             prefer-arrow-callback
  46:17  error    Missing space before function parentheses  space-before-function-paren
  57:11  warning  Missing function expression name           func-names
  57:11  error    Unexpected function expression             prefer-arrow-callback
  57:19  error    Missing space before function parentheses  space-before-function-paren
  61:17  error    Missing trailing comma                     comma-dangle
  68:9   warning  Missing function expression name           func-names
  68:9   error    Unexpected function expression             prefer-arrow-callback
  68:17  error    Missing space before function parentheses  space-before-function-paren
  72:14  error    Missing trailing comma                     comma-dangle

✖ 14 problems (11 errors, 3 warnings)
```

14個に減りましたね。ここからは1つずつ潰していきます。

次に`A space is required after '{'`と`A space is required before '}'`というエラーが表示されています。

これはオブジェクトを1行で書くときは`{ key: value }`と書きますが、`key`の左と`value`の右にスペースを空けてくれというエラーです。

なので`{key: value}`はNGです。

```JavaScript
// 中略
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({extended: false}));
app.use(cookieParser());
// 中略
```

確かに左右にスペースが空いていませんね。

`app.js`を以下のように書き換えます。

```JavaScript
// 中略
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false }));
app.use(cookieParser());
// 中略
```

変更したのでもう一度lintしてみましょう。

```
$ eslint app.js

.
.
.

✖ 12 problems (9 errors, 3 warnings)
```

2つ減りましたね。