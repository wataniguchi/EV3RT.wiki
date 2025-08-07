# 概要
本書は、ETロボコン事務局が提供するIMU非対応のSPIKEハブ側プログラム（spike-rt-RasPike-ART、プロトコルバージョン=0.0.6）を、IMU対応したSPIKEハブ側プログラム（spike-rt-RasPike-ART、プロトコルバージョン=0.0.8）へと変更し、これに整合するようラズパイ側の各種ライブラリをアップグレードするための手順を示す。

# 手順
1. spike-rt-RasPike-ARTをアップグレードする。
   1. ラズパイ上の任意の場所でlibraspike-artをGitHubからcloneして、spike-rt-RasPike-ARTのバイナリである```asp.bin```があるディレクトリへ移動する。<br>
      ```
      git clone https://github.com/wataniguchi/libraspike-art-python.git
      cd libraspike-art/spike
      python -m venv ../tools/python
      ../tools/python/bin/pip install pyusb
      ```
   1. SPIKEハブをDFUモードへ切り替える。
      1. SPIKEハブの電源を切り、ラズパイと接続中のUSBケーブルを抜く。
      1. Bluetooth接続ボタン（本体の右上の丸いボタン)を押しながら、USBケーブルを接続する。
      1. Bluetooth接続ボタンがカラフルに変化したら、ボタンから手を離す。
   1. spike-rt-RasPike-ARTのバイナリをSPIKEハブへ書き込む。
      ```
      ./spike_update_linux.sh
      ```
   1. 以下を含む一連のメッセージが表示され、SPIKEハブに「♾️」の文字が出れば完了。
      ```
      Writing memory...
      0x08008000  135032 [=========================] 100% 
      Exiting DFU...
      Finished
      + rm -rf firmware.dfu
      ```
1. libraspike-art-pythonをアップグレードする。
   1. Python仮想環境へ入る。
      ```
      cd ~
      source vpypy3/bin/activate
      ```
   1. libraspike-art-pythonを0.0.4へ変更する。
      ```
      pip install git+https://github.com/wataniguchi/libraspike-art-python.git
      ```
1. etrobo_pythonをアップグレードする。
   1. 引き続きPython仮想環境内で作業する。
   1. etrobo_pythonを0.6.3へ変更する。
      ```
      pip install git+https://github.com/wataniguchi/etrobo-python.git
      ```
1. [チームリポジトリdevWTブランチ](https://github.com/wataniguchi/EV3RT/tree/devWT/2025base)のサンプルプログラムを実行する。
   1. [raspike_test.py](https://github.com/wataniguchi/EV3RT/blob/devWT/2025base/raspike_test.py)は、各種センサー値を表示する。
   1. [behaviorTreeGyro.py](https://github.com/wataniguchi/EV3RT/blob/devWT/2025base/behaviorTreeGyro.py)は、IMUから得た走行体方位角を使った転回と直線走行により、正方形の軌跡を描く。
   1. [py_etrobo_utilパッケージにも変更が発生](https://github.com/wataniguchi/EV3RT/commit/4b4d5c2ef5399111eb58dffb0c28eb5a4573144e)していることに注意する。