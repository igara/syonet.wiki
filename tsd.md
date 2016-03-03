# tsdは非推奨になりました。

[typings](https://github.com/igara/syonet/wiki/typings/)を使うようにお願い致します。




# tsd使っていた時のメモ

TypeScriptで他のライブラリをインポートする時に必要な型定義ファイル（d.ts）を管理する<br>
<br>
下記を実行することでtsd.jsonに記載されている型定義ファイルを取得できる<br>

```
./node_modules/.bin/tsd install
```

新しいライブラリの型定義ファイルをtsd.jsonにも記載するようにしたい場合は<br>
下記を実行するとよい

```
./node_modules/.bin/tsd install ライブラリ名 --save
```