1. [RasPike Wiki PC_win10_setupページの「Raspberry Pi Imagerのインストール」の手順](https://github.com/ETrobocon/RasPike/wiki/PC_win10_setup#raspberry-pi-imagerのインストール)に従い、ラズパイで使用するSDカードにPCからイメージを書き込むための準備を行う。

1. ラズパイ上のGUIベースアプリケーションを手元で操作できるようにするためにXサーバーを開発PC上に準備する。
   1. 以下のURLよりVcXsrvを導入する。<br>https://sourceforge.net/projects/vcxsrv/
   1. 設定すると同梱されているplink.exeが不良のため「plink: unknown option -ssh」というエラーが発生する。
   1. 以下のURLよりplink.exeを単体でダウンロードしてc:¥Program Files¥VcXsrvへ移動する。<br>https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html<br>
![image](https://user-images.githubusercontent.com/32895781/236963353-001e35df-6f23-45b7-b394-b0e3fa2211a6.png)

1. ラズパイへの接続試験をする前に、[当Wikiの「ラズパイ環境構築」の手順](https://github.com/wataniguchi/EV3RT/wiki/ラズパイ環境構築)に従い、ラズパイ環境を構築する。

1. ラズパイへの接続を行う。
   1. 設定例:<br>
![image](https://user-images.githubusercontent.com/32895781/236963456-320ebf8e-5c2b-480b-ac1d-a10d337899fb.png)
   1. デスクトップに保存した設定ファイルをダブルクリックするだけでラズパイへsshできる。<br>
![image](https://user-images.githubusercontent.com/32895781/236963498-3b45c17f-a1d7-48d3-a467-94cb687daa22.png)
   1. このターミナルでemacsを実行すればWindowsデスクトップにGUIが表示されラズパイ上のソースの直接編集がリモートでできる。