# Node.jsについて知ろう

## 目次

  * Node.jsとは？
  * Node.jsの利点
  * Node.jsの欠点
  * Node.jsを使う上で必要な単語

## Node.jsとは？

いきなり難しいことを書いてもよくわからないと思うので、簡単に説明しますと、JavaScriptと同じ記法で書けるサーバーサイド言語です。

## Node.jsの利点

+ 既にフロントエンドとしてJavaScriptを使っている人だと勉強コストが低い
+ クライアントと部分的にソースコードを共有できる
+ 導入コストが低い
+ ~~コンパイルする必要がない~~　嘘ではないですが、Node.jsでもTypeScriptを用いられることが多くなってきたため、コンパイルすることもあります。
+ **超面白い**

## Node.jsの欠点

+ ~~非同期処理がやたら多い（コールバック地獄問題）~~ 事実ですが現在では `async await` という構文を使うことで問題にはなりません。
+ ~~技術者が少ない~~　嘘です。↓にもありますが以前より需要が増えたためエンジニアも増えています。
+ ~~ドキュメントが少ない~~　嘘です。時代は変わりました。
+ ~~Node.js単体のお仕事が少ない~~　嘘です。今は沢山お仕事あります。

## Node.jsを使う上で必要な単語

<dl>
  <dt>nvm</dt>
  <dd>Node Version Managerの略。Node.jsのバージョンは頻繁に更新されるため、アップデートがかかるたびに公式サイトから新しいNode.jsを落としてくるのは面倒なので、nvmを使ってバージョンを管理する。非常に便利。</dd>
  <dt>npm</dt>
  <dd>Node Package Managerの略。後述するnode_modulesを管理するためのコマンド。Node.jsを導入することで使用できる。<code>npm install</code>を叩くことでpackage.jsonに記述されているnode_modulesをinstallする。</dd>
  <dt>node_modules</dt>
  <dd>Node.jsでの開発及び実行に必要なモジュールのこと。</dd>
  <dt>package.json</dt>
  <dd>Node.jsでの開発及び実行に必要な情報が記述された設定ファイル。</dd>
  <dt>.bash_profile</dt>
  <dd>.bash_profileはTerminalを起動時に.bash_profileに記述されているShellScriptを実行してくれる。nvmはターミナル起動時だとpathが通っていないので使えないが、.bash_profileに記述すればいける。</dd>
  <dt>Express</dt>
  <dd>Node.js Web Application Framework。大した機能はないが、導入が非常に簡単でわかりやすい。おそらくNode.jsで一番使われているFramework。このカリキュラムではExpressを使用する。</dd>
  <dt>Socket.IO</dt>
  <dd>双方向通信を実装するためのnode_modules。</dd>
</dl>

前のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%A7%8B%E9%80%A0%E3%82%92%E7%90%86%E8%A7%A3%E3%81%97%E3%82%88%E3%81%86">アプリケーションの構造を理解しよう</a>

次のページ：<a href="https://github.com/osamu38/node-express-socketio-sample/wiki/Node.js%E3%82%92%E5%A7%8B%E3%82%81%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86">Node.jsを始めてみよう</a>
