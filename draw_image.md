draw_image
==========

画像の表示
----------

基点座標に画像を表示します。

draw_image(x, y, image, {options})
----------------------------------

引数

|名前|説明|
|:--|:--|
|x|基点のx座標|
|y|基点のy座標|
|image|GdkPixbuf::Pixbufクラスのインスタンス<br>(load_imageメソッドまたは<br>&nbsp; load_image_tilesメソッドで返されたオブジェクト)|

&nbsp;

オプション({options})

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|pos|基点のポジション|:CORNER &nbsp;&nbsp; imageの左上<br>:CENTER &nbsp;&nbsp;&nbsp; imageの中心|:CORNER|

&nbsp;

使用例

~~~ruby
# 基点(10, 10)が画像の左上になるように imageを表示します。
Nyle.draw_image(10, 10, image)
~~~

~~~ruby
# 基点(150, 10)が画像の中心になるように imageを表示します。
Nyle.draw_image(150, 10, image, {pos: :CENTER})
~~~

~~~ruby
# 基点(150, 200)が画像の左上になるように tiles[1][2]を表示します。
Nyle.draw_image(150, 200, tiles[1][2])
~~~

&nbsp;
