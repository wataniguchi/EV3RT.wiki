1. Raspberry Pi ZeroとSPIKEハブを結線するにあたっては、[RasPike Wiki RasPike_checkページの「専用ケーブルによる接続」の手順](https://github.com/ETrobocon/RasPike/wiki/Connect_raspi_spike#専用ケーブルによる接続)に以下の読み替えを行う。<br>

   | LPF2 | Raspberry Pi GPIOピン |
   | -- | -- |
   | 1 | (使用しない) |
   | 2 | (使用しない) |
   | 3 | GND 6番ピン等 |
   | 4 | (使用しない) |
   | 5 | GPIO 15 (RXD) 10番ピン |
   | 6 | GPIO 14 (TXD) 8番ピン |

   ![Raspberry-Pi-Zero-2-W12](https://github.com/wataniguchi/EV3RT/assets/32895781/197c3d9a-6ad5-4ba5-8844-f9ad0772d3f4)
