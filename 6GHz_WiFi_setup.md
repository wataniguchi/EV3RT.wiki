# 6GHz WiFi Setup

## Network Overview

```mermaid
flowchart TB
    Internet(("Internet"))

    subgraph Optional["Optional WiFi Router (2.4 + 5 GHz)"]
        Router["WiFi Router<br/>DHCP server<br/>Default gateway to Internet"]
    end

    subgraph Pi["Raspberry Pi"]
        PiBuiltIn["Built-in WiFi (wlan0)<br/>2.4 / 5 GHz<br/>DHCP client of router"]
        PiA8000["Netgear A8000 (wlan1)<br/>6 GHz<br/>192.168.193.62/26<br/>DHCP server for 192.168.193.0/26<br>DHCP range: 192.168.193.1 - 192.168.193.61"]
    end

    subgraph PC["Windows PC"]
        PCBuiltIn["Built-in WiFi / Wired<br/>2.4 / 5 GHz<br/>DHCP client of router<br/>Default route 0.0.0.0/0 (when active)"]
        PCA8000["Netgear A8000<br/>6 GHz<br/>DHCP client of Pi"]
    end

    Internet --- Router
    Router -.-|"2.4 / 5 GHz<br/>DHCP lease"| PiBuiltIn
    Router -.-|"2.4 / 5 GHz or wired<br/>DHCP lease, default route"| PCBuiltIn
    PiA8000 ===|"6 GHz link<br/>192.168.193.0/26"| PCA8000

    classDef optional stroke-dasharray: 5 5
    class Router optional
    style Optional stroke-dasharray: 5 5
```

## Raspberry Pi Setup
参考：[ラズパイで6GHz帯WiFiを使ってみた（ルータモードアクセスポイント編）](https://qiita.com/wataniguchi/items/380cd315226f6cce2cc1)
### A8000をUSBポートへ接続する
デバイスが正常に認識されたことをコンソールメッセージで確認します。
```shell-session
$ dmesg
[ 1942.680064] usb 2-2: new SuperSpeed USB device number 4 using xhci_hcd
[ 1942.698043] usb 2-2: New USB device found, idVendor=0846, idProduct=9060, bcdDevice= 1.00
[ 1942.698067] usb 2-2: New USB device strings: Mfr=2, Product=3, SerialNumber=4
[ 1942.698081] usb 2-2: Product: Wireless_Device
[ 1942.698092] usb 2-2: Manufacturer: MediaTek Inc.
[ 1942.698102] usb 2-2: SerialNumber: 000000000
[ 1942.824588] usb 2-2: reset SuperSpeed USB device number 4 using xhci_hcd
[ 1942.878524] mt7921u 2-2:1.0: HW/SW Version: 0x8a108a10, Build Time: 20240219110958a

[ 1943.139608] mt7921u 2-2:1.0: WM Firmware Version: ____010000, Build Time: 20240219111038
```
### wlan1インターフェース(A8000)をNetworkManager管理から除外する
以下のシェルコマンドを実行します。
```bash
sudo tee /etc/NetworkManager/conf.d/99-unmanaged-wlan1.conf > /dev/null <<'EOF'
[keyfile]
unmanaged-devices=interface-name:wlan1
EOF
sudo systemctl reload NetworkManager
```
### wlan1へ静的IPを付与する
以下のシェルコマンドを実行します。
```bash
sudo tee /etc/systemd/network/10-wlan1-ap.network > /dev/null <<'EOF'
[Match]
Name=wlan1

[Link]
RequiredForOnline=no

[Network]
Address=192.168.193.62/26
ConfigureWithoutCarrier=yes
IPMasquerade=ipv4
EOF
sudo systemctl enable --now systemd-networkd
```
### hostapdを導入して6GHzアクセスポイントを設定する
hostapdパッケージを導入するために、以下のシェルコマンドを実行します。
```bash
sudo apt-get install hostapd
apt list --installed | grep hostapd
```
hostapdパッケージ設定ファイル`/etc/hostapd/hostapd.conf`を作成するために、以下のシェルコマンドを実行します。その際に、`ssid=`と`sae_password=`の部分を適当に変更して下さい。
```bash
sudo tee /etc/hostapd/hostapd.conf > /dev/null <<'EOF'
interface=wlan1
driver=nl80211
ctrl_interface=/run/hostapd
ctrl_interface_group=0
ssid=MSAD_Mode2_TeamX
country_code=JP
ieee80211d=1

# 6 GHz, 80 MHz on PSC channel 37 (6135 MHz), block 33-45
hw_mode=a
op_class=133
channel=37
ieee80211ax=1
he_oper_chwidth=1
he_oper_centr_freq_seg0_idx=39
wmm_enabled=1

# WPA3-SAE only (required on 6 GHz)
auth_algs=1
wpa=2
wpa_key_mgmt=SAE
rsn_pairwise=CCMP
ieee80211w=2
sae_pwe=1
sae_password=ChangeThisPassword
EOF
sudo chmod 600 /etc/hostapd/hostapd.conf
sudo cat /etc/hostapd/hostapd.conf
cat /etc/hostapd/hostapd.conf
```
hostapdをサービスとして起動するために、以下のシェルコマンドを実行します。
```bash
sudo systemctl unmask hostapd
sudo systemctl enable --now hostapd
systemctl status hostapd
```
hostapdがUSBポートからのA8000取り外し・挿入に連動して停止・起動するよう、以下のシェルコマンドを実行します。
```bash
sudo mkdir -p /etc/systemd/system/hostapd.service.d
sudo tee /etc/systemd/system/hostapd.service.d/wait-wlan1.conf > /dev/null <<'EOF'
[Unit]
BindsTo=sys-subsystem-net-devices-wlan1.device
After=sys-subsystem-net-devices-wlan1.device
EOF
sudo mkdir -p /etc/systemd/system/sys-subsystem-net-devices-wlan1.device.wants
sudo ln -s /lib/systemd/system/hostapd.service \
  /etc/systemd/system/sys-subsystem-net-devices-wlan1.device.wants/hostapd.service
sudo systemctl daemon-reload
```

### dnsmasqを導入して6GHzアクセスポイント用のDHCPサーバを設定する
dnsmasqパッケージを導入するために、以下のシェルコマンドを実行します。
```bash
sudo apt-get install dnsmasq
apt list --installed | grep dnsmasq
```
設定ファイル`/etc/dnsmasq.d/wlan1-ap.conf`及び`/etc/default/dnsmasq`を作成するために、以下のシェルコマンドを実行します。
```bash
sudo tee /etc/dnsmasq.d/wlan1-ap.conf > /dev/null <<'EOF'
interface=wlan1
bind-dynamic

# DHCP: .1-.61 (.62 is the AP, .63 is broadcast)
dhcp-range=192.168.193.1,192.168.193.61,255.255.255.192,12h
dhcp-option=option:router,192.168.193.62
dhcp-option=option:dns-server,192.168.193.62

# DNS: forward to whatever wlan0 got via DHCP (NetworkManager writes this file)
resolv-file=/etc/resolv.conf
domain-needed
bogus-priv
EOF

sudo tee -a /etc/default/dnsmasq > /dev/null <<'EOF'
IGNORE_RESOLVCONF=yes
DNSMASQ_EXCEPT="lo"
EOF
cat /etc/dnsmasq.d/wlan1-ap.conf
echo '====='
cat /etc/default/dnsmasq
```
dnsmasqをサービスとして起動するために、以下のシェルコマンドを実行します。
```bash
sudo systemctl enable dnsmasq
sudo systemctl restart dnsmasq
```

## Windows PC Setup
### A8000をUSBポートへ接続する
### A8000用のデバイスドライバーを導入する
[Netgear社のホームページ](https://support.netgear.com/support/ja/product/a8000)から最新のファームウェアをダウンロードして導入します。その際に他のWiFiアダプターの取り扱いについて訊かれたら、「いいえ、他のWiFiアダプターを無効にしません。」を選択して下さい。
### ラズパイをAPとする6GHz WiFiへ接続する
通常の手順で6GHz APを選んで接続して下さい。ラズパイのhostapdパッケージ設定ファイル`/etc/hostapd/hostapd.conf`で`ssid=`と`sae_password=`にそれぞれ指定した文字列がクライアントから接続する際のSSIDとパスワードとなります。