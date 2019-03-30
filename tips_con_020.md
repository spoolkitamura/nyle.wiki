
### キーボードが押されたかどうかを調べるには？

`key_down?`メソッドまたは `key_press?`メソッドで  
キーボードが押されたかどうかを調べることができます。  

`key_down?`はキーボードが押されている間はずっと `true`を返し、  
`key_press?`はキーボードが押された瞬間だけ `true`を返します。  

[関連情報]  
[[key_down-]]  
[[key_press-]]  
[[key_release-]]  
[[Appendix2-Keycodes]]

&nbsp;

* スペースキーが押されている間だけ「赤」で表示する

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
    if Nyle.key_down?(KEY_space)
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

![](images/tips_con_020.gif)  

---

* スペースキーが押されるたびに「黒」と「赤」とで色を変えて表示する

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
    if Nyle.key_press?(KEY_space)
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

![](images/tips_con_020.gif)  

&nbsp;
