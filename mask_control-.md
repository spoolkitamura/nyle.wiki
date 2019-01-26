mask_control?
=============

[Ctrl]キーが押されているかどうかの判定
--------------------------------------

左右いずれかの [Ctrl]キーが押されている間は「真」を返します。

mask_control?
-------------

戻値

|内容|
|:--|
|true &nbsp;&nbsp;&nbsp;&nbsp; [Ctrl]キーが押されている<br>false &nbsp;&nbsp;&nbsp; [Ctrl]キーが押されていない|

&nbsp;

使用例

~~~ruby
# 左右いずれかの [Ctrl]キーが押されていれば statusに trueが代入され、
# 左右いずれも [Ctrl]キーが押されていなければ statusに falseが代入されます。
status = Nyle.mask_control?
~~~

&nbsp;
