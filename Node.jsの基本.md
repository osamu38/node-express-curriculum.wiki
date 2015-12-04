# Node.jsの基本

今回はExpressというFrameworkを利用して作業します。
Expressを利用するとあなたが作成した任意のディレクトリ以下に

* `bin`
* `node_modules`
* `public`
* `routes`
* `views`
* `app.js`
* `package.json`

というディレクトリ及びファイルが追加されます。

ではこのディレクトリやファイルが何をしているか説明します。

#### bin（サーバーサイド）

binの中にwwwというファイルが存在します。このwwwファイルをターミナルから`node ./bin/www`と叩くことによってアプリケーションがスタートします。

#### node_modules（サーバーサイドとクライアントサイド）

Expressで使うmoduleやあなたが`npm install`したmoduleが入る場所。作業をする上でこのディレクトリをいじることはない。

#### public（クライアントサイド）

静的なファイルの保管場所。中を見ると`images`や`javascripts`や`stylesheets`などのフォルダがあり、`images`には画像を置き、`javascripts`にはクライアントサイドのJavaScriptファイルを置きます。`stylesheets`にはCSSファイルを置きます。

#### routes（サーバーサイド）

#### views（クライアントサイド寄りのサーバーサイド）

ここには`index.ejs`や`error.ejs`などのファイルが置いてあると思います。これらは画面側を作る上で必要なviewファイルです。既にhtmlを勉強している人ならピンわかると思いますが、`index.html`と変わりません。唯一の違いはサーバーサイドからこのファイルに対して動的な値を渡すことが出来ます。
`routes`の中の`index.js`の6行目で

```
res.render('index', { title: 'Express' });
```

と書いてあります。これは`index.ejs`ファイルに対して`title`というkeyで`Express`というvalueを渡しています。
そのため、`index.ejs`内で

```
<!DOCTYPE html>
<html>
  <head>
    <title><%= title %></title>
    <link rel='stylesheet' href='/stylesheets/style.css' />
  </head>
  <body>
    <h1><%= title %></h1>
    <p>Welcome to <%= title %></p>
  </body>
</html>
```

にある`<%= title %>`部分に`Express`という値が渡るため、

```
<!DOCTYPE html>
<html>
  <head>
    <title>Express</title>
    <link rel='stylesheet' href='/stylesheets/style.css' />
  </head>
  <body>
    <h1>Express</h1>
    <p>Welcome to Express</p>
  </body>
</html>
```

`localhost:3000`では、このような表示になっていると思われます。このように動的な値を表示できるviewファイルをtemplate engineと呼びます。