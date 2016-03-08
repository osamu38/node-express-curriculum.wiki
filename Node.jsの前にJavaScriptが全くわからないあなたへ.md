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
console.log('Hello World');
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
var string = 'JavaScriptの練習';
console.log(string);
```

`var`が出てきましたね。`var`を変数を定義する際に使われるものです。

`var`の後に変数名（string）を定義し、そこに文字列（'JavaScriptの練習'）を代入しています。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/variable.png)

こんな感じですね！そしてそのあとに`console.log(string);`をしているのでconsoleに`'JavaScriptの練習'`を表示させることができます。

ちなみに文字列は必ず`''`（シングルクォーテーション）か`""`（ダブルクォーテーション）で括ってあげる必要があります。変数には必要ありません。次に出てくる数値も括る必要はないですね！
また文の一番最後には必ず`;`をつけましょう。マナー的なやつですね。

#### 四則計算してみよう

``` JavaScript
var num1 = 6;
var num2 = 24;
console.log(num1 + num2);
console.log(num1 - num2);
console.log(num1 * num2);
console.log(num1 / num2);
```

これはわかりやすいですね！
上から順に`30`, `-18`, `144`, `0.25`が表示されたかと思います。
`+`は足し算、`-`は引き算、`*`は掛け算、`/`は割り算です。このような演算ができるものを演算子と言います。覚えておきましょう。
他にも`%`などがありますが、自分で調べてみてください。

``` JavaScript
var num1 = '6';
var num2 = '24';
console.log(num1 + num2);
```

次に数値を文字列として足した場合どのようになるでしょうか？

答えは`624`です。文字列として定義してあるものは計算することができません。数値を定義する際は`''`や`""`で括わないようにしましょう。

``` JavaScript
var str1 = 'Git';
var str2 = 'Hub';
console.log(str1 + str2);
```

上の例を見ればなんとなくわかると思いますが、単純に文字列を結合したい場合でも`+`を用いるので、覚えておいてください。

#### 一つの変数で複数のデータを保持してみよう

あなたがJavaScriptを使って複数のユーザーの名前を保持したい場合、`var`を何個も使って定義するのは非常に手間です。
そんな時に使えるのが**配列**です。

``` JavaScript
var nameList = ['arata', 'watanabe', 'totani'];
console.log(nameList[0]);
console.log(nameList[1]);
console.log(nameList[2]);
```

##### 定義方法

配列は`[]`を使うことで定義でき、この中に値を入れることで複数のデータを扱うことができます。今回の場合は配列の1つ目に`arata`、2つ目に`watababe`、3つ目に`totani`を入れています。また2つ以上データを入れるときにデータの間に`,`をつけましょう。これで`nameList`という変数に配列を代入することができました。

##### 呼び出し方

ではこの値の取得方法なのですが、`配列[配列の順番]`のように取得します。なので`nameList[0]`のようにしますね！

え？なんで`[0]`？と思いますよね？実は配列の順番は0から始まります。間違えやすい部分なので、覚えておきましょう。
ちなみに`nameList.length`とすることで配列の要素数が取得できます。今回は3件のデータがあるので`3`が取得できますね！

#### 詳細な情報を変数に持たせよう

一つ前に勉強した配列を使えば

```JavaScript
var arata = ['荒田', '26', 'A', 'card'];
```

このように`arata`という変数に名前や年齢、血液型、趣味を定義することができます。ですが`arata[0]`で名前が取得でき、`arata[1]`で年齢が取得できるということがわかるのはこのソースコードを書いた本人だけです。変数の宣言された箇所以外でいきなり`arata[2]`が出てきた場合に「血液型が取得できるだろうなー」とわかる人はまずいないでしょう。

このようなときに使えるのが**オブジェクト**です。オブジェクトは詳細な情報を定義するのに使います。

```JavaScript
var arata = {
    name: 'arata',
    age: 26,
    bloodType: 'A',
    favorite: 'card'
};
console.log(arata.bloodType);
```

##### 定義方法

オブジェクトは`{}`を使うことで定義でき、その中に呼び出したい名前（key）と値（value）を定義します。ちなみにkeyとvalueの間には`:`が必要です。また2つ以上の`key: value`を入れるときに配列と同じように`,`をつけましょう。

##### 呼び出し方

呼び出し方は非常に簡単で`arata.bloodType`で呼び出します。これなら先ほどの`arata[2]`とは違い血液型を取得しているだろうなと一目でわかります。オブジェクトはJavaScriptにおける最も重要な概念なので必ず覚えましょう。

ちなみにオブジェクトにおけるvalueのことをプロパティと言います。オブジェクトにおける性質です。

#### 汎用的な処理をひとつにまとめてみよう

```JavaScript
function add(x, y) {
    return x + y;
}
console.log(add(11, 23));
```

ついに出てきましたね！これが**関数**です。

`function 関数名(引数1, 引数2, ...) {}`

このような形で定義でき、

`関数名(引数1, 引数2, ...);`

という形で実行できます。おそらくこれだけだとわからないと思うので処理の流れを図で表してみましたので、確認してください。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/function.png)

なんとなく流れは掴めましたか？このように関数を使うことによって汎用的な処理をまとめることができます。

説明を省いていましたが引数は**"ひきすう"**と呼びます。1つの関数に何個でも引数を設定できるので、汎用性の高い関数を作ることができます。

次のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%AE%E5%89%8D%E3%81%ABJavaScript%E3%81%8C%E5%85%A8%E3%81%8F%E3%82%8F%E3%81%8B%E3%82%89%E3%81%AA%E3%81%84%E3%81%82%E3%81%AA%E3%81%9F%E3%81%B8-%E3%80%9C%E3%81%9D%E3%81%AE2%E3%80%9C">Node.jsの前にJavaScriptが全くわからないあなたへ 〜その2〜</a>

