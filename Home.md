# Welcome to the CATS wiki!

## Hardware
#### モータ
- TF-M30-24-3500-G15L/R
    - ギア比は45:1
    - 最高速度は0.65m/s程度(無負荷で1.0m/s)

#### モータドライバ
- TF-2MD3-R6
    - ファームウェア更新済み

#### センサ
- Velodyne HDL-32E
- MicroStrain 3DM-GX3-45
- UTM-30LX-EW
- Logicool C920r * 3
    - USBハブに繋いではならない

#### 電源
- 24V(max時28V程度)
- 1.1kWh
- 主電源を落としてから充電すること

#### PC
- CPU:intel core i7-6700
- GPU:nvidia GeForce 1050Ti
- メモリ:
- ストレージ:m.2 SSD 1TB

#### その他
- ラズパイ2B

## Software
- パス
    - todo:lookuptable作り直す
- ローカリ
- 一時停止関連
    - /pauseにstd_msgs::Emptyを送ると一時停止
    - /pause/restartにstd_msgs::Emptyを送ると走行再開
        - keyboard_interfaceのターミナルをアクティブにして,space+enter