cr
==

CairoContextの取得
------------------

CairoContextを取得します。

cr
--------------

戻値

|内容|
|:--|
|現在表示中の画面の CairoContext|

Nyleは CairoContextに関するメソッドのうち  
最小限のものだけをラッピングしていますが、  
CairoContextの機能を直接使いたい場合には  
CairoContextを取得して必要な処理を記述してください。  

なお、CairoContextの詳細については、  
[CairoContextに関するドキュメント](http://rcairo.github.io/doc/ja/cairo-context.html)などを参照してください。

&nbsp;

使用例

~~~ruby
# CairoContextの arcメソッドを使用して円弧を描きます。
Nyle.cr.arc(100, 100, 30, 0.0, Math::PI)
Nyle.cr.stroke
~~~

~~~ruby
# CairoContextの curve_toメソッドを使用してベジェ曲線を描きます。
Nyle.cr.curve_to(150, 150, 150, 400, 300, 300)
Nyle.cr.stroke
~~~

&nbsp;
