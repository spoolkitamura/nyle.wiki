pixel?
======

色情報の判定
------------

指定座標の色が指定した色情報と一致するかどうかを調べます。

pixel?(x, y, color)
------------------------------------

引数

|名前|説明|
|:--|:--|
|x|x座標|
|y|y座標|
|color|色情報<br>(「#RRGGBB」の16進形式の文字列コードまたは<br>色を表すシンボル) &nbsp;&nbsp; [Appendix3を参照](Appendix3-Colors)||

&nbsp;

戻値

|内容|
|:--|
|true &nbsp;&nbsp;&nbsp;&nbsp; 色情報が一致する<br>false &nbsp;&nbsp;&nbsp; 色情報が一致しない|

&nbsp;

使用例

~~~ruby
# 座標(100, 100)の色情報が :REDと同じかどうかの判定結果を resultに代入します。
result = Nyle.pixel?(100, 100, :RED)
~~~
&nbsp;
