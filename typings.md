TypeScriptで他のライブラリをインポートする時に必要な型定義ファイル（d.ts）を管理する<br>
<br>
下記を実行することでtypings.jsonに記載されている型定義ファイルを取得できる<br>

```
./node_modules/.bin/typings install
```

新しいライブラリの型定義ファイルをtypings.jsonにも記載するようにしたい場合は<br>
下記を実行するとよい

```
./node_modules/.bin/typings install ライブラリ名 --ambient
```