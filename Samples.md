サンプルプログラム紹介
======================

## 実行方法

下記で紹介する各サンプルプログラムはすべて[https://github.com/spoolkitamura/nyle/tree/master/samples](https://github.com/spoolkitamura/nyle/tree/master/samples)に置かれています。  
Gemのインストール先にも同じものが含まれていますので、実際に試してみてください。  

&nbsp;

まずは、下記の Nyleの各サンプルプログラムを簡単に起動させるための  
ランチャーを実行してください。  
(ランチャー自体は Ruby/GTK3だけを使用しており、Nyleは使われていません)  

~~~
ruby launcher.rb
~~~

![](images/launcher.png)

左側のツリーでサンプルプログラムのファイル名をダブルクリックすると、  
そのサンプルプログラムが実行されます。  

右側のエリアには、そのサンプルプログラムのソースが表示されています。  

&nbsp; &nbsp; &nbsp;

## Basic

### [color_chart.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/color_chart.rb)

Nyleで色名称が定義されているものの一覧です。  

マウスクリックまたはカーソルキーでページ送りができます。  
(色名称の定義は[カラー定義](Appendix3-Colors)を参照)

![](images/b_color_chart.png)

---

### [color_pixel.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/color_pixel.rb)

画面上の色判定処理のサンプルです。  

マウスポインタの位置のピクセルについて  
色の情報を「#RRGGBB」の16進形式で表示します。  

![](images/b_color_pixel.png)

---

### [draw_circle.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/draw_circle.rb)

円が描画されます。  

draw_circleメソッドのオプション指定によって、さまざまな円を描くことができます。  
(draw_circleメソッドの詳細は[[draw_circle]]を参照)  

![](images/b_draw_circle.png)

---

### [draw_line.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/draw_line.rb)

直線が描画されます。  

draw_lineメソッドのオプション指定によって、さまざまな直線を描くことができます。  
(draw_lineメソッドの詳細は[[draw_line]]を参照)  

![](images/b_draw_line.png)

---

### [draw_rect.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/draw_rect.rb)

矩形が描画されます。  

draw_rectメソッドのオプション指定によって、さまざまなク矩形を描くことができます。  
(draw_rectメソッドの詳細は[[draw_rect]]を参照)  

![](images/b_draw_rect.png)

---

### [draw_shape.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/draw_shape.rb)

任意の形の図形が描画されます。  

draw_shapeメソッドのオプション指定によって、さまざまな形の図形を描くことができます。  
(draw_shapeメソッドの詳細は[[draw_shape]]を参照)  

![](images/b_draw_shape.png)

---

### [draw_text.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/draw_text.rb)  

文字列が表示されます。  

draw_textメソッドのオプション指定によって、さまざまな属性で文字を描くことができます。  
(draw_textメソッドの詳細は[[draw_text]]を参照)  

![](images/b_draw_text.png)

---

### [image_click.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/image_click.rb)

画像とマウスクリックのサンプルです。 

モグラの画像をクリックすると、モグラが別の場所に表示されます。  

![](images/b_image_click.png)

---

### [image_rotate.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/image_rotate.rb)

画像とその回転のサンプルです。  

マウスクリックまたはカーソルキーを押すたびに、ワニが 90度ずつ回転します。  
  * 左クリックまたは左カーソル ... 時計回り  
  * 右クリックまたは右カーソル ... 半時計回り  
上のワニは画像ファイルの左上を軸に回転し、  
下のワニは画像ファイルの中心を軸に回転します。  

![](images/b_image_rotate.png)

---

### [image_rpg.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/image_rpg.rb)

画像の分割のサンプルです。  

背景画像は、元の画像に加えて左右それぞれ半分と  
右下４分の１の部分を抽出したものを同時に表示させています。  

キャラクタについては、元の画像を横３×縦４の１２個に分割して配列化し、  
カーソルキーの押下状態に応じてキャラクタが向きを変えながら  
歩いているように表示させています。  

![](images/b_image_rpg.png)

---

### [keyboard.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/keyboard.rb)

キー押下のサンプルです。  

任意のキーを押すと、該当するキーの名前が画面に表示されます。  

![](images/b_keyboard.png)

---

### [pause.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/pause.rb)

経過時間による制御と画面クリアのサンプルです。  

ランダムな円を２秒間連続で描画したあと、２秒間停止してから画面をクリアします。  
(以降、この動作を繰り返します)

![](images/b_pause.png)

---

### [random_walk.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/random_walk.rb)
### [random_walk_trace.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/random_walk_trace.rb)
### [random_walk_trace_fadeout.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/random_walk_trace_fadeout.rb)
### [random_walk_trace_layer.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/random_walk_trace_layer.rb)

画面の描画軌跡の違いに関するサンプルです。  

![](images/b_random_walk.png)  

↑「random_walk.rb」は黄色い小さな丸がランダムに動き回ります。  

![](images/b_random_walk_trace.png)

↑「random_walk_trace.rb」も同様の動きをしますが、  
&nbsp; &nbsp; 動いた軌跡が画面に残るようになっています。  

![](images/b_random_walk_trace_fadeout.png)

↑「random_walk_trace_fadeout.rb」も同様の動きをしますが、  
&nbsp; &nbsp; 動いた軌跡がフェードアウトするようになっています。  

![](images/b_random_walk_trace_layer.png)

↑「random_walk_trace_layer.rb」は各レイヤーに小さい丸(赤、青、緑、黄)を表示させ、  
&nbsp; &nbsp; 動いた軌跡をそれぞれ異なる状態で表示させています。

---

### [rotation.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/basic/rotation.rb)

経過時間による制御のサンプルです。  

回転する３つの輪の順番が一定時間(３秒)ごとに入れ替わります。  

![](images/b_rotation.png)

---

&nbsp; &nbsp; &nbsp;

## Application

### [block.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/application/block.rb)

ブロック崩しの画面をイメージしたサンプルです。    

マウスの位置に応じて、パドルが左右に動きますので  
ボールを落とさないように跳ね返してください。  

得点集計やゲームオーバーなどの処理は実装されていませんので  
自由にアレンジしてみてください。  

![](images/a_block.png)

---

### [clock.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/application/clock.rb)

アナログ時計のサンプルです。  
(眺めるだけでインタラクティブな機能はありません)  

![](images/a_clock.png)

---

### [falling.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/application/falling.rb)

落ちもの系ゲームのサンプルです。  

左右のカーソルキーでパンダを動かして、上から落ちてくる果物をゲットしてください。  
得点が 100点になるとクリア、武器に当たるとゲームオーバーです。  

なお、果物をマウスクリックすることによっても加点されますが、  
間違えて武器をクリックするとゲームオーバーとなります。  

![](images/a_falling.png)

---

### [flight.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/application/flight.rb)

フライトシミュレーター風のサンプルです。  

上下左右のカーソルキーで高度や角度の調整ができ、  
木々の流れていく様子が変わります。  

![](images/a_flight.png)

---

### [pendulum.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/application/pendulum.rb)

二重振り子のシミュレーションのサンプルです。  

画面左側のスライダーによって、２つの振り子のそれぞれの長さと重さを変えることができます。  
また、同じくスピンボタンによって重力加速度の値を変えることができます。

値が変更されると二重振り子のモデルにその内容がすぐに反映され、画面上の挙動も変化します。  

![](images/a_pendulum.png)

---

### [fourier_series.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/application/fourier_series.rb)

フーリエ級数を可視化したサンプルです。  

画面左上のスライダーによって、重ね合わせる波の数を変えることができます。  
重ね合わせを多くするほど、単純な波形が矩形に近づいていく様子がわかります。  

![](images/a_fourier_series.png)

---

### [sketch.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/application/sketch.rb)

お絵かきソフト風のサンプルです。  

マウスを左クリックしながら動かすと、色のついた線を描くことができます。  
マウスを右クリックしながら動かすと、描いた線を消すことができます。  
描画する色は、画面左側のメニューから「赤」「緑」「青」の３色を選ぶことができます。  

また、[save]ボタンを押すと、描画した状態の画面がそのまま PNGファイルとして保存されます。  
(サンプルと同じディレクトリに`sketch.png`という名前のファイルができます)

![](images/a_sketch.png)

---

### [sugar.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/application/sugar.rb)

砂糖がサラサラと落ちていくようなイメージのサンプルです。  

マウスを左クリックしながら動かすと黄色い線が引かれ、砂糖の受け皿になります。  
マウスを右クリックしながら動かすと黄色い線が消え、砂糖の受け皿がなくなります。  

大量の砂糖によって、受け皿が壊されていくこともあります。  

![](images/a_sugar.png)

---

### [tree.rb](https://github.com/spoolkitamura/nyle/tree/master/samples/application/tree.rb)

フラクタルを使った樹形図のサンプルです。  

画面の左端から右端まで、マウスの位置によって枝の開く角度が変わります。  

![](images/a_tree.png)

