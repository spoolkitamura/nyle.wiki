
### フォントを指定するには？

`draw_text`メソッドの `font`オプションでフォント名を指定することができます。  
または `bold`オプションと `italic`オプションによって太字や斜体の指定も可能です。  

使用できるフォントについては [[Appendix4-Fonts]] を参照してください。

[関連情報]  
[[draw_text]]  
[[Appendix4-Fonts]]  

&nbsp;

・フォントの指定

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super(640, 200, {bgcolor: :IVORY})
    @fonts = [
      "sans-serif",
      "serif",
      "monospace",
    ]
  end

  def draw
    @fonts.each_with_index do |f, i|
      Nyle.draw_text( 20 + 130,  30, " (normal)",      {size: 14, color: :GRAY})
      Nyle.draw_text( 20 + 250,  30, " (italic)",      {size: 14, color: :GRAY})
      Nyle.draw_text( 20 + 370,  30, " (bold)",        {size: 14, color: :GRAY})
      Nyle.draw_text( 20 + 490,  30, " (bold+italic)", {size: 14, color: :GRAY})
      Nyle.draw_line( 20,        70 + 40 * i,  620,  70 + 40 * i, {color: :GRAY, a: 0.1})
      Nyle.draw_text( 20,        70 + 40 * i, "(#{f})",   {size: 12, font: f})
      Nyle.draw_text( 20 + 130,  70 + 40 * i, "見本Xyz", {size: 24, font: f})
      Nyle.draw_text( 20 + 250,  70 + 40 * i, "見本Xyz", {size: 24, font: f, italic: true})
      Nyle.draw_text( 20 + 370,  70 + 40 * i, "見本Xyz", {size: 24, font: f, bold: true})
      Nyle.draw_text( 20 + 490,  70 + 40 * i, "見本Xyz", {size: 24, font: f, bold: true, italic: true})
    end
  end
end


Screen.new.show_all
Nyle.main
~~~

[実行結果]

![](images/tips_fnt_010.png)

&nbsp;

