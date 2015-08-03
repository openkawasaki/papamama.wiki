QGISを使って変換する
--------

[国土数値情報](http://nlftp.mlit.go.jp/ksj/)のデータは、GeoJSONのデータ形式ではないので、そのままJavaScriptで読み込むことは出来ない。その為データをGeoJSONに変換する方法をメモしておきます。変換には[QGIS](http://qgis.org/ja/site/#)というアプリを利用する

### QGISのインストール (Mac版)
QGISのインストールは、ライブラリを順番に入れる必要がある
インストールは、このサイト[QGIS](http://www.kyngchaos.com/software/qgis)からダウンロードする。

インストールする順番は下記の順番でする。

1. GDAL
2. matplotlib
3. QGIS

参考サイト
- [QGIS を Mac OSX Yosemiteにインストールする](http://dataninja.jp/qgis-mac-install/)

### GeoJSONの変換
国土数値情報からダウンロードすると、いくつかのファイルがあるが、そのうちのShapeファイル((例)N07-11_14.shp)というベクター形式のファイルを変換するようにします。
QGIS起動 -> 「レイヤ -> ベクタレイヤの追加」を選択、地図データのshpファイルを読み込ませるという感じです。

下記の説明が詳しいので参照してみてください。

- [ShapeファイルからGeoJsonファイルを作成する](http://blog.hitsuji.me/make-shape-file/)

またデータにフィルターを掛けることで、目的のデータを抽出することが出来ます。

（例）神奈川県のデータから川崎市のデータ

これは、レイヤを右クリックして「フィルタ」を選んで、「プロバイダ特有フィルタ式」に"N03_003" =  "川崎市立"　等と設定をする