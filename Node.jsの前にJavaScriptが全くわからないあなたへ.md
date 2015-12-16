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

#### 変数を宣言してみよう！

``` JavaScript
<script>
var string = 'JavaScriptの練習';
console.log(string);
</script>
```

`var`が出てきましたね。`var`を変数を定義する際に使われるものです。

`var`の後に変数名(string)を定義し、そこに文字列('JavaScriptの練習')を代入しています。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/variable.png)

こんな感じですね！そしてそのあとに`console.log(string);`をしているのでconsoleに`'JavaScriptの練習'`を表示させることができます。

ちなみに文字列は必ず`''`(シングルクォーテーション)か`""`(ダブルクォーテーション)で括ってあげる必要があります。変数には必要ありません。次に出てくる数字や

#### 四則計算してみよう

``` JavaScript
<script>
var num1 = 6;
var num2 = 24;
console.log(num1 + num2);
console.log(num1 - num2);
console.log(num1 * num2);
console.log(num1 / num2);
</script>
```




