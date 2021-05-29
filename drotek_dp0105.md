## Core Chip
[blox NEO-M9N series](https://www.u-blox.com/en/product/neo-m9n-module)

## Pin assignment
```
URAT: 5V(Orange), GND(Black), TX (White), RX (Yellow)
I2C: SCL (Red), SDA (Green)
```
 
## Software for configuration

We need to use [U-Center](https://www.u-blox.com/ja/product/u-center-windows) to change configuration in Windows

## Change configuration

### Use customized uart-usb cable to connect with sensor module (TODO: please add picture here)
### U-Center for configuration 

Select proper port from the left-top "connector" icon and also the baudrate from neighboring "signal" icon.

When the connection is established, the "connector" icon will turn to be green.

#### Method1 (recommended): load configuration file 
1. Click `Tools/Receiver Configration`:
![test](http://drive.google.com/uc?export=view&id=1Yywe2F1NvNlroDjdU5P-4TkzvO7RcpaY)
2. Load the configuration file and click `Transfer file -> GNSS` (TODO: please rename the configuration file)
![test](http://drive.google.com/uc?export=view&id=1y0A5u3QCPxUYBkUN6tQgrO9GqT3mc6sn)

#### Method2: manually modify configuration one by one

1. Rates: 
   - Time Source: `1-GPS time`
   - Measurement Period: `101[ms]`(9.9Hz). See [this issue]( https://portal.u-blox.com/s/question/0D52p0000AOK91vCQD/can-neom9n-only-use-16-satellites-with-nav-update-rate-5hz)
   - Please click `send` to apply the change every time:
     ![test](http://drive.google.com/uc?export=view&id=1amr5bIUnDjSCcAz7HLlMIKBK6n0S3csn)

2. UBX-CFG(Config)-MSG(Messages)
        - Message: `01-07 NAV-PVT` 
          UART1:   check `☑`(i.e., 1)
        - Message: `01-06 NAV-SOL`
          UART1:   uncheck `☑`(i.e., 0)
        - Please click `send` to apply the change every time:
      ![test](https://github.com/JSKAerialRobot/aerial_robot/blob/master/images/gps_ublox_cfg_msg.png) 
 
3. UBX-CFG(Config)-PRT(Ports)
       - Baudrate: `19200`
       - Please click `send` to apply the change every time:
      ![test](https://github.com/JSKAerialRobot/aerial_robot/blob/master/images/gps_ublox_cfg_port.png) 
 
4. UBX-CFG(Config)-CFG(Configuration)
       - Check `Save current configuration` and Click `Send`
      ![test](https://github.com/JSKAerialRobot/aerial_robot/blob/master/images/gps_ublox_cfg_save.png) 

5. Export configuration file:
    from `Tools/Receiver Configuration`, fill `DROTK_DP0105_M9N.txt` and click `Transfer GNSS -> file`
      ![test](http://drive.google.com/uc?export=view&id=17lqbrI-3sg_yr7LvwflSXMg_YgpQX--R)