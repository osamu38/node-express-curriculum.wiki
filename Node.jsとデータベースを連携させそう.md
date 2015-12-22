# Node.jsとデータベースを連携させそう

## 目次

  1. MySQLを導入しよう
  1. MySQLを立ち上げよう
  1. MySQLを使ってみよう

## MySQLを導入しよう

MySQLを導入したいと思います。既にMySQLかMAMPをinstallしている人は導入を省いてください。

```
$ brew install mysql
```

これで導入は完了です。

## MySQLを立ち上げよう

ではMySQLを立ち上げてみましょう。

```
$ mysql.server start
```

これでMySQLが起動できます。

## MySQLを使ってみよう

MySQLを起動出来たので、実際に使ってみましょう！ここからは直接ターミナルでMySQLをいじってもいいのですが、GUIの[Sequel Pro](http://www.sequelpro.com/)が使いやすいので、こちらを導入して作業してみましょう！

[公式サイト](http://www.sequelpro.com/)でダウンロードします。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/sequel_pro.png)

ダウンロードが完了したら、Sequel Proをアプリケーションフォルダに移動させ、起動しましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/sequel_pro_icon.png)

このようなパンケーキのアイコンです。

そうすると

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/sequel_pro_data_input.png)

初期画面が表示されます。中央にデータベースに接続するためのフォームがありますので

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/connect_database.png)

このように文字を入力しましょう。

名前は好きな名前をつけて大丈夫です。ですが、今回はlocalのMySQLに接続するので`local`にしておきましょう。

ホストはローカルホストに接続するので、`localhost`で大丈夫なんですが、`127.0.0.1`にしろ！と怒られるので、`127.0.0.1`にしましょう（`localhost`と`127.0.0.1`は同義です）

ユーザ名は`root`を入力してください。

他の項目は空白の状態で大丈夫です。入力が終わったら右下の**接続**を押しましょう。

これでデータベース接続完了です。

