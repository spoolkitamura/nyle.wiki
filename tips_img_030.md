
### 画像を拡大/縮小するには？

画像を読み込む際の load_imageメソッドのオプション `sx`および `sy`で  
画像の縦横それぞれの拡大率を指定することができます。  

[関連情報]  
[[load_image]]  

&nbsp;

* 画像を表示する(原寸)

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super(200, 300, {bgcolor: :IVORY})
    @image = Nyle.load_image("./j1.png", {color_key: :WHITE})
  end
  def draw
    Nyle.draw_image(90, 210, @image, {pos: :CENTER})
  end
end

Screen.new.show_all
Nyle.main
~~~

[実行結果]

![](images/tips_img_030_a.png)  

---

* 画像を表示する(横1.3倍、縦0.7倍)

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super(200, 300, {bgcolor: :IVORY})
    @image = Nyle.load_image("./j1.png", {color_key: :WHITE, sx: 1.3, sy: 0.7})   # 拡大率/縮小率を指定
  end
  def draw
    Nyle.draw_image(90, 210, @image, {pos: :CENTER})
  end
end

Screen.new.show_all
Nyle.main
~~~

[実行結果]

![](images/tips_img_030_b.png)  

