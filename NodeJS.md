主に使っているのはnpmによるJavaScriptのライブラリ管理に用いている。<br>
<br>
syonet内ではVorlonやCloud9 IDEを起動するためにも用いられている。<br>


package.jsonにnpmでインストールするライブラリが記載されており、<br>
下記を実行することよりpackage.jsonの内容が反映される。

```
npm install

```

新しいライブラリを追加する場合は下記を実行すること

```
npm install ライブラリ名 --save-dev

```