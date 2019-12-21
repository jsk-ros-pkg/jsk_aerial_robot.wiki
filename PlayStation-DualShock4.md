
## PlayStation DualShock4
![PS4joy](https://github.com/tongtybj/aerial_robot/blob/285bd9c3c5db4bf503a5ac57ff1ef97e58ad3f21/images/ps4joy.png)

### Install for wireless connection
Please refer to http://cryborg.hatenablog.com/entry/2016/09/19/185501
```
$ sudo pip install ds4drv
```
### Wireless Pairing 
- No need to connect the controller with host PC via USB cable 
- But please check the bluetooth is ON in host PC as shown in following figure:
![bluetooth](https://github.com/tongtybj/aerial_robot/blob/285bd9c3c5db4bf503a5ac57ff1ef97e58ad3f21/images/bluetooth_setting.png)
- Run following command:
```
$ sudo ds4drv
```
Press the PS button and `share` simultaneously for more than 10 second, and check whether the controller is blinking. If the led of controller turns to blue than the connection is activated. 

### Option: start sixad on boots
edit `/etc/rc.local`, and add following description before `exit 0`
``` 
ds4drv 
```

### Common commands:
#### the different key bounds of dualshock4 are:
- `options` in dualshock4 = `start` in dualshock3
- `share` in dualshock4 = `select` in dualshock3

#### different commands:

| command  | action |
|:-:|:-:|
| `options`| motor arming (please do this before takeoff)|
| `share` (short push) | force landing (without xy position control, robot will descend slowly)|
| `share` (long push, > 2.0s) | halt (i.e. stop motor immediately )|
| `cross-left + circle` | takeoff (this can be received by robot only after motor arming)|
| `cross-right + square`| landing|
| `select` (short push) | force landing (without xy position control, robot will descend slowly)|
| `select` (long push, > 2.0s) | halt (i.e. stop motor immediately )|
| `triangle` | xy(horizontal) velocity control mode|
| `cross(X)` | xy(horizontal) position control mode|
| `cross-down`| xy(horizontal) attitude control mode|
| `left stick vertical`| movement in world x axis (only available in velocity/attitude control mode)|
| `left stick horizontal`| movement in world y axis (only available in velocity/attitude control mode)|
| `left stick vertical` + `L2`| movement in baselink (local) x axis (only available in velocity/attitude control mode)|
| `left stick horizontal` + `L2`| movement in baselink (local) y axis (only available in velocity/attitude control mode) |
| `right stick vertical`| movement in z axis |
| `right stick horizontal` + push `right stick`| movement in yaw axis |

For more information about ps4joy in ros, please check [here](http://cryborg.hatenablog.com/entry/2016/09/19/185501)
