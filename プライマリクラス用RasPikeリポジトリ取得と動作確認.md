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

1. [RasPike Wiki RasPike_checkページの「プログラムの実行」の手順](https://github.com/ETrobocon/RasPike/wiki/RasPike_check#プログラムの実行)による動作確認を完全に行うには、各種アクチュエータ・センサが接続されたSpikeハブとラズパイが正しくシリアルケーブルで接続されていることが必要である。Raspberry Pi Zero固有の手順については次項参照のこと。<br>Spikeハブと接続されていない状態では、サンプルプログラムsample_c5を"make start"コマンドにより実行しても、以下のメッセージが出力されるだけである。プログラム実行をctrl-Cで強制終了するとシェルへ制御が復帰する。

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

1. Raspberry Pi Zeroでサンプルプログラムsample_c5を"make start"コマンドにより実行すると、以下のエラーが発生する。<br>
   ```
   pi@zero:~/etrobo/RasPike/sdk/workspace $ make start
   sudo env LD_PRELOAD=../common/setjmp/libssetjmp.so ./asp -d ../common/device_config.txt
   vdev initializer called
   initialize vdev
   DEVICE_CONFIG_VDEV_COM = SERIAL
   VDEV_SERIAL_DEV_NAME not found. Use default device name
   VDEV serial name=/dev/ttyAMA1
   Device not found errno = 2
   make: *** [Makefile:20: start] Error 255
   ```
   Raspberry Pi Zero上では、シリアルインターフェースは/dev/ttyAMA1ではなく/dev/ttyAMA0となるので、~/etrobo/RasPike/sdk/common/device_config.txtを編集して、"VDEV_SERIAL_DEV_NAME /dev/ttyAMA0"を追加する。<br>
   ```
   DEVICE_CONFIG_TIMER_FD		400
   DEVICE_CONFIG_UART_BASENAME	__ev3rt_uart
   DEVICE_CONFIG_BT_BASENAME	__ev3rt_bt
   DEVICE_CONFIG_VIRTFS_TOP	__ev3rtfs
   DEVICE_CONFIG_COMPLEMENTAL_TX_SENDING 1
   DEVICE_CONFIG_RESET_AREA_OFFSET 36
   DEVICE_CONFIG_RESET_AREA_SIZE 20
   DEVICE_CONFIG_VDEV_COM SERIAL
   DEVICE_CONFIG_VDEV_PROTOCOL RASPIKE
   VDEV_SERIAL_DEV_NAME /dev/ttyAMA0
   DEBUG_FUNC_ENABLE_FT		1
   DEBUG_FUNC_ENABLE_BT		1
   DEBUG_FUNC_ENABLE_PROF		1
   DEBUG_FUNC_ENABLE_WATCH		1
   DEBUG_FUNC_ENABLE_SKIP_CLOCK    1
   DEBUG_FUNC_ENABLE_SYNC_TIME	0
   #DEBUG_FUNC_SHOW_SKIP_TIME	1
   DEBUG_FUNC_ENABLE_VDEV		1
   DEBUG_FUNC_VDEV_SIMSYNC_TYPE EV3PROXY
   DEBUG_FUNC_VDEV_TX_PORTNO   54001
   DEBUG_FUNC_VDEV_TX_IPADDR	192.168.11.4
   DEBUG_FUNC_VDEV_RX_PORTNO   54002
   DEBUG_FUNC_VDEV_RX_IPADDR	192.168.11.12
   ```
   device_config.txtを編集後に、再びサンプルプログラムsample_c5を"make start"コマンドにより実行すると、以下のメッセージが出力される。プログラム実行をctrl-Cで強制終了するとシェルへ制御が復帰する。<br>
   ```
   pi@zero:~/etrobo/RasPike/sdk/workspace $ make start
   sudo env LD_PRELOAD=../common/setjmp/libssetjmp.so ./asp -d ../common/device_config.txt
   vdev initializer called
   initialize vdev
   DEVICE_CONFIG_VDEV_COM = SERIAL
   VDEV_SERIAL_DEV_NAME = /dev/ttyAMA0
   VDEV serial name=/dev/ttyAMA0
   Serial Opened fd=3
   DEVICE_CONFIG_VDEV_PROTOCOL = RASPIKE
   DEVICE_CONFIG_RESET_AREA_OFFSET=36
   DEVICE_CONFIG_RESET_AREA_SIZE=20
   
   TOPPERS/ASP3 Kernel Release 3.2.0 for RasPi (May 16 2023, 10:40:49)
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