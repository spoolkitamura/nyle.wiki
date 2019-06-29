![](https://img.shields.io/badge/-%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B30.7.4%E4%BB%A5%E9%99%8D%E3%81%AF%E9%9D%9E%E6%8E%A8%E5%A5%A8-888888.svg)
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
