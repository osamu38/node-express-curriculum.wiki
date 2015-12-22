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

