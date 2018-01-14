# LANDSAT画像で遊ぶ。<br>
## 1. GDALとの戯れ<br>
（参考）<br>
 GDAL C# [GDAL 参照](https://www.nuget.org/packages/GDAL/)<br>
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
## 1. メタ情報の読み込み
## 1. んー。。。NDVI画像出力
## 1. シェープ範囲指定

まずは。

