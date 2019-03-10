draw_shape
==========

頂点指定による図形の描画
------------------------

複数の頂点座標を直線で結んで図形を描きます。

draw_shape(points, {options})
------------------------------------

引数

|名前|説明|
|:--|:--|
|points|頂点座標[x, y]の配列|

&nbsp;

オプション({options})

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|weight|線の太さ|1以上の整数値|2|
|color|線の色|「#RRGGBB」の16進形式の文字列コードまたは色を表すシンボル<br>[(Appendix3を参照)](Appendix3-Colors)|:BLACK|
|a|線の色のα値|0.0～1.0|1.0|
|fill|塗りつぶし|true &nbsp;&nbsp;&nbsp; 図形を塗りつぶす<br>false &nbsp;&nbsp; 図形を塗りつぶさない|false|
|close|閉鎖図形<br>(始点と終点の結合)|true &nbsp;&nbsp;&nbsp; 閉鎖図形にする<br>false &nbsp;&nbsp; 閉鎖図形にしない|false|
|cap|線端の形状<br>(始点と終点のみ有効)|:BUTT &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 通常<br>:ROUND &nbsp;&nbsp;&nbsp;&nbsp; 丸み<br>:SQUARE &nbsp;&nbsp;&nbsp; 角|:BUTT|

&nbsp;

使用例

~~~ruby
# 座標(10, 10), (100, 50), (50, 100)を直線で結んだ図形を描きます。
Nyle.draw_shape([[10, 10], [100, 50], [50, 100]])
~~~

~~~ruby
# 座標(10, 10), (100, 50), (50, 100), (10, 10)を直線で結んだ図形を描きます。
# (始点と終点が結ばれます)。
Nyle.draw_shape([[10, 10], [100, 50], [50, 100]], {close: true})
~~~

~~~ruby
# 座標(10, 10), (100, 20), (120, 100)を直線で結んで青く塗りつぶされた図形を描きます。
Nyle.draw_shape([[10, 10], [100, 20], [120, 100], [30, 130]], {color: :BLUE, fill: true})
~~~

&nbsp;
