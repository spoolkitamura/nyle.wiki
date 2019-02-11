
### 前に描画した内容が残るようにするには？

Screenクラスを初期化する際に、前の描画内容を残すかどうかを指定することができます。  
下記のように、superメソッド呼出し時のオプション`trace`を `true`にすると前の描画内容が残るようになります。  
(２つのプログラムの実行結果の違いを比べてみてください)  

[関連情報]  
[[Nyle-Screen]]  

&nbsp;

* デフォルト(前の描画内容を残さない)

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super
    @x = 0
  end
  def draw
    Nyle.draw_line(@x, 100, @x, 380, {color: :BLUE, a: @x / 1280.0})
    @x += 5
    @x = 0 if @x > 640
  end
end

Screen.new.show_all
Gtk.main
~~~

[実行結果]

|![](images/tips_scr_030_a.gif)|
|:-:|

&nbsp;

---

* 前の描画内容を残す

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super({trace: true})
    @x = 0
  end
  def draw
    Nyle.draw_line(@x, 100, @x, 380, {color: :BLUE, a: @x / 1280.0})
    @x += 5
    @x = 0 if @x > 640
  end
end

Screen.new.show_all
Gtk.main
~~~

[実行結果]

|![](images/tips_scr_030_b.gif)|
|:-:|

&nbsp;

