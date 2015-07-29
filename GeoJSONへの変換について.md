https://github.com/mapbox/csv2geojson

インストール
```
git clone https://github.com/mapbox/csv2geojson.git
cd csv2geojson.git
npm install
```

実行
```
./csv2geojson --lat Y --lon X  ./saiwaiku.csv > saiwai.geojson
```
表示はできました。
似たような感じにはなりますが、/data/nurseryFacilities.geojsonそのものにはなりません。
``--crs``
オプションの指定はできますが、
``"crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:OGC:1.3:CRS84" } },``
部分が指定できていません。