mask_shift?
===========

[Shift]キーが押されているかどうかの判定
---------------------------------------

左右いずれかの [Shift]キーが押されている間は「真」を返します。

mask_shift?
-----------

戻値

|内容|
|:--|
|true &nbsp;&nbsp;&nbsp;&nbsp; [Shift]キーが押されている<br>false &nbsp;&nbsp;&nbsp; [Shift]キーが押されていない|

&nbsp;

使用例

~~~ruby
# 左右いずれかの [Shift]キーが押されていれば statusに trueが代入され、
# 左右いずれも [Shift]キーが押されていなければ statusに falseが代入されます。
status = Nyle.mask_shift?
~~~

&nbsp;
