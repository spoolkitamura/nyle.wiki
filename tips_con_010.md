
### マウスがクリックされたかどうかを調べるには？

`mouse_down?`メソッドまたは `mouse_press?`メソッドで  
マウスが押されたかどうかを調べることができます。  

`mouse_down?`はマウスが押されている間はずっと `true`を返し、  
`mouse_press?`はマウスが押された瞬間だけ `true`を返します。  

[関連情報]  
[[mouse_down-]]  
[[mouse_press-]]  
[[mouse_release-]]  
[[Appendix1-MouseButtons]]

&nbsp;

* マウスの左ボタンが押されている間だけ「赤」で表示する

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super(200, 200, {bgcolor: :IVORY})
    @color = :BLACK
  end

  def draw
    Nyle.draw_text(40, 110, "Nyle", {color: @color, size: 50})
  end

  def update
    if Nyle.mouse_down?(MOUSE_L)
      @color = :RED
    else
      @color = :BLACK
    end
  end
end

Screen.new.show_all
Nyle.main
~~~

[実行結果]

![](images/tips_con_010.gif)  

---

* マウスの左ボタンが押されるたびに「黒」と「赤」とで色を変えて表示する

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super(200, 200, {bgcolor: :IVORY})
    @color = :BLACK
  end

  def draw
    Nyle.draw_text(40, 110, "Nyle", {color: @color, size: 50})
  end

  def update
    if Nyle.mouse_press?(MOUSE_L)
      if @color == :BLACK
        @color = :RED
      else
        @color = :BLACK
      end
    end
  end
end

Screen.new.show_all
Nyle.main
~~~

[実行結果]

![](images/tips_con_010.gif)  

&nbsp;
