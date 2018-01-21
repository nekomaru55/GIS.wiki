# LANDSAT画像で遊ぶ。<br>
## 1. GDALとの戯れ<br>
（参考）<br>
  利用なし　→ GDAL C# [GDAL 参照](https://www.nuget.org/packages/GDAL/)<br>
 GISInternals<br>
 http://download.gisinternals.com/<br><br>
① とりあえず、初期化API（Gdal.AllRegister();）<br>
( ﾟДﾟ)エラー。。。。<br>
「型 'System.TypeInitializationException' のハンドルされていない例外が gdal_csharp.dll で発生しました」<br>
"(-""-)"対策。。。。<br>
　a) AnyCPUを利用しない（今回はGISなので64Bitで。メモリを食うので４G以上は欲しいし。）<br>
　b) 以下のDLLが実行環境にあればよいみたい。<br>
　→ GISInternalでダウンロード可能<br><br>
 expat.dll
 freexl.dll
 gdal202.dll
 gdal_csharp.dll
 gdal_wrap.dll
 gdalconst_csharp.dll
 gdalconst_wrap.dll
 geos.dll
 geos_c.dll
 iconv.dll
 libcurl.dll
 libeay32.dll
 libecwj2.dll
 libfcgi.dll
 libkea.dll
 libmysql.dll
 libpq.dll
 libtiff.dll
 libxml2.dll
 ogr_csharp.dll
 ogr_wrap.dll
 openjp2.dll
 osr_csharp.dll
 osr_wrap.dll
 proj.dll
 spatialite.dll
 sqlite3.dll
 ssleay32.dll
 szip.dll
 xdrdll.dll
 xerces-c_3_1.dll
 zlib1.dll<br><br>
( ;∀;)DLLの配布が面倒なので…<br>
　ビルド前処理でコピーかな。<br>
　`copy $(SolutionDir)3rdParty\GDAL1900x64\*.dll $(TargetDir) /D`


## 1. 画像の読み込み
(参考)<br>
https://trac.osgeo.org/gdal/browser/trunk/gdal/swig/csharp/apps/GDALInfo.cs<br>
(確認)<br>
画像の読み込み…よりも、GeoTIFFの中身を取得。<br>
LANDSAT8は複数の画像が存在する<br>
　→ https://www.restec.or.jp/satellite/landsat-8<br>
データが大きいから…関東の一部を切り出して検証するか。。。<br>
(検証内容)<br>
① GDAL INFO<br>
　GeoTIFFの中身を解析<br>
② BITMAP保存<br>
　GeoTIFFのままで扱いにくいのでBITMAP出力を可能に<br>
　→ https://trac.osgeo.org/gdal/browser/trunk/gdal/swig/csharp/apps/GDALRead.cs<br>
( ﾟДﾟ)。。。<br>
　Nugetで取得したGdalShapを利用すると「gdal_warp」の「CSharp_Band_ReadRaster」エントリーが見えない！？<br>
　まぁ、不一致ってやつですな。。。ラッパー提供ってよくわからんなぁ。<br>
　仕方ないので、一本化（↓）ですね。<br>
  （http://download.gisinternals.com/）<br>
<br>
<br>
('ω')ノこの章はクリアかな。<br>
( ;∀;)海がみたぃ。。。<br>
　GeoTIFFをカラーにしないと、気持ちが悪い。白黒<br>

<br>
## 1. メタ情報の読み込み
## 1. んー。。。NDVI画像出力
## 1. シェープ範囲指定

まずは。

