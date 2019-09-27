# MySQLを使ってデータベースを構築しよう

## 目次

  * MySQLを導入しよう
  * MySQLを立ち上げよう
  * MySQLを使ってみよう

## MySQLを導入しよう

MySQLを導入したいと思います。既にMySQLかMAMP ~~（死語）~~ をinstallしている人は導入を省いてください。

```
$ brew install mysql
```

これで導入完了です。

## MySQLを立ち上げよう

ではMySQLを立ち上げてみましょう。

```
$ mysql.server start
```

これでMySQLが起動できます。

## MySQLを使ってみよう

#### Sequel ProをMySQLに接続させてみよう

MySQLを起動出来たので、実際に使ってみましょう！ここからは直接ターミナルでMySQLをいじってもいいのですが、GUIの[Sequel Pro](http://www.sequelpro.com/)が使いやすいので、こちらを導入して作業してみましょう！

[公式サイト](http://www.sequelpro.com/)でダウンロードします。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/sequel_pro.png)

ダウンロードが完了したら、Sequel Proをアプリケーションフォルダに移動させ、起動しましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/sequel_pro_icon.png)

このようなパンケーキのアイコンです。

そうすると

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/sequel_pro_data_input.png)

初期画面が表示されます。中央にMySQLに接続するためのフォームがありますので

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/connect_database.png)

このように文字を入力しましょう。

名前は好きな名前をつけて大丈夫です。ですが、今回はlocalのMySQLに接続するので`local`にしておきましょう。

ホストはローカルホストに接続するので、`localhost`で大丈夫なんですが、`127.0.0.1`にしろ！と怒られるので、`127.0.0.1`にしましょう（`localhost`と`127.0.0.1`は同義です）

ユーザ名は`root`を入力してください。

パスワードはMAMPでMySQLを起動している人は`root`を入力してください。そうじゃない人は空白のままで大丈夫です。

他の項目は空白の状態で大丈夫です。入力が終わったら右下の**接続**を押す前に左下の**お気に入り追加**をしておくと、次回接続するときが楽になるのでやっておきましょう。

これでMySQLとの接続完了です。

#### Sequel Proでデータベースを作成してみよう

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/use_database.png)

接続が完了すると↑のような画面がでてきます。

左上の`データベースを選択...`を押し

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/add_database.png)

その下の`データベースを追加...`を押してください。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/add_database_name.png)

データベースの名前は掲示板サービスを作りたいので`bulletin_board`にしましょう。

データベースのエンコーディが`デフォルト(utf8)`になっていない場合は`デフォルト(utf8)`に変更してください。

入力が完了したら**追加**を押してください。

これでデータベースが作成されました。

#### Sequel Proでテーブルを作成してみよう

ここからはテーブルの作成です。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/add_table.png)

初期画面の左下にある**+**のアイコンを押しましょう

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/add_table_name.png)

そうするとテーブル名の入力欄がでてくるので、`boards`と入力し**追加**を押します。ついでに`messages`テーブルも追加しましょう。

テーブルは作成できましたので、次はカラムを入力していきます。

既にidが入力されている状態ですが、これを↓のようなカラムになるように設定してください。

### boardsテーブル

|カラム|型|長さ|符号ﾅｼ|ｾﾞﾛﾌｨﾙ|ﾊﾞｲﾅﾘ|ﾇﾙ許可|キー|デフォルト|追加情報|
|---|---|---|---|---|---|---|---|---|---|
|board_id|INT|11|false|false|false|false|PRI||auto_increment|
|title|VARCHAR|255|false|false|false|false|||None|
|created_at|DATETIME||false|false|false|false|||None|

### messagesテーブル

|カラム|型|長さ|符号ﾅｼ|ｾﾞﾛﾌｨﾙ|ﾊﾞｲﾅﾘ|ﾇﾙ許可|キー|デフォルト|追加情報|
|---|---|---|---|---|---|---|---|---|---|
|message_id|INT|11|false|false|false|false|PRI||auto_increment|
|board_id|INT|11|false|false|false|false|||None|
|message|TEXT||false|false|false|false|||None|
|created_at|DATETIME||false|false|false|false|||None|

ここまででデータベース周りの設定は終了です。お疲れさまでした。

前のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%A8Express%E3%81%AE%E5%9F%BA%E6%9C%AC">Node.jsとExpressの基本</a>

次のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%A8%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%82%92%E6%8E%A5%E7%B6%9A%E3%81%97%E3%82%88%E3%81%86">Node.jsとデータベースを接続しよう</a>