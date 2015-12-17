## Node.jsの前にJavaScriptが全くわからないあなたへ 〜その2〜

#### 応用いきましょうか！！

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

`'The Legend of Zelda'`にアクセスする場合どうすればいいでしょうか？（下の方で答えが載ってます。）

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

#### 関数実行後に他の関数を実行させてみよう！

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

いきなり難易度を上げてみました。おそらく初見では何を書いているかわからないと思いますが、1つ1つ解いていけば以外と簡単です。

まず`function delay(callback) {}`でdelayという関数を作成し、callbackという引数をつくります。

内部の処理をひとまず置いといて、`delay();`で実行します。このとき引数に関数（`function() { console.log('finish!!'); }`）を与えます。実は引数には数値以外にも文字列やオブジェクトや配列、関数も渡すことができます。


