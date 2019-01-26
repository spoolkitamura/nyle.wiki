Nyle::Frame
============

フレームクラス
--------------

スクリーン(Nyle::Screen)を制御するためのウィンドウを表すクラスです。  
(Nyle::Frameは Gtk::Windowから派生したサブクラスです)

Nyle::Frame
------------

---

コンストラクタ

new(width, height, {options})
-----------

引数

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|width|フレームの幅||640|
|height|フレームの高さ||480|

&nbsp;

オプション({options})

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|title|フレームの表示タイトル||'Nyle'|

&nbsp;

使用例

~~~ruby
# デフォルトサイズ(640x480)のフレームを生成します。
Nyle::Frame.new
~~~

~~~ruby
# 400x300のサイズのフレームを生成します。
Nyle::Frame.new(400, 300)
~~~

~~~ruby
# 400x300のサイズで表示タイトルが 'Sample'のフレームを生成します。
Nyle::Frame.new(400, 300, {title: 'Sample'})
~~~

~~~ruby
# デフォルトサイズ(640x480)で表示タイトルが 'Sample'のフレームを生成します。
frame = Nyle::Frame.new({title: 'Sample'})
~~~

---

インスタンスメソッド

set_current(screen)
---------------

フレームに表示させるスクリーン(Nyle::Screen)をセットします。

引数

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|screen|スクリーン(Nyle::Screen)クラスおよびそのサブクラスのインスタンス|||

&nbsp;

使用例

~~~ruby
# screen1というスクリーン(Nyle::Screen)をフレームにセットします。
frame.set_current(screen1)
~~~

&nbsp;
&nbsp;


インスタンスメソッド

close
-----

フレームを閉じて終了させます。

&nbsp;

使用例

~~~ruby
# frame(Nyle::Frame)を閉じます。
frame.close
~~~

---

抽象メソッド

下記の各メソッドは、Nyle::Frameを継承したサブクラス内で処理を実装するためのものです。

update
------

フレーム(Nyle::Frame)から定期的に呼び出される更新用メソッド

&nbsp;
