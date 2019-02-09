pixel
=====

色情報の取得
------------

指定座標の色情報を取得します。

pixel(x, y)
-----------

引数

|名前|説明|
|:--|:--|
|x|x座標|
|y|y座標|

&nbsp;

戻値

|内容|
|:--|
|色情報<>br>(「#RRGGBB」の16進形式の文字列コード) &nbsp;&nbsp; [(Appendix3を参照)](Appendix3-Colors)|

&nbsp;

使用例

~~~ruby
# 座標(100, 100)の色情報を cに代入します。
c = Nyle.pixel(100, 100)
~~~
&nbsp;
