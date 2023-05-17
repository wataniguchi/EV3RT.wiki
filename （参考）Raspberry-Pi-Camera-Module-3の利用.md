# v3カメラの利用準備

1. [RasPike Wiki Raspi_setupページの「Raspberry Pi Cameraの設定」の手順](https://github.com/ETrobocon/RasPike/wiki/Raspi_setup#raspberry-pi-cameraの設定とリモート接続設定)に従いイネーブルした"legacy camera support"をディセーブルする。

1. [LCCV (libcamera bindings for OpenCV)ライブラリのDebianパッケージ](https://app.box.com/file/1215965169882)をラズパイへダウンロードする。<br>このファイルは、ラズパイ上でソースコードからビルドした[LCCV](https://github.com/kbarni/LCCV)をcheckinstallでパッケージ化したものである。

1. ダウンロードしたLCCVライブラリをインストールする。<br>```pi@peach:~ $ sudo gdebi lccv-dev_20230517-1_armhf.deb```

1. インストールした共有ライブラリの依存関係を更新して、動的利用可能にする。<br>```pi@peach:~ $ sudo ldconfig```

# OpenCVライブラリを使うPythonサンプルプログラムをv3カメラで動かす

1. OpenCVサンプルフォルダへ移動する。<br>```pi@peach:~ $ cd ~/etrobo/RasPike/sdk/workspace/test-opencv-cam3```

1. サンプルプログラム"testTraceCam01"を実行する。<br>```pi@peach:~/etrobo/RasPike/sdk/workspace/test-opencv-cam3 $ python testTraceCam01.py```

1. サンプルプログラムは無限ループ構造になっている。実行を終了するには、画像またはトラックバーのウィンドウがアクティブの状態でキーボードから"q"または"Q"を入力するか、ターミナルでctrl-Cを入力する。

1. サンプルプログラムの目的は、以下のとおり:
   1. testTraceCam01<br>2値化に使うHSVの閾値をトラックバーで変化させながらラインの色変化や環境光の変化に強い閾値を見出すこと。<br>
![スクリーンショット 2023-05-14 11 36 14](https://github.com/wataniguchi/EV3RT/assets/32895781/50f6b15b-1b75-4576-8ffe-e35c83fd562d)

   1. testTraceCam02<br>ラインのエッジの検出と追跡目標の設定プロトタイピング。丸点は検知中のラインの重心。垂線は追跡目標としたエッジの重心。<br>
![スクリーンショット 2023-05-14 11 44 13](https://github.com/wataniguchi/EV3RT/assets/32895781/fd518d99-679e-475d-87be-ddb4fdde8fdf)

   1. testTraceCam03<br>より実用的なエッジ追跡コード。青四角がROI(Region Of Interest)、黄緑がROI内のライン、赤点が追跡目標。<br>2値化にはHSVではなくグレイスケールを使っている。<br>
![スクリーンショット 2023-05-14 11 45 01](https://github.com/wataniguchi/EV3RT/assets/32895781/9b65f80b-eb25-4cc2-8502-4a5a66100e16)

# OpenCVライブラリを使うC++サンプルプログラムをv3カメラで動かす

1. OpenCVサンプルフォルダへ移動する。<br>```pi@peach:~ $ cd ~/etrobo/RasPike/sdk/workspace/test-opencv-cam3```

1. サンプルプログラム"testTraceCam01"をコンパイル&リンクする。<br>```pi@peach:~/etrobo/RasPike/sdk/workspace/test-opencv-cam3 $ g++ testTraceCam01.cpp -std=gnu++17 `pkg-config --cflags --libs opencv4` `pkg-config --cflags --libs libcamera` -llccv -I../2023base_pri -o testTraceCam01```

1. サンプルプログラム"testTraceCam01"を実行する。<br>```pi@peach:~/etrobo/RasPike/sdk/workspace/test-opencv-cam3 $ ./testTraceCam01```

1. C++のサンプルプログラムは、Pythonと同一のロジックを表現している。
