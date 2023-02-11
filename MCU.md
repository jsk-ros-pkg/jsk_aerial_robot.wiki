# MCU development
   - location: check [aerial_robot_nerve](https://github.com/JSKAerialRobot/aerial_robot/blob/master/aerial_robot_nerve/README.md)
   - SDK: [STM32CubeMX & STM32CubeIDE](https://github.com/JSKAerialRobot/aerial_robot/wiki/MCU-development)


# Connection via rosserial:
` $ roslaunch spinal_ros_bridge serial.launch baud:=921600 port:=/dev/ttyUSB0`

**note**: port can be `/dev/xxxx` other than `/dev/ttyUSB0`

# Build
- Make rosserial library for MCU: `$ rosrun spinal make_libraries.py`
- Launch TrueSTUDIO: `$ rosrun spinal cube_ide.h`
- Build project: Press build button
- Write firmare: connect SPINAL via ST-Link and press debug button

## configuration & calibration 

### using gui (recommended )
 check [this page](https://github.com/JSKAerialRobot/aerial_robot/wiki/rqt)
### using cui
 check [this page](https://github.com/JSKAerialRobot/aerial_robot/wiki/rosserial_cui)

