create_frame
=============

Nyle::Frameクラスのインスタンスを生成
------------------------------------

Nyle::Frameクラスのインスタンスを生成します。

create_frame(*args)
--------------------

引数

|名前|説明|備考|
|:--|:--|:--|
|*args|Nyle::Frameクラスの newメソッドに渡される任意の引数|詳細については<br>[Nyle::Frame](Nyle-Frame)の説明を参照してください|

&nbsp;

戻値

|内容|
|:--|
|Nyle::Frameクラスのインスタンス|

&nbsp;

使用例

~~~ruby
# 240x240のサイズのフレームを生成し、frameに代入します。
# (frame = Nyle::Frame.new(240, 240) と同じ挙動です)
frame = Nyle.create_frame(240, 240)
~~~

&nbsp;
