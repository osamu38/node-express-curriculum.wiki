# Node.jsを始めてみよう

## 目次

  * 事前知識
  * カリキュラムを進める上で知っておいて欲しいこと
  * Node.jsを導入しよう
  * Expressを導入しよう
  * Socket.IOを使って双方向通信を楽しんでみよう

## 事前知識

* 簡単なHTMLの知識
* 簡単なJavaScriptの知識
* 簡単なLinuxコマンドの知識

## カリキュラムを進める上で知っておいて欲しいこと

* コピペするところであっても書いた方が勉強になる
* わからない部分があればすぐに質問する
* 文章や説明がわかりずらいところがあれば指摘が欲しい
* そもそも1回で理解できるとは思っていません。何度も繰り返しやることによって理解が深まるので、アプリケーションの流れを掴んでください

## Node.jsを導入しよう

導入手順は基本的にターミナルで行いますので、ターミナルを起動してください。

##### ちなみによく間違えてる人が多いので先に言っておきますが、$までコピーする必要はありません。`$ source ~/.bash_profile (.bash_profileを適用)`と書いてあったら`source ~/.bash_profile`だけをコピーしてください。あと$がでてきたらターミナルを開いてコピペするってことを覚えておいてください。

Node.jsを導入する前に既にMacにNode.jsが入ってる場合があります。`node -v`を叩くと、`v5.5.0`といった値が返ってきた場合は既に導入済みなので、Expressを導入しようまで飛んで大丈夫です。

```
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.30.1/install.sh | bash (nvmのinstall)
$ vi .bash_profile (.bash_profileファイルを作成し、viで編集)
```

```
# nvm設定
[[ -s ~/.nvm/nvm.sh ]] && . ~/.nvm/nvm.sh
nvm use default
npm_dir=${NVM_PATH}_modules
export NODE_PATH=$npm_dir

```

↑を`.bash_profile`にコピペ

```
$ source ~/.bash_profile (.bash_profileを適用)
$ nvm ls-remote (Node.jsのバージョンを一覧で表示)

  v0.1.14
  v0.1.15
  v0.1.16
  .
  .
  .
  v5.4.0
  v5.4.1
  v5.5.0

$ nvm install v5.5.0 (v5.5.0のNode.jsをinstall)
$ nvm alias default v5.5.0 (defaultで使用するNode.jsを設定)
$ nvm use v5.5.0 (v5.5.0のNode.jsを使用)
```

## Expressを導入しよう

```
$ cd 任意のディレクトリ (※任意のディレクトリはデスクトップやドキュメントなどのあなたが作業しやすいディレクトリ)
$ mkdir node-test (任意のディレクトリにnode-testというフォルダを作成)
$ cd node-test (node-testに移動)
$ npm install -g express-generator (グローバルでexpress-generatorを導入)
$ express -e (expressの雛形アプリを作成)
$ cd . && npm install (必要なnode_modulesをinstall)
$ DEBUG=node-test:* npm start (アプリを立ち上げ)
```

ブラウザから`localhost:3000`にアクセスして

![](https://raw.githubusercontent.com/osamu38/node-express-curriculum/master/images/browser_view.png)

このように表示されていればおkです。

## Socket.IOを使って双方向通信を楽しんでみよう

#### Socket.IOを導入しよう

今のままだとサーバーが起動している状態なので、サーバーを一度停止させる必要があります。サーバーを停止させる方法はターミナルで**control + c**です。

```
$ npm install socket.io --save (socket.ioをinstall)
```

#### クライアントからリクエストを送ろう

`views/index.ejs`の9行目（`<p>Welcome to <%= title %></p>`）の下に以下のソースをコピペ

```JavaScript
<!-- 中略 -->
<p>Welcome to <%= title %></p>
<button>Request!!</button>
<script src="https://code.jquery.com/jquery-2.1.3.min.js"></script>
<script src="/socket.io/socket.io.js"></script>
<script>
var socket = io.connect();
$('button').on('click', function() {
    socket.emit('request');
});
socket.on('response', function() {
    alert('Get Response!!');
});
</script>
<!-- 中略 -->
```

#### サーバーでリクエストを受け取ってレスポンスを返そう

`bin/www`の30行目の下に以下のソースをコピペ

```JavaScript
// 中略
server.on('listening', onListening);
var socketIO = require('socket.io');
var io = socketIO.listen(server);

io.on('connection', function(socket) {
    socket.on('request', function() {
        socket.broadcast.emit('response');
    });
});
// 中略
```

サーバーを**control + c**で停止させたので、`DEBUG=node-test:* npm start`で起動させましょう。

#### スマートフォンと連動させてアラートを表示させてみよう

スマートフォンでPCに接続しているWifiと同じWifiに接続し、PCのシステム環境設定から

![](https://raw.githubusercontent.com/osamu38/node-express-socketio-sample/master/images/system.png)

ネットワークを選択し

![](https://raw.githubusercontent.com/osamu38/node-express-socketio-sample/master/images/network.png)

IPアドレス（192.168.1.5 みたいなやつ）に:3000を加えたURLにスマートフォンからアクセス！

そのあとはRequestボタンを押して双方向通信を体感してください。

前のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%E7%9F%A5%E3%82%8D%E3%81%86">Node.jsについて知ろう</a>

次のページ：<a href="https://github.com/osamu38/node-express-curriculum/wiki/Node.js%E3%81%A8Express%E3%81%AE%E5%9F%BA%E6%9C%AC">Node.jsとExpressの基本</a>