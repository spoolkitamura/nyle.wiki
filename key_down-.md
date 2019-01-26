key_down?
===========

キーが押されているかどうかの判定
--------------------------------

キーが押されている間は「真」を返します。

key_down?(keyval)
-----------------

引数

|名前|説明|
|:--|:--|
|keyval|キーを表す名前(定数名)またはコード<br>[(Appendix2を参照)](Appendix2-Keycodes)|

&nbsp;

戻値

|内容|
|:--|
|true &nbsp;&nbsp;&nbsp;&nbsp; キーが押されている<br>false &nbsp;&nbsp;&nbsp; キーが押されていない|

&nbsp;

使用例

~~~ruby
# スペースキーが押されていれば statusに trueが代入され、
# スペースキーが押されていなければ statusに falseが代入されます。
status = Nyle.key_down?(KEY_space)
~~~

~~~ruby
# 「1」キーが押されていれば statusに trueが代入され、
# 「1」キーが押されていなければ statusに falseが代入されます。
status = Nyle.key_down?(KEY_1)
~~~

&nbsp;
