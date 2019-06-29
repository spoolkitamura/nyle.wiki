key_press?
===========

キーが押された瞬間かどうかの判定
--------------------------------

キーが押された瞬間のみ「真」を返します。

key_press?(keyval)
------------------

引数

|名前|説明|備考|
|:--|:--|:--|
|keyval|キーを表すシンボル<br>[(Appendix2を参照)](Appendix2-Keycodes)|[Appendix2](Appendix2-Keycodes)に記載されている<br>定数名または定数値での指定も有効|

&nbsp;

戻値

|内容|
|:--|
|true &nbsp;&nbsp;&nbsp;&nbsp; キーが押された瞬間である<br>false &nbsp;&nbsp;&nbsp; キーが押された瞬間ではない|

&nbsp;

使用例

~~~ruby
# スペースキーが押された瞬間であれば statusに trueが代入され、
# スペースキーが押された瞬間でなければ statusに falseが代入されます。
status = Nyle.key_press?(:SPACE)
~~~

~~~ruby
# 「1」キーが押された瞬間であれば statusに trueが代入され、
# 「1」キーが押された瞬間でなければ statusに falseが代入されます。
status = Nyle.key_press?(:_1)
~~~

&nbsp;
