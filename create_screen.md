create_screen
=============

Nyle::Screenクラスのインスタンスを生成
------------------------------------

Nyle::Screenクラスのインスタンスを生成します。

create_screen(*args)
--------------------

引数

|名前|説明|備考|
|:--|:--|:--|
|*args|Nyle::Screenクラスの newメソッドに渡される任意の引数|詳細については<br>[Nyle::Screen](Nyle-Screen)の説明を参照してください|

&nbsp;

戻値

|内容|
|:--|
|Nyle::Screenクラスのインスタンス|

&nbsp;

使用例

~~~ruby
# 240x240のサイズのスクリーンを生成し、screenに代入します。
# (screen = Nyle::Screen.new(240, 240) と同じ挙動です)
screen = Nyle.create_screen(240, 240)
~~~

&nbsp;
