## joint servo motor
### dynamixel

use protocol 2.0 \
general configuration:
- `baud rate: 3`
- `return delay time: 25[ms]`
- `operating mode: 5`

* mx28AR \
**protocol**: http://support.robotis.com/jp/product/dynamixel/mx_series/mx-28at_ar.htm \
~~**gains**: [P: 64 (120) I: 0 D: 0]~~
* xh430 \
**protocol**: http://support.robotis.com/en/product/actuator/dynamixel_x/xh_series/xh430-w210_main.htm \
~~**gains**: [ P: 5000 I: 100 D: 7000]~~

## thrust rotor 
- motor specification measurement: See [here](https://github.com/tongtybj/aerial_robot/blob/master/aerial_robot_nerve/motor_test/README.md)

### ESC calibration

- `roslaunch spinal_ros_bridge serial.launch`
- Every time restart spinal, remember to publish topic to /uav_info, HydrusX example:
`rostopic pub -1 /uav_info spinal/UavInfo "motor_num: 4 uav_model: 16 baselink: 2"`
1. remove all the propeller for safety, unplugin all the ESC from power cable for safety
2. publish topic with pwm maximum value **(ESC NOT CONNECT TO Power Cable, DANGEROUS!!)**\
`rostopic pub -1 /pwm_test std_msgs/Float32 "data: 0.95"` (0.95 means 1900)
3. connect one ESC to respective power cable
![Tmotor ESC calibration introduction file](https://github.com/tongtybj/aerial_robot/blob/master/images/tmotor_esc_calib_intro.jpg)
4. wait for the voice info (as picture) and publish topic with pwm minimum value
'rostopic pub -1 /pwm_test std_msgs/Float32 "data: 0.5"' (0.5 means 1000)
5. unplugin the ESC from power cable, and start to calibrate next ESC \
- If want to test calibration results, plugin ESC and publish topic with low pwm value: \
	`rostopic pub -1 /pwm_test std_msgs/Float32 "data: 0.53"` (0.53 means 1060)
6. repeat the process 1-5 but wait for the voice info of High Timing, to change to High Timing mode
