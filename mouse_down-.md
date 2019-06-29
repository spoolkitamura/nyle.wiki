mouse_down?
===========

マウスボタンが押されているかどうかの判定
----------------------------------------

マウスボタンが押されている間は「真」を返します。

mouse_down?(button)
-------------------

引数

|名前|説明|備考|
|:--|:--|:--|
|button|ボタンを表すシンボル<br>[(Appendix1を参照)](Appendix1-MouseButtons)<br><br>:L または :MOUSE_L &nbsp;&nbsp; 左ボタン<br>:M または :MOUSE_M &nbsp; 中ボタン<br>:R または :MOUSE_R &nbsp;&nbsp; 右ボタン|[Appendix1](Appendix1-MouseButtons)に記載されている<br>定数名または定数値での指定も有効|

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
status = Nyle.mouse_down?(:L)
~~~

~~~ruby
# 中ボタンが押されていれば statusに trueが代入され、
# 中ボタンが押されていなければ statusに falseが代入されます。
status = Nyle.mouse_down?(:M)
~~~

~~~ruby
# 右ボタンが押されていれば statusに trueが代入され、
# 右ボタンが押されていなければ statusに falseが代入されます。
status = Nyle.mouse_down?(:R)
~~~

&nbsp;
