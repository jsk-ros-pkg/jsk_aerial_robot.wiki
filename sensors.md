### GPS:
we use [blox NEO-M8N series](https://www.u-blox.com/ja/product/neo-m8-series).
The specific product is [UBLOXマイクロM8N GPSコンパスモジュール](https://hobbyking.com/jp_jp/ublox-micro-m8n-gps-compass-module-1pc.html)
But, the this one would be better:[コンパスとUbloxネオM8N GPS](https://hobbyking.com/jp_jp/ublox-neo-m8n-gps-with-compass.html)

About ``` UBLOXマイクロM8N GPSコンパスモジュール ```
```
I2C SLC(RED,COMPASS), I2C SDA(COMPASS), VCC (5V) RX, TX, GNG
```
Use [u-center](https://www.u-blox.com/ja/product/u-center-windows) to reconfigure the u-blox module.
Please check following images to find the correct configuration.
![test](https://github.com/tongtybj/aerial_robot/blob/documentation/images/gps_ublox1.png) 
![test](https://github.com/tongtybj/aerial_robot/blob/documentation/images/gps_ublox2.png) 
![test](https://github.com/tongtybj/aerial_robot/blob/documentation/images/gps_ublox3.png) 

### udev setting:
1. Execute `$ sudo udevadm info -a /dev/ttyUSBX` to get information. X is your device's number. The example is following:
```
$ sudo udevadm info -a /dev/ttyUSB0
$ 