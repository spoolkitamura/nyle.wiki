key_release?
===========

キーが離された瞬間かどうかの判定
--------------------------------

キーが離された瞬間のみ「真」を返します。

key_release?(keyval)
--------------------

引数

|名前|説明|
|:--|:--|
|keyval|キーを表す名前(定数名)またはコード<br>[(Appendix2を参照)](Appendix2-Keycodes)|

&nbsp;

戻値

|内容|
|:--|
|true &nbsp;&nbsp;&nbsp;&nbsp; キーが離された瞬間である<br>false &nbsp;&nbsp;&nbsp; キーが離された瞬間ではない|

&nbsp;

使用例

~~~ruby
# スペースキーが離された瞬間であれば statusに trueが代入され、
# スペースキーが離された瞬間でなければ statusに falseが代入されます。
status = Nyle.key_release?(KEY_space)
~~~

~~~ruby
# 「1」キーが離された瞬間であれば statusに trueが代入され、
# 「1」キーが離された瞬間でなければ statusに falseが代入されます。
status = Nyle.key_release?(KEY_1)
~~~

&nbsp;
