mouse_down?
===========

マウスボタンが押されているかどうかの判定
----------------------------------------

マウスボタンが押されている間は「真」を返します。

mouse_down?(button)
-------------------

引数

|名前|説明|
|:--|:--|
|button|MOUSE_L &nbsp;&nbsp; 左ボタン<br>MOUSE_M &nbsp; 中ボタン<br>MOUSE_R &nbsp;&nbsp; 右ボタン<br>[(Appendix1を参照)](Appendix1-MouseButtons)|

&nbsp;

戻値

|内容|
|:--|
|true &nbsp;&nbsp;&nbsp;&nbsp; マウスボタンが押されている<br>false &nbsp;&nbsp;&nbsp; マウスボタンが押されていない|

&nbsp;

使用例

~~~ruby
# 左ボタンが押されていれば statusに trueが代入され、
# 左ボタンが押されていなければ statusに falseが代入されます。
status = Nyle.mouse_down?(MOUSE_L)
~~~

~~~ruby
# 中ボタンが押されていれば statusに trueが代入され、
# 中ボタンが押されていなければ statusに falseが代入されます。
status = Nyle.mouse_down?(MOUSE_M)
~~~

~~~ruby
# 右ボタンが押されていれば statusに trueが代入され、
# 右ボタンが押されていなければ statusに falseが代入されます。
status = Nyle.mouse_down?(MOUSE_R)
~~~

&nbsp;
