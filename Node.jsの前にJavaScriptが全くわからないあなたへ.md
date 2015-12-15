## Node.jsの前にJavaScriptが全くわからないあなたへ

そもそもJavaScriptが全くわからないあなたはまずこれを見て、JavaScriptの文法を勉強しましょう！

#### 準備するもの

* PC（Mac推奨）
* ブラウザ（Chrome）
* テキストエディタ（なんでもおk）
* やる気

#### 下準備

```HTML
<!DOCTYPE html>
<html lang="ja">
<meta charset="UTF-8">
<title>JavaScriptの練習</title>
</head>
<body>

<script>
// ここにJavaScriptを書いていきます
</script>

</body>
</html>
```

テキストエディタを起動し、`index.html`というファイルを作成し、上に書いている内容をコピペし、ブラウザでindex.htmlを開いたら準備完了です。（ちなみにブラウザの開き方は`index.html`ファイルをダブルクリックするだけです。）

#### JavaScriptの始め方

JavaScriptを書きたい場合、scriptタグを作りその中に処理を書いていく流れとなります。

#### Hello Worldを表示させよう！

``` JavaScript
<script>
alert('Hello World');
</script>
```

上の文を書いたあとに、ブラウザでリロードをかけてみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/alert.png)

このようなアラートが出てきたと思います。

では次に

``` JavaScript
<script>
console.log('Hello World');
</script>
```

こちらに書き換えて、ブラウザでリロードしてみましょう。

あれ？何も表示されていませんね？
実は`console.log`は`Chrome Developer Tools`と呼ばれるChromeブラウザにあるデバッグ用の機能のConsoleのタブにしか表示されない機能です。

Macの場合は Command + Option + I を同時押しすることで利用することができます。
ではさっそく`Chrome Developer Tools`を起動してみましょう。

![](https://github.com/osamu38/node-express-curriculum/blob/3adc76b5cc9149f8834c46d49ee2be45ca60b240/images/chrome_developer_tools_element.png)

