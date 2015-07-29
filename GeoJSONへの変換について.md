https://github.com/mapbox/csv2geojson

インストール
```
git clone https://github.com/mapbox/csv2geojson.git
cd csv2geojson.git
npm install
```

実行
```
./csv2geojson -lat X -lon Y ./saiwaiku.csv 2>saiwai.geojson
```

緯度・経度のカラム指定がうまく行っていないようで、うまくGeoJSONに変換できていません。
似たような感じにはなりますが、/data/nurseryFacilities.geojsonそのものにはなりません。
