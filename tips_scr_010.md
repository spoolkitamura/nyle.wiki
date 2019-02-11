
### 画面(スクリーン)のサイズを指定するには？

Screenクラスを初期化する際に、画面のサイズを指定することができます。  
下記のように、superメソッド呼出し時の引数に画面の幅と高さを記述してください。  

[関連情報]  
[[Nyle-Screen]]  
[[Appendix3-Colors]]  

&nbsp;

* デフォルト(640x480)のサイズの画面

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super   # サイズを指定しない場合はデフォルト(640x480)のサイズの画面になります
  end
end

Screen.new.show_all
Gtk.main
~~~

[実行結果]

|![](images/tips_scr_010_a.png)|
|:-:|

---

* 240x240のサイズの画面

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super(240, 240)   # 240x240のサイズの画面になります
  end
end

Screen.new.show_all
Gtk.main
~~~

[実行結果]

|![](images/tips_scr_010_b.png)|
|:-:|

&nbsp;

