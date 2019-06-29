load_image_tiles
================

画像ファイルの読み込み (m×n個のピースに分割)
--------------------------------------------

指定された画像ファイルを読み込んで m×n個のピースに分割します

load_image_tiles(filename, m, n, {options})
-------------------------------------------

引数

|名前|説明|備考|
|:--|:--|:--|
|filename|画像ファイル名|対応フォーマット: png, jpg, gif, bmp|
|m|横方向の分割数||
|n|縦方向の分割数||

&nbsp;

戻値

|内容|
|:--|
|GdkPixbuf::Pixbufクラスのインスタンスを収録した２次元配列|

&nbsp;

オプション({options})

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|color_key|透過色|色を表すシンボルまたは<br>「#RRGGBB」の16進形式の文字列コード<br>[(Appendix3を参照)](Appendix3-Colors)|nil|
|sx|拡大率(横方向)|0.1以上の値|1.0|
|sy|拡大率(縦方向)|0.1以上の値|1.0|

&nbsp;

使用例

~~~ruby
# 画像ファイル picture.pngを読み込み、
# 横3×縦4個に分割した計12個のオブジェクトの配列を imageに代入します。
tiles = Nyle.load_image_tiles("./picture.png", 3, 4)
~~~

~~~ruby
# 画像ファイル picture.pngを読み込み、
# 横3×縦4個に分割して 120%に拡大した計12個のオブジェクトの配列を imageに代入します。
tiles = Nyle.load_image_tiles("./picture.png", 3, 4, {sx: 1.2, sy: 1.2})
~~~

&nbsp;
