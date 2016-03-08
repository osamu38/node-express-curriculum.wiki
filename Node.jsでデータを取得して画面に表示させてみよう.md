# Node.jsでデータベースからデータを取得して表示させてみよう

## 目次

  * 投稿されたデータを取得してみよう
  * 取得したデータを表示させてみよう
  * 見栄えが寂しいのでスタイルを当ててみよう

## 投稿されたデータを取得してみよう

前回の課題でフォームからリクエストを送り、サーバーサイドからデータベースにデータの挿入をするところまではできるようになったので、今回はデータの取得をしてみたいと思います。

`routes/index.js`を以下のように書き換えます。

```JavaScript
// 中略
router.get('/', function(req, res, next) {
  var query = 'SELECT *, DATE_FORMAT(created_at, \'%Y年%m月%d日 %k時%i分%s秒\') AS created_at FROM boards';
  connection.query(query, function(err, rows) {
    console.log(rows);
    res.render('index', { title: 'Express' });
  });
});
// 中略
```

このソースコードに変更したあとに`/`にアクセスし、ターミナルを見ると...

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/rows.png)

ちゃんとデータが取得できていますね！このデータをViewに渡してあげましょう。

`routes/index.js`を以下のように書き換えます。

```JavaScript
// 中略
router.get('/', function(req, res, next) {
  var query = 'SELECT *, DATE_FORMAT(created_at, \'%Y年%m月%d日 %k時%i分%s秒\') AS created_at FROM boards';
  connection.query(query, function(err, rows) {
    res.render('index', {
      title: 'はじめてのNode.js',
      boardList: rows
    });
  });
});
// 中略
```

これは簡単ですね！`title`と同じような感じで、`boardList`というkeyで`rows`を渡してあげれば完了です。`title`も`Express`から`はじめてのNode.js`に変更しましょう。

## 取得したデータを表示させてみよう

データも取得してViewに渡せたので、View側で取得した値を展開しましょう。`views/index.ejs`を編集します。

`views/index.ejs`を以下のように書き換えます。

```HTML
    <!-- 中略 -->
    </form>
    <ul class="main-list">
        <% boardList.forEach(function(boardItem) { %>
            <li class="main-list__item">
                <div class="board">
                    <p class="board__title"><%= boardItem.title %></p>
                    <p class="board__date"><%= boardItem.created_at %></p>
                </div>
            </li>
        <% }); %>
    </ul>
</div>
<!-- 中略 -->
```

前にも説明した通り、今回はEJSというtemplate engineを使っています。

EJSではView側に配列が渡された場合に配列の`forEach(function() {});`というメソッドを使って展開していきます。forEach内のcallback関数の第一引数には配列内のオブジェクトがひとつずつ入っています。

今回の場合だと`boardList`という配列をひとつずつ`boardItem`というオブジェクトに展開しています。あとは内部で`<%= boardItem.title %>`や`<%= boardItem.created_at %>`のようにアクセスすればいいだけです。

では`/`にアクセスすると...

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/list_view.png)

ちゃんとリストが表示されているのがわかると思います。これでデータベースから取得したデータをViewに表示することができましたね！

## 見栄えが寂しいのでスタイルを当ててみよう

`public/stylesheets/style.css`を以下のように書き換えます。

```CSS
/* http://meyerweb.com/eric/tools/css/reset/
   v2.0 | 20110126
   License: none (public domain)
*/

html, body, div, span, applet, object, iframe,
h1, h2, h3, h4, h5, h6, p, blockquote, pre,
a, abbr, acronym, address, big, cite, code,
del, dfn, em, img, ins, kbd, q, s, samp,
small, strike, strong, sub, sup, tt, var,
b, u, i, center,
dl, dt, dd, ol, ul, li,
fieldset, form, label, legend,
table, caption, tbody, tfoot, thead, tr, th, td,
article, aside, canvas, details, embed,
figure, figcaption, footer, header, hgroup,
menu, nav, output, ruby, section, summary,
time, mark, audio, video {
	margin: 0;
	padding: 0;
	border: 0;
	font-size: 100%;
	font: inherit;
	vertical-align: baseline;
}
/* HTML5 display-role reset for older browsers */
article, aside, details, figcaption, figure,
footer, header, hgroup, menu, nav, section {
	display: block;
}
body {
	line-height: 1;
}
ol, ul {
	list-style: none;
}
blockquote, q {
	quotes: none;
}
blockquote:before, blockquote:after,
q:before, q:after {
	content: '';
	content: none;
}
table {
	border-collapse: collapse;
	border-spacing: 0;
}

/*
   Base
*/

html {
    min-height: 100%;
    -webkit-text-size-adjust: 100%;
}
body {
    position: relative;
    min-height: 100%;
    font-size: 14px;
    color: #333;
    line-height: 1.3;
    word-wrap: break-word;
    font-family: YuGothic, '游ゴシック', 'Hiragino Kaku Gothic ProN', Meiryo, sans-serif;
	background-color: #fafafa;
}
a {
    color: inherit;
    text-decoration: none;
}
img {
    vertical-align: middle;
    -webkit-touch-callout: none;
}
ol, ul, li { list-style: none; }
span, i { display: inline-block; }
input, textarea, button {
    margin: 0;
    padding: 0;
    outline: none;
    border: none;
    background-color: inherit;
    color: inherit;
    -webkit-appearance: none;
}
input:-webkit-autofill, textarea:-webkit-autofill {
    -webkit-box-shadow: 0 0 0px 1000px white inset;
}

/*
   Main
*/

.wrapper {
    padding: 10px 10px 37px;
}
.main-title {
    margin-bottom: 20px;
    font-size: 18px;
    font-weight: bold;
}
.main-list__item {
    margin-top: 10px;
}
.main-list__item:first-child {
    margin-top: 0;
}
.board {
    display: block;
    padding: 10px;
    border: 1px #ccc solid;
    background-color: #fff;
}
.board__title {
    margin-bottom: 5px;
    font-size: 16px;
    font-weight: bold;
}
.board__date {
    font-size: 12px;
    color: #ccc;
    text-align: right;
}
.white-bg {
    padding: 10px;
    border: 1px #ccc solid;
    background-color: #fff;
}
.message__image {
    display: block;
    margin-bottom: 10px;
    width: 100%;
    height: 70px;
    background-size: cover;
    background-position: center;
}
.message__title {
}
.message__date {
    font-size: 10px;
    color: #ccc;
    text-align: right;
}
.board-form {
    margin: 20px 0;
    text-align: center;
}
.login-user {
    position: fixed;
    bottom: 0;
    right: 0;
    padding: 5px;
    font-size: 12px;
    border: 1px #ccc solid;
    background-color: #fff;
}
.input {
    display: inline-block;
    padding: 10px;
    font-size: 12px;
    vertical-align: middle;
    border: 1px #ccc solid;
    background-color: #fff;
}
.file-wrap {
    position: relative;
    padding: 10px 30px;
    margin: 4px auto 0;
    width: 200px;
    overflow: hidden;
    line-height: 1;
    font-size: 14px;
    font-weight: bold;
    color: #fff;
    text-align: center;
    text-shadow: 0 -1px 0 rgba(0, 0, 0, 0.2);
    vertical-align: middle;
    border-radius: 5px;
    background-color: #008b8b;
    box-sizing: border-box;
}
.file {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    opacity: 0;
}
.label {
  width: 100px;
}
.btn {
    display: inline-block;
    padding: 5px;
    margin: 10px 0 0 10px;
    border: 1px #ccc solid;
    border-radius: 5px;
    background-color: #fff;
}
.error {
    padding: 10px;
    margin: 0 10px;
    font-weight: bold;
    color: #fff;
    background-color: #F08080;
}
.submit {
    display: inline-block;
    padding: 7px 10px;
    font-size: 15px;
    font-weight: bold;
    vertical-align: middle;
    border: 1px #ccc solid;
    background-color: #fff;
    -webkit-appearance: none;
}
```

スマートフォンで表示できるようにメタを追加しましょう。

`views/index.ejs`を以下のように書き換えます。

```HTML
<!-- 中略 -->
<head>
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="format-detection" content="telephone=no">
<title><%= title %></title>
<!-- 中略 -->
```

CSSが反映されたされたあとのデザインがこちら

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/new_design.png)

前よりは少しだけデザインがよくなりましたね！見た目はやる気に関わってくるので、かっこいいスタイルをあててあげましょう。

前のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%A8%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%82%92%E6%8E%A5%E7%B6%9A%E3%81%97%E3%82%88%E3%81%86">Node.jsとデータベースを接続しよう</a>

次のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%A7%E8%A9%B3%E7%B4%B0%E3%83%9A%E3%83%BC%E3%82%B8%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86">Node.jsで詳細ページを作ってみよう</a>