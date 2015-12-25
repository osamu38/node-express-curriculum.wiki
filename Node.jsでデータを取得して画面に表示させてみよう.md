# Node.jsでデータベースからデータを取得して表示させてみよう

## 目次

  1. 投稿されたデータを取得してみよう
  1. 取得したデータを表示させてみよう
  1. 見栄えが寂しいのでスタイルを当ててみよう

## 投稿されたデータを取得してみよう

前回の課題でフォームからリクエストを送り、サーバーサイドからデータベースにデータの挿入をするところまではできるようになったので、今回はデータの取得をしてみたいと思います。

`routes/index.js`を編集していきます。

```JavaScript
// 中略
router.get('/', function(req, res) {
  var query = 'SELECT *, DATE_FORMAT(created_at, \'%Y年%m月%d日 %k時%i分%s秒\') AS created_at FROM boards';
  connection.query(query, function(err, rows) {
    console.log(rows);
    res.render('index', { title: 'Express' });
  });
});
// 中略
```

このソースコードに変更したあとに`'/'`にアクセスすると...

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/rows.png)

ちゃんとデータが取得できていますね！このデータをViewに渡してあげましょう。

```JavaScript
// 中略
router.get('/', function(req, res) {
  var query = 'SELECT * FROM boards';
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

```HTML
// 中略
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
</body>
// 中略
```

前にも説明した通り、今回はEJSというtemplate engineを使っています。

EJSではView側に配列が渡された場合に配列の`forEach(function() {});`というメソッドを使って展開していきます。forEach内のcallback関数の第一引数には配列内のオブジェクトがひとつずつ入っています。

今回の場合だと`boardList`という配列をひとつずつ`boardItem`というオブジェクトに展開しています。あとは内部で`<%= boardItem.title %>`や`<%= boardItem.created_at %>`のようにアクセスすればいいだけなので、簡単ですね。

では`'/'`にアクセスすると...

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/list_view.png)

ちゃんとリストが表示されているのがわかると思います。これでデータベースから取得したデータをViewに表示することができましたね！

## 見栄えが寂しいのでスタイルを当ててみよう

`public/stylesheets/style.css`を変更します。

```JavaScript


```