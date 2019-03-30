
### 画面表示の速さを調節するには？

画面表示の速さは環境によっても異なるため、現在も試行錯誤中です。  

将来的に変更される可能性がありますが、現時点の仕様では  
下記の方法で画面描画の時間間隔(ミリ秒)を指定することができます。  

- 環境変数[`NYLE_INTERVAL`](NYLE_INTERVAL)による指定
- [`Nyle::Screen#show_all`](Nyle-Screen#show_alloptions)の `interval`オプションによる指定
- [`Nyle::Frame#show_all`](Nyle-Frame#show_alloptions)の `interval`オプションによる指定

ただし、いずれも環境によって効果が異なるようですのでご留意ください。  
(とくに短い時間間隔になるほど厳密ではなくなります)  

&nbsp;

環境変数の具体的な設定の方法については、  
下記の関連情報のリンク先を参照してください。  

[関連情報]  
[[NYLE_INTERVAL]]  

