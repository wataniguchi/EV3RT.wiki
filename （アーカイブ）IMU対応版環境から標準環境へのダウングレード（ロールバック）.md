# 概要
本書は、IMU対応したSPIKEハブ側プログラム（spike-rt-RasPike-ART、プロトコルバージョン=0.0.8）を、ETロボコン事務局が提供するIMU非対応のSPIKEハブ側プログラム（spike-rt-RasPike-ART、プロトコルバージョン=0.0.6）へと変更し、これに整合するようラズパイ側の各種ライブラリをダウングレードするための手順を示す。

# 手順
1. spike-rt-RasPike-ARTをダウングレードする。
   1. ラズパイ上の任意の場所でlibraspike-artをETロボコン事務局のGitHubからcloneして、spike-rt-RasPike-ARTのバイナリである```asp.bin```があるディレクトリへ移動する。<br>
      ```
      git clone https://github.com/ETrobocon/libraspike-art.git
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
      0x08008000  130792 [=========================] 100% 
      Exiting DFU...
      Finished
      + rm -rf firmware.dfu
      ```
1. libraspike-art-pythonをダウングレードする。
   1. Python仮想環境へ入る。
      ```
      cd ~
      source vpypy3/bin/activate
      ```
   1. libraspike-art-pythonを0.0.3へ変更する。
      ```
      pip uninstall -y libraspike-art-python
      pip install libraspike-art-python
      ```
1. etrobo_pythonをダウングレードする。
   1. 引き続きPython仮想環境内で作業する。
   1. etrobo_pythonを0.6.2へ変更する。
      ```
      pip uninstall -y etrobo_python
      pip install etrobo_python
      ```
