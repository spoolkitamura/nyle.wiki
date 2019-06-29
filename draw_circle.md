draw_circle
===========

円の描画
--------

中心の座標と半径を指定して円を描きます。

draw_circle(x, y, r, {options})
------------------------------------

引数

|名前|説明|
|:--|:--|
|x|円の中心のx座標|
|y|円の中心のy座標|
|width|円の半径|

&nbsp;

オプション({options})

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|weight|線の太さ|1以上の整数値|2|
|color|線の色|色を表すシンボルまたは<br>「#RRGGBB」の16進形式の文字列コード<br>[(Appendix3を参照)](Appendix3-Colors)|:BLACK|
|a|線の色のα値|0.0～1.0|1.0|
|fill|塗りつぶし|true &nbsp;&nbsp;&nbsp; 円を塗りつぶす<br>false &nbsp;&nbsp; 円を塗りつぶさない|false|

&nbsp;

使用例

~~~ruby
# 座標(170, 150)を中心にして半径20の円を描きます。
Nyle.draw_circle(170, 150, 20)
~~~

~~~ruby
# 座標(170, 150)を中心にして半径30で線の太さ「5」の円を描きます。
Nyle.draw_circle(170, 150, 30, {weight: 5})
~~~

~~~ruby
# 座標(270, 150)を中心にして半径30で線の太さ「5」のオレンジ色の円を描きます。
Nyle.draw_circle(270, 150, 30, {weight: 5, color: :ORANGE})
~~~

~~~ruby
# 座標(370, 150)を中心にして半径30のオレンジ色で塗りつぶされた円を描きます。
Nyle.draw_circle(370, 150, 30, {color: :ORANGE, fill: true})
~~~

&nbsp;
