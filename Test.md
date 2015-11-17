## 使用ツール
- Jasmine
- Karma
- TravisCI

## 関連イシュー
- https://github.com/enpitut/WakeUp/pull/46
- https://github.com/enpitut/WakeUp/pull/48

## 実行方法
OS X の場合
```
$ brew install node
$ npm update -g
$ git clone git@github.com:enpitut/WakeUp.git
$ cd WakeUp/chrome_extension
$ npm install
$ npm test
```
Windows の場合
何らかの手段でNode.jsとMINGWをインストールしたのち
```
$ npm update -g
$ git clone git@github.com:enpitut/WakeUp.git
$ cd WakeUp/chrome_extension
$ npm install
$ ./node_modules/karma/bin/karma start --single-run
```