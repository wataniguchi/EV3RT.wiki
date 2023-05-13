1. [当Wikiの「プライマリクラス用ラズパイ環境構築」の手順](https://github.com/wataniguchi/EV3RT/wiki/プライマリクラス用ラズパイ環境構築)の最終部に従い、ラズパイにX11 forwarding付きでsshする。

1. [RasPike Wiki RasPike_checkページの「RasPikeの開発環境準備」の手順](https://github.com/ETrobocon/RasPike/wiki/RasPike_check#raspikeの開発環境準備)に従い、RasPike開発環境をGitHubから取得する。<br>なお、当WikiではRasPike開発環境をホームディレクトリ直下のサブディレクトリ"etrobo"（"work"ではなく）へ配置したものとして記述している。すなわち、workspaceフォルダは"~/etrobo/RasPike/sdk/workspace/"となる。
   ```
   pi@peach:~ $ cd ~
   pi@peach:~ $ mkdir etrobo
   pi@peach:~ $ cd etrobo
   pi@peach:~/etrobo $ git clone https://github.com/ETrobocon/RasPike.git
   Cloning into 'RasPike'...
   remote: Enumerating objects: 1565, done.
   remote: Counting objects: 100% (1565/1565), done.
   remote: Compressing objects: 100% (688/688), done.
   remote: Total 1565 (delta 857), reused 1524 (delta 824), pack-reused 0
   Receiving objects: 100% (1565/1565), 1.27 MiB | 1.48 MiB/s, done.
   Resolving deltas: 100% (857/857), done.
   ```

1. [RasPike Wiki RasPike_checkページの「サンプルプログラムの動作確認」の手順](https://github.com/ETrobocon/RasPike/wiki/RasPike_check#サンプルプログラムの動作確認)に従い、TOPPERS/ASP3ユーザプログラムがコンパイル可能であることを確認する。

1. [RasPike Wiki RasPike_checkページの「プログラムの実行」の手順](https://github.com/ETrobocon/RasPike/wiki/RasPike_check#プログラムの実行)による動作確認を完全に行うには、各種アクチュエータ・センサが接続されたSpikeハブとラズパイが正しくシリアルケーブルで接続されていることが必要である。Spikeハブと接続されていない状態では、サンプルプログラムsample_c5を"make start"コマンドにより実行しても、以下のメッセージが出力されるだけである。プログラム実行をctrl-Cで強制終了するとシェルへ制御が復帰する。

   ```
   pi@peach:~/etrobo/RasPike/sdk/workspace $ make start
   sudo env LD_PRELOAD=../common/setjmp/libssetjmp.so ./asp -d ../common/device_config.txt
   vdev initializer called
   initialize vdev
   DEVICE_CONFIG_VDEV_COM = SERIAL
   VDEV_SERIAL_DEV_NAME not found. Use default device name
   VDEV serial name=/dev/ttyAMA1
   Serial Opened fd=3
   DEVICE_CONFIG_VDEV_PROTOCOL = RASPIKE
   DEVICE_CONFIG_RESET_AREA_OFFSET=36
   DEVICE_CONFIG_RESET_AREA_SIZE=20
   
   TOPPERS/ASP3 Kernel Release 3.2.0 for RasPi (May 13 2023, 11:57:54)
   Copyright (C) 2000-2003 by Embedded and Real-Time Systems Laboratory
                               Toyohashi Univ. of Technology, JAPAN
   Copyright (C) 2004-2017 by Embedded and Real-Time Systems Laboratory
               Graduate School of Information Science, Nagoya Univ., JAPAN
   
   brick_dri initialized.
      _____   ______ ___  ______
     / __/ | / /_  // _ \/_  __/
    / _/ | |/ //_ </ , _/ / /
   /___/ |___/____/_/|_| /_/
    
   ====================>Beta 7<=
    
   Powered by TOPPERS/ASP3 RTOS of Hakoniwa
   Initialization is completed..
   System logging task is started.
   vdev initializer called
   Start Line Trace!!
   ```