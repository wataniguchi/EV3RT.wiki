1. [RasPike Wiki PC_win10_setupページの「Raspberry Pi Imagerのインストール」の手順](https://github.com/ETrobocon/RasPike/wiki/PC_win10_setup#raspberry-pi-imagerのインストール)に従い、ラズパイで使用するSDカードにPCからイメージを書き込むための準備を行う。

1. ラズパイ上のGUIベースアプリケーションを手元で操作できるようにするためにXサーバーを開発PC上に準備する。
   1. 以下のURLよりVcXsrvを導入する。<br>https://www.xquartz.org/
   1. 設定すると同梱されているplink.exeが不良のため「plink: unknown option -ssh」というエラーが発生する。
   1. 以下のURLよりplink.exeを単体でダウンロードしてc:¥Program Files¥VcXsrvへ移動する。    https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
   1. 設定例:
   1. デスクトップに保存した設定ファイルをダブルクリックするだけでラズパイへsshできる。
   1. このターミナルでemacsを実行すればWindowsデスクトップにGUIが表示されラズパイ上のソースの直接編集がリモートでできる。