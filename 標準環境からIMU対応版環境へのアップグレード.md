# 概要
本書は、ETロボコン事務局が提供するIMU非対応のSPIKEハブ側プログラム（spike-rt-RasPike-ART、プロトコルバージョン=0.0.6）を、IMU対応したSPIKEハブ側プログラム（spike-rt-RasPike-ART、プロトコルバージョン=0.0.8）へと変更し、これに整合するようラズパイ側の各種ライブラリをアップグレードするための手順を示す。

# 手順
1. spike-rt-RasPike-ARTをアップグレードする。
   1. ラズパイ上の任意の場所でlibraspike-artを当チーム用のGitHubからcloneして、spike-rt-RasPike-ARTのバイナリである```asp.bin```があるディレクトリへ移動する。<br>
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
   1. spike-rt-RasPike-ARTのバイナリをSPIKEハブへ書き込む。<br>
      ```
      ./spike_update_linux.sh
      ```
   1. 以下を含む一連のメッセージが表示され、SPIKEハブに「♾️」の文字が出れば完了。<br>
      ```
      Writing memory...
      0x08008000  135032 [=========================] 100% 
      Exiting DFU...
      Finished
      + rm -rf firmware.dfu
      ```
1. libraspike-art-pythonをアップグレードする。
   1. Python仮想環境へ入る。<br>
      ```
      cd ~
      source vpypy3/bin/activate
      ```
   1. libraspike-art-pythonを0.0.4へ変更する。<br>
      ```
      pip install git+https://github.com/wataniguchi/libraspike-art-python.git
      ```
1. etrobo_pythonをアップグレードする。
   1. 引き続きPython仮想環境内で作業する。
   1. etrobo_pythonを0.6.3へ変更する。<br>
      ```
      pip install git+https://github.com/wataniguchi/etrobo-python.git
      ```

# サンプルプログラムの実行
1. [チームリポジトリdevWTブランチ](https://github.com/wataniguchi/EV3RT/tree/devWT/2025base)のサンプルプログラムを実行する。
   1. [raspike_test.py](https://github.com/wataniguchi/EV3RT/blob/devWT/2025base/raspike_test.py)は、各種センサー値を表示する。
   1. [behaviorTreeGyro.py](https://github.com/wataniguchi/EV3RT/blob/devWT/2025base/behaviorTreeGyro.py)は、IMUから得た走行体方位角を使った転回と直線走行により、正方形の軌跡を描く。
   1. [py_etrobo_utilパッケージにも変更が発生](https://github.com/wataniguchi/EV3RT/commit/4b4d5c2ef5399111eb58dffb0c28eb5a4573144e)していることに注意する。

# IMUの校正
1. [behaviorTreeGyro.py](https://github.com/wataniguchi/EV3RT/blob/devWT/2025base/behaviorTreeGyro.py)等でGyroSensorを```add_device()```する際に、configを指定している。<br>
   ```
   def initialize_etrobo(backend: str) -> ETRobo:
       return (ETRobo(backend=backend)
               .add_hub('hub')
               .add_device('arm_motor', device_type=Motor, port='C')
               .add_device('right_motor', device_type=Motor, port='A')
               .add_device('left_motor', device_type=Motor, port='B')
               .add_device('touch_sensor', device_type=TouchSensor, port='D')
               .add_device('color_sensor', device_type=ColorSensor, port='E')
               .add_device('sonar_sensor', device_type=SonarSensor, port='F')
               .add_device('gyro_sensor', device_type=GyroSensor, port='',
                           config=[2.0, 2500.0,
                           [-1.61239, -1.485107, -0.2945677], [360.4545, 356.9208, 363.781],
                           [10016.18, -9657.935, 9823.967, -9957.187, 9766.231, -9970.058]])
               )
   ```
1. configは省略することもできるが、IMUには個体差があるので**それぞれのハブ毎に**校正処理によって得た適切な値を指定することで慣性測定精度を格段に高めることができる。
1. この値は、Lego社より提供されるpybricks-micropythonソフトウェア（ハブ上で稼働するOS+MicroPython）に含まれるIMU校正用クラス```_imu_calibrate```を使って作成する。
1. SPIKEハブを走行体から取り外してUSBケーブル経由でPCヘ接続する。
1. [この動画](https://youtu.be/bPcVD2ZAH9A)を参考に、ブラウザで```https://beta.pybricks.com```へ接続し、pybricks-micropythonソフトウェアをSPIKEハブへ書き込む。
1. USBケーブルを取り外して、机等水平な場所でSPIKEハブを自由に転がすことができる状態にする。
1. PCからSPIKEハブをBluetooth接続する。
1. SPIKEハブ上で以下のMicroPythonプログラムを実行する。<br>
   ```
   import _imu_calibrate
   ```
1. [このページ](https://github.com/pybricks/support/issues/1907)の最初の動画を参考に、出力メッセージに従い、手でSPIKEハブを転がす。
1. 最後に出力されるメッセージ例は以下のとおり。最後の```360.0```は近い将来削除される予定なので無視して、config値を得る。<br>
   ```
   Calibrating... 
   Roll it towards you, without lifting the hub up!
   Calibrating... 
   Roll it towards you, without lifting the hub up! 
   Calibrating... 
   Roll it towards you, without lifting the hub up! 
   Calibrating... 
   Roll it towards you, without lifting the hub up! 
   Calibrating...
   Result:  (2.0, 2500.0, (-1.121351, -1.045859, -0.310124), (360.4466, 356.8024, 363.3352), (10006.3, -9677.182, 9810.528, -9964.881, 9716.309, -10019.27), 360.0)
   ```

