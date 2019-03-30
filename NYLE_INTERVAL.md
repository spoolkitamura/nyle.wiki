NYLE_INTERVAL
=============

画面描画の時間間隔(ミリ秒)
----------------------

画面描画の時間間隔を調整するための環境変数です。

- 画面描画の時間間隔のデフォルト値は 15(ミリ秒)です。
- 環境変数 NYLE_INTERVALの設定値は 5～1000(ミリ秒)の間で指定してください。

- 環境変数 NYLE_INTERVALが設定されている場合、<br>その値が画面描画の時間間隔として優先的に適用されます。
- 環境変数 NYLE_INTERVALが設定されていない場合、<br>[Nyle::Screen](Nyle-Screen)または [Nyle::Frame](Nyle-Frame)の `show_all`で指定された値が<br>画面描画の時間間隔として適用されます。

- 環境などによって画面描画の時間間隔が不安定になる場合があるため、<br>値を調整できるように環境変数を設けました。

&nbsp;

設定例

bash (macOS / Linux)
~~~bash
$ export NYLE_INTERVAL=30
~~~

cmd (Windows)
~~~cmd
> SET NYLE_INTERVAL=30
~~~

PowerShell (Windows)
~~~PowerShell
> $env:NYLE_INTERVAL=30
~~~

&nbsp;
