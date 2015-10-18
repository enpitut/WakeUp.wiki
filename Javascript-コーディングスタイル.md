## スペースや改行の位置
参考：[コーディング規約](http://www.geocities.jp/bleis_tift/cpp/codingrule.html)

### インデント
  * 1レベルのインデントに半角スペース4つを使用する。水平タブを使用してはならない

### 中括弧{}
  * 制御文や関数等の定義に使用する中かっこは半角スペースを1つ挟んでから改行せずに始める

### 小括弧()
  * 制御文の小かっこはキーワードとの間に半角スペースを1つ挟む
  * 関数の小かっこと関数名の間はスペースを開けない

### 引数
  * 引数が複数ある場合は区切りのカンマの後に半角スペースを1つ挟む

### 例
```javascript
function foo(parameter1, parameter2) {
    if (parameter1 == parameter2) {
        bar(parameter1, parameter2);
    }
}
```

## 変数宣言
  * 外部のHTML（SpecRunner.htmlやpopup.htmlなど）や他のjsファイルに公開したいグローバル変数はvarで宣言
  * それ以外の変数はletで宣言

## 識別子名
  * 定数はUPPER_SNAKE_CASEで名前を付ける
  * それ以外はcamelCaseで名前を付ける
