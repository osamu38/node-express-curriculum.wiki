# ESLintでソースコードの品質を保とう

## 目次

* ESLintとは
* なぜESLintが必要なのか
* ESLintを導入してみよう
* ESLintを実行してみよう

## ESLintとは

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/eslint_top.png)

> ESLintは特定のスタイルガイドラインに準拠していない問題のパターンやコードを検索するために使用される静的解析の一種です。

ソースコードにルールから外れている記述があればエラーを出してくれるので、ソースコードの品質を上げつつもバグも減らせる、一石二鳥なツールです。

## なぜESLintが必要なのか

#### 僕が思うESLintが必要だと思うパターン

* どんな現場にも書き方のルールがある（そもそもルールが曖昧だったりする）
* 納期が厳しいとルールに則っていない記述が増える
* `// TODO あとで直す` ←直さない
* ルールを守らない人が増える
* カオス
* そろそろ直したいな。でもルールってなんだっけ。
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
  "extends": "airbnb"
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
  1:1   error    Unexpected var, use let or const instead                         no-var
  3:18  warning  Missing function expression name                                 func-names
  3:26  error    Missing space before function parentheses                        space-before-function-paren
  4:3   error    Unexpected var, use let or const instead                         no-var
  6:5   error    All 'var' declarations must be at the top of the function scope  vars-on-top
  6:5   error    Unexpected var, use let or const instead                         no-var
  6:17  error    Unexpected string concatenation                                  prefer-template
  7:29  warning  Missing function expression name                                 func-names
  7:29  error    Unexpected function expression                                   prefer-arrow-callback
  7:37  error    Missing space before function parentheses                        space-before-function-paren
  9:9   error    Assignment to function parameter 'res'                           no-param-reassign
  9:38  error    Infix operators must be spaced                                   space-infix-ops

✖ 194 problems (169 errors, 25 warnings)
```

### 194 problems だと...

全体的にlintをかけたので、エラーの数が多くなってしまいました。

次は`app.js`のみに対象を絞ってlintしてみましょう。


```
$ eslint app.js

/Users/osamu38/Desktop/work/node-test/app.js
   1:1   error    Unexpected var, use let or const instead   no-var
   2:1   error    Unexpected var, use let or const instead   no-var
   3:1   error    Unexpected var, use let or const instead   no-var
   4:1   error    Unexpected var, use let or const instead   no-var
   5:1   error    Unexpected var, use let or const instead   no-var
   6:1   error    Unexpected var, use let or const instead   no-var
   7:1   error    Unexpected var, use let or const instead   no-var
   9:1   error    Unexpected var, use let or const instead   no-var
  10:1   error    Unexpected var, use let or const instead   no-var
  11:1   error    Unexpected var, use let or const instead   no-var
  12:1   error    Unexpected var, use let or const instead   no-var
  13:1   error    Unexpected var, use let or const instead   no-var
  14:1   error    Unexpected var, use let or const instead   no-var
  16:1   error    Unexpected var, use let or const instead   no-var
  18:1   error    Unexpected var, use let or const instead   no-var
  29:31  error    A space is required after '{'              object-curly-spacing
  29:47  error    A space is required before '}'             object-curly-spacing
  35:26  error    Missing trailing comma                     comma-dangle
  46:9   warning  Missing function expression name           func-names
  46:9   error    Unexpected function expression             prefer-arrow-callback
  46:17  error    Missing space before function parentheses  space-before-function-paren
  47:3   error    Unexpected var, use let or const instead   no-var
  57:11  warning  Missing function expression name           func-names
  57:11  error    Unexpected function expression             prefer-arrow-callback
  57:19  error    Missing space before function parentheses  space-before-function-paren
  61:17  error    Missing trailing comma                     comma-dangle
  68:9   warning  Missing function expression name           func-names
  68:9   error    Unexpected function expression             prefer-arrow-callback
  68:17  error    Missing space before function parentheses  space-before-function-paren
  72:14  error    Missing trailing comma                     comma-dangle

✖ 30 problems (27 errors, 3 warnings)
```

それでも30個もエラーが出てしまいましたが、これを1つずつ解決していきましょう。

まず15個ぐらいが`Unexpected var, use let or const instead`というエラーが表示されています。

これは`var`なんか使わずに`let`か`const`使えよという意味です。

`app.js`を開いてください。

```JavaScript
var express = require('express');
var engine = require('ejs-locals');
var path = require('path');
var logger = require('morgan');
var cookieParser = require('cookie-parser');
var bodyParser = require('body-parser');
var session = require('express-session');

var routes = require('./routes/index');
var users = require('./routes/users');
var boards = require('./routes/boards');
var register = require('./routes/register');
var login = require('./routes/login');
var logout = require('./routes/logout');

var setUser = require('./setUser');

var app = express();
// 中略
```

見事に`var`しかありません。この変数は基本的に変更するものではないため、`const`に変更しましょう。

`app.js`を以下のように書き換えます。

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
  47:3   error    Unexpected var, use let or const instead   no-var
  57:11  warning  Missing function expression name           func-names
  57:11  error    Unexpected function expression             prefer-arrow-callback
  57:19  error    Missing space before function parentheses  space-before-function-paren
  61:17  error    Missing trailing comma                     comma-dangle
  68:9   warning  Missing function expression name           func-names
  68:9   error    Unexpected function expression             prefer-arrow-callback
  68:17  error    Missing space before function parentheses  space-before-function-paren
  72:14  error    Missing trailing comma                     comma-dangle

✖ 15 problems (12 errors, 3 warnings)
```

15個に減りましたね。ここからは1つずつ潰していきます。

次に`A space is required after '{'`と`A space is required before '}'`とあります。

これはオブジェクトを1行で書くときは`{ key: value }`と書きますが、`key`の左と`value`の右にスペースを空けてくれというエラーです。

なので`{key: value}`はNGです。

```JavaScript
// 中略
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({extended: false}));
app.use(cookieParser());
// 中略
```

なるほど、確かに左右にスペースが空いていませんね。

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

/Users/osamu38/Desktop/work/node-test/app.js
  35:26  error    Missing trailing comma                     comma-dangle
  46:9   warning  Missing function expression name           func-names
  46:9   error    Unexpected function expression             prefer-arrow-callback
  46:17  error    Missing space before function parentheses  space-before-function-paren
  47:3   error    Unexpected var, use let or const instead   no-var
  57:11  warning  Missing function expression name           func-names
  57:11  error    Unexpected function expression             prefer-arrow-callback
  57:19  error    Missing space before function parentheses  space-before-function-paren
  61:17  error    Missing trailing comma                     comma-dangle
  68:9   warning  Missing function expression name           func-names
  68:9   error    Unexpected function expression             prefer-arrow-callback
  68:17  error    Missing space before function parentheses  space-before-function-paren
  72:14  error    Missing trailing comma                     comma-dangle

✖ 13 problems (10 errors, 3 warnings)
```

2つ減りましたね。


