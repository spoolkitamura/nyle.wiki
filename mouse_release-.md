mouse_release?
==============

マウスボタンが離された瞬間かどうかの判定
----------------------------------------

マウスボタンが離された瞬間のみ「真」を返します。

mouse_release?(button)
--------------------

引数

|名前|説明|
|:--|:--|
|button|MOUSE_L &nbsp;&nbsp; 左ボタン<br>MOUSE_M &nbsp; 中ボタン<br>MOUSE_R &nbsp;&nbsp; 右ボタン<br>[(Appendix1を参照)](Appendix1-MouseButtons)|

&nbsp;

戻値

|内容|
|:--|
|true &nbsp;&nbsp;&nbsp;&nbsp; マウスボタンが離された瞬間である<br>false &nbsp;&nbsp;&nbsp; マウスボタンが離された瞬間ではない|

&nbsp;

使用例

~~~ruby
# 左ボタンが離された瞬間であれば statusに trueが代入され、
# 左ボタンが離された瞬間でなければ statusに falseが代入されます。
status = Nyle.mouse_release?(MOUSE_L)
~~~

~~~ruby
# 中ボタンが離された瞬間であれば statusに trueが代入され、
# 中ボタンが離された瞬間でなければ statusに falseが代入されます。
status = Nyle.mouse_release?(MOUSE_M)
~~~

~~~ruby
# 右ボタンが離された瞬間であれば statusに trueが代入され、
# 右ボタンが離された瞬間でなければ statusに falseが代入されます。
status = Nyle.mouse_release?(MOUSE_R)
~~~

&nbsp;
