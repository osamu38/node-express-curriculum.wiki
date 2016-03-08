## Node.jsの前にJavaScriptが全くわからないあなたへ 〜その2〜

#### 応用いきましょうか

```JavaScript

var userList = [
    {
        name: 'arata',
        age: 26,
        favorites: [
            'Card Game',
            'Basket Ball',
            'Programming'
        ]
    },
    {
        name: 'watanabe',
        age: 83,
        favorites: [
            'Tinder',
            'The Legend of Zelda'
        ]
    },
    {
        name: 'totani',
        age: 23,
        favorites: [
            'Football',
            'Smash Bros.'
        ]
    }
];
```

実は配列の中にオブジェクトを入れたり、オブジェクトの中に配列を入れたりできます。

さて問題です。

`'The Legend of Zelda'`にアクセスする場合どうすればいいでしょうか？

#### オブジェクトにメソッドを定義してみよう

```JavaScript
var user = {
    name: 'arata',
    say: function() {
        console.log('Hello! My name is ' + this.name + '!');
    }
};
user.say(); // Hello! My name is arata!
```

オブジェクトのvalueには関数を定義することもできます。ちなみにオブジェクトの中の関数のことをメソッドと呼びます。
メソッドの呼び出し方はオブジェクトのvalueにアクセスするのと同じで`user.say();`のように呼び出します。`()`がついてるのは関数だからですね！

では関数内の処理を見てみましょう。console.log内で文字列の結合をしていますが、その中に`this.name`があります。
この`this`というのが結構曲者です。今回の場合はメソッド呼び出しされているので、`this`の参照は親のオブジェクトを参照します。この場合`user`になりますね！なので`user.name`の同じ意味になり、`arata`が取得できます。

その結果`'Hello! My name is arata!'`となりました！

このようにして、オブジェクトにメソッドやプロパティをもたせてプログラミングすることをオブジェクト指向と言います。JavaScriptにはこの方法以外でもオブジェクト指向を実装する方法はありますが、今回はそこまでは説明しません。（ちなみに厳密にはオブジェクト指向ではなく、オブジェクト指向っぽいものです。）

#### 関数からオブジェクトのメソッドに変換しよう

```JavaScript
var calc = {};

function add(x, y) {
    return x + y;
}
function subtract(x, y) {
    return x - y;
}
function multiply(x, y) {
    return x * y;
}
function divide(x, y) {
    return x / y;
}
```

`calc`は空のオブジェクトです。このオブジェクトに4つの関数をメソッドとして紐付けてみましょう。

#### 関数実行後に次の関数を実行させてみよう

```JavaScript
function delay(callback) {
    console.log('delaying...');
    setTimeout(function() {
        callback();
    }, 2000);
}
delay(function() {
    console.log('finish!!');
});
```

この関数を実行するとコンソールに`'delaying...'`が表示され、2秒後に`'finish!!'`が表示されるプログラムです。

割と難易度を上げてみました。おそらく初見では何を書いているかわからないと思いますが、1つ1つ解いていけば割と簡単です。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/callback.png)

まず`function delay(callback) {}`でdelayという関数を作成し、callbackという引数をつくります。

内部の処理をひとまず置いといて、`delay();`で実行します。このとき引数に`function() { console.log('finish!!'); }`を与えます。つまりdelayの引数、callbackには`function() { console.log('finish!!'); }`が渡ってきます。

ちなみに引数には数値以外にも文字列やオブジェクトや配列、関数も渡すことができます。

それでは内部の処理を見てみましょう。

```JavaScript
// 中略
    console.log('delaying...'); // コンソールにdelaying...が表示され
    setTimeout(function() { // 2秒後に
        callback(); // callbackが実行される
    }, 2000);
// 中略
```

**setTimeout**は一定時間後に関数を実行する処理です。

`setTimeout();`は第一引数に関数、第二引数にミリ秒を指定します。

そしてこのsetTimeout内の関数で`callback();`が実行されるので、`'finish!!'`が表示される流れですね。

どうでしょうか？実際のプロダクトではこのcallbackを使って実装することは非常に多くあります。Node.jsでもこのcallbackの仕組みを多用しているので、よく読んで理解しましょう。

#### 場合分けをしてみよう

```JavaScript
var bool = false;
if (bool) {
    console.log('真実です');
} else {
    console.log('虚偽です');
}
```

今回やるのはif文です。条件に応じて処理を振り分けるための構文です。

まず`bool`という変数に`false`を代入しています。

`false`と後述する`true`はboolean型と呼ばれる値で、trueとfalseのどちらかの値しか持ちません。

`true`と`false`は【成功 / 失敗】とか【YES / NO】といった２種類の値を表すときによく使われます。

その次にif文です。

```JavaScript
if (条件式) {
    // 条件式がtrueの場合の処理
} else {
    // 条件式がfalseの場合の処理
}
```

のような構文で出来上がっており、`()`の中に条件式を入れます。今回の場合は`bool`が入っています。`bool`には`false`が代入されているため、`else`側の処理が実行されます。

試しに`bool`に`true`を代入してみてください。コンソールに`'真実です'`が表示されると思います。

#### 条件式を細かく設定してみましょう！

```JavaScript
var age = 26;
if (age === 100) {
    console.log('紀寿');
} else if (age === 88) {
    console.log('米寿');
} else if (age === 60) {
    console.log('還暦');
} else if (age === 30) {
    console.log('三十路');
} else if (age >= 20) {
    console.log('成人');
} else if (age < 20) {
    console.log('未成年');
}
```

今回は少し複雑な条件式にしてみました。このように複数条件を設定する場合に`else if (条件式) {}`を用います。`else if`を用いることで、条件を複数つけたい場合でも対応することができます。

上から順に一致するか判定するので、成年の条件を上にもってくると、下にある紀寿や三十路の条件には流れてこなくなるので、順番には注意しましょう。

#### 短いif文、三項演算子を使ってみよう。

```JavaScript
var flag = false;
var str = (flag)? '真実です': '虚偽です';
console.log(str);
```

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/ternary_operation.png)

三項演算子は`var 変数 = 条件式? trueの場合: falseの場合;`といった構文で、今回の場合は条件式が`false`になるので変数`str`には`'虚偽です'`が代入されます。

if文を使うよりも短く書けるので、是非活用してください。

#### 繰り返し処理をしてみよう

```JavaScript
for (var i = 0; i < 10; i++) {
    console.log(i + '回目のコンソール');
}
```

JavaScriptで繰り返し処理をしたい場合にfor文を使います。

for文の定義方法は`for (var i = 初期値; 繰り返し条件; i++) {}`です。

やはりパッと見だと、`var i = 0; i < 10; i++`の部分がどうしてもわかりずらいので、具体的に説明します。

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/for.png)

このような感じです。わかったでしょうか？簡単に言えば10回分処理を繰り返し、その間0~9まで`i`が変化しています。

for文を使えば面倒な処理をまとめて1度に実行できるので、とても楽ができますね！

#### 繰り返し処理をしてみよう（応用編）

```JavaScript
var nameList = ['arata', 'watanabe', 'totani', 'shibue'];
```

今回も問題形式です。`nameList`の配列の中を1つずつfor文を用いてコンソールに表示させてみましょう。

##### ヒント

* `nameList.length`で配列の個数を取得できます。
* `nameList[n]`で配列のn番目の値が取得できます。


まぁここまでやればなんとなくNode.jsも理解できるでしょう！（適当

またわからなくなったらこの文章を読んで理解してみましょう！

前のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%AE%E5%89%8D%E3%81%ABJavaScript%E3%81%8C%E5%85%A8%E3%81%8F%E3%82%8F%E3%81%8B%E3%82%89%E3%81%AA%E3%81%84%E3%81%82%E3%81%AA%E3%81%9F%E3%81%B8">Node.jsの前にJavaScriptが全くわからないあなたへ</a>

次のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%A7%8B%E9%80%A0%E3%82%92%E7%90%86%E8%A7%A3%E3%81%97%E3%82%88%E3%81%86">アプリケーションの構造を理解しよう</a>