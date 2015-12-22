# Node.jsとデータベースを接続しよう

## 目次

  1. フォームをつくろう
  1. 
  1. MySQLを使ってみよう

## フォームをつくろう

データベースとのやりとりをする前にHTML側でデータを送るためのフォームを作りましょう。

```HTML
<body>
<form action="/" method="post">
    タイトル: <input type="text" name="title"><br>
    <br>
    <button type="submit">ボード作成</button>
</form>
</body>
```

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/form.png)

これでデータを送るためのフォームができましたね。

`form`の`action`というのはデータを送るURL先です。今回だと`/`ですね。

`form`の`method`というのはデータを送るときの形式です。今回は`post`ですね。


