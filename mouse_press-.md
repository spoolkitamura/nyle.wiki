mouse_press?
============

マウスボタンが押された瞬間かどうかの判定
----------------------------------------

マウスボタンが押された瞬間のみ「真」を返します。

mouse_press?(button)
--------------------

引数

|名前|説明|
|:--|:--|
|button|MOUSE_L &nbsp;&nbsp; 左ボタン<br>MOUSE_M &nbsp; 中ボタン<br>MOUSE_R &nbsp;&nbsp; 右ボタン<br>[(Appendix1を参照)](Appendix1-MouseButtons)|

&nbsp;

戻値

|内容|
|:--|
|true &nbsp;&nbsp;&nbsp;&nbsp; マウスボタンが押された瞬間である<br>false &nbsp;&nbsp;&nbsp; マウスボタンが押された瞬間ではない|

&nbsp;

使用例

~~~ruby
# 左ボタンが押された瞬間であれば statusに trueが代入され、
# 左ボタンが押された瞬間でなければ statusに falseが代入されます。
status = Nyle.mouse_press?(MOUSE_L)
~~~

~~~ruby
# 中ボタンが押された瞬間であれば statusに trueが代入され、
# 中ボタンが押された瞬間でなければ statusに falseが代入されます。
status = Nyle.mouse_press?(MOUSE_M)
~~~

~~~ruby
# 右ボタンが押された瞬間であれば statusに trueが代入され、
# 右ボタンが押された瞬間でなければ statusに falseが代入されます。
status = Nyle.mouse_press?(MOUSE_R)
~~~

&nbsp;
