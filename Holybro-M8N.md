## Core Chip
[blox NEO-M8N series](https://www.u-blox.com/ja/product/neo-m8-series)

## Pin assignment

`I2C SLC(RED,COMPASS), I2C SDA(COMPASS), VCC (5V) RX, TX, GNG`
 
## Software for configuration

We need to use [U-Center](https://www.u-blox.com/ja/product/u-center-windows) to change configuration in Windows

## Change configuration

   1. Use following uart-usb cable to connect with sensor module:
      ![test](https://github.com/JSKAerialRobot/aerial_robot/blob/master/images/gps_ublox_cable.jpg) 
   2. **note**: please click `send` to apply the change every time:
   3. Rates: 
        - Time Source: `1-GPS time`
        - Measurement Period: `100[ms]`(**important!**)
             - **However**, for M9 series (e.g., M9N), we need to set to 101[ms] (9.9Hz). See [this issue]( https://portal.u-blox.com/s/question/0D52p0000AOK91vCQD/can-neom9n-only-use-16-satellites-with-nav-update-rate-5hz)
      ![test](https://github.com/JSKAerialRobot/aerial_robot/blob/master/images/gps_ublox_cfg_rate.png) 
   4. UBX-CFG(Config)-MSG(Messages)
        - Message: `01-07 NAV-PVT` 
          UART1:   check `☑`(i.e., 1)
        - Message: `01-06 NAV-SOL`
          UART1:   uncheck `☑`(i.e., 0)
      ![test](https://github.com/JSKAerialRobot/aerial_robot/blob/master/images/gps_ublox_cfg_msg.png) 
   5. UBX-CFG(Config)-PRT(Ports)
        - Baudrate: `19200`
      ![test](https://github.com/JSKAerialRobot/aerial_robot/blob/master/images/gps_ublox_cfg_port.png) 
   6. UBX-CFG(Config)-CFG(Configuration)
        - Check `Save current configuration` and Click `Send`
      ![test](https://github.com/JSKAerialRobot/aerial_robot/blob/master/images/gps_ublox_cfg_save.png) 

