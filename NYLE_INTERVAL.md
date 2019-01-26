NYLE_INTERVAL
=============

画面描画の時間間隔(ms)
----------------------

画面描画の時間間隔を調整するための環境変数です。

- 設定値は10～100(ms)の間で指定してください。
- 環境変数 NYLE_INTERVALが未設定の場合、時間間隔は15(ms)が適用されます。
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
