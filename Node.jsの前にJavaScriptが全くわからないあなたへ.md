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

このような画面が出ましたか？この画面の右上に`Elements`・`Console`・`Sources`などのタブがたくさんあると思いますが、今回は`Console`のタブをクリックしてください。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/chrome_developer_tools_console.png)

右上をよく見ると`Hello World`の文字が書かれていると思います。つまり`console.log`で出力された文字はここに表示されるというわけです！

ではデバッグの際に`alert`と`console.log`のどっちを使えばいいか？という質問がよくあるので答えておきますと、基本的には`console.log`を使った方が良いと思います。それは`alert`を使ってデバッグするとJavaScriptの処理がその時点で止まってしまうため、開発者からするとストレスだからです。

