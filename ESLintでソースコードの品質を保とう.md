# ESLintでソースコードの品質を保とう

## 目次

* ESLintとは
* なぜESLintが必要なのか
* ESLintを導入してみよう
* ESLintを実行してみよう

## ESLintとは

![](https://github.com/osamu38/node-express-curriculum/blob/master/images/eslint_top.png)

> ESLintは特定のスタイルガイドラインに準拠していない問題のパターンやコードを検索するために使用される静的解析の一種です。

ソースコードにルールから外れている記述があればエラーを出してくれるので、ソースコードの品質を上げつつもバグも減らせる、一石二鳥なツールです。

## なぜESLintが必要なのか

#### 僕が思うESLintが必要だと思うパターン

* どんな現場にも書き方のルールがある（そもそもルールが曖昧だったりする）
* 納期が厳しいとルールに則っていない記述が増える
* `// TODO あとで直す` ←直さない
* ルールを守らない人が増える
* カオス
* そろそろ直したいな。でもルールってなんだっけ。
* そうだ！ESLintだ！←いまここ

ESLintはこのような負の連鎖をなくそうという試みです。

## ESLintを導入してみよう

ESLintの利点として「自分でルールを作る」ことができるのですが、自分でルールを作るのは面倒なので、<a href="https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb" target="_blank">airbnb</a>のルールを使ってみます。

```
$ npm install -g eslint eslint-config-airbnb eslint-plugin-react
```

`.eslintrc`を作成します。

```JSON
{
  "extends": "airbnb"
}
```

## ESLintを実行してみよう