AltJS

参考程度に
http://qiita.com/igara/items/6b5595c7e3dbfcb03775


## SourceMapについて
トランスパイルされる前のtsファイルにブレークポイント入れてデバッグを行いたいときに必要になるもの<br>

Syonetのgulpでは`./node_modules/.bin/gulp tsdevbuild`とコマンド入力することで<br>
TypeScriptのマップファイルが作成される

マップファイルを使う際にはブラウザの設定が必要<br>

firefox<br>
https://developer.mozilla.org/ja/docs/Tools/Debugger/How_to/Use_a_source_map

Chrome<br>

https://developer.chrome.com/devtools/docs/javascript-debugging#source-maps