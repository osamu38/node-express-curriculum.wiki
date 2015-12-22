# Node.jsとデータベースを連携させそう

## 目次

  1. MySQLを導入しよう
  1. MySQLを立ち上げよう


## MySQLを導入しよう

MySQLを導入したいと思います。既にMySQLかMAMPをinstallしている人は導入を省いてください。

```
$ brew install mysql
```

これで導入は完了です。お疲れさまでした。

## MySQLを立ち上げよう

ではMySQLを立ち上げてみましょう。

```
$ service mysqld start
```

これでMySQLが起動できます。

```
$ service mysqld stop
```

これでMySQLを停止します。

# MySQLを使ってみよう

MySQLを起動出来たので、実際に使ってみましょう！ここからは直接ターミナルでMySQLをいじってもいいのですが、GUIの[Sequel Pro](http://www.sequelpro.com/)を使って作業してみましょう！

[公式サイト](http://www.sequelpro.com/)でダウンロードします。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/sequel_pro.png)

ダウンロードが完了したら、Sequel Proをアプリケーションフォルダに移動させ、起動しましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/sequel_pro_icon.png)

このようなパンケーキのアイコンです。

そうすると

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/sequel_pro_data_input.png)


