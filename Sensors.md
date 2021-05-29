## Basic Setting
- [udev](https://github.com/JSKAerialRobot/aerial_robot/wiki/udev)
- [rqt](https://github.com/JSKAerialRobot/aerial_robot/pull/357)

## Sensors 
### 1. Range sensor for altitude
- [LeddarOne](https://github.com/JSKAerialRobot/aerial_robot/wiki/leddarone)

### 2. GPS
#### 2.1 GPS with Magnetometer module

- [Holybro M8N](https://github.com/JSKAerialRobot/aerial_robot/wiki/holybro_m8n) (deprecated)
- [DP0105 (NEO-M9N GPS + LIS3MDL Magnetometer](https://github.com/JSKAerialRobot/aerial_robot/wiki/drotek_dp0105) (out of production)

#### 2.2 RTK GPS

- [Holybro M8P](https://github.com/JSKAerialRobot/aerial_robot/wiki/rtk_gps_holybro_m8p)


### 3. Magnetometer

#### 3.1 embedded magnetometer in GPS module
   - [LIS3MDL (in DROTCK DP0105/DP0801)](https://www.st.com/ja/mems-and-sensors/lis3mdl.html)
   - [HMC5883](https://belchip.by/sitedocs/10882.pdf) (stop production -> QMC5883, too noisy)

#### 3.2 magnetic declination

   - rqt: please refer to [this PR](https://github.com/JSKAerialRobot/aerial_robot/pull/395)
   - find correct declination [here](https://www.magnetic-declination.com/Japan/Tokyo/1348515.html)
       - Tokyo: -0.1335 rad (-7.65 deg)
----------------------

### ZED stereo camera
#### how to reset the visual odometry during flight:
execute following commands in order:
```
$ rosservice call /zed/reset_tracking "{}"
$ rosservice call /zed/reset_odometry "{}" 
```
------------------------

### Realsense
#### For X86_64 (e.g. upboard), you have to setup the udev:
- https://github.com/IntelRealSense/librealsense/blob/master/scripts/setup_udev_rules.sh
- `$ git clone https://github.com/IntelRealSense/librealsense.git`
- `$ cd librealsense & ./scripts/setup_udev_rules.sh`
#### For Nvidia Jetson TX2:
- Please refer to [here](https://github.com/atinfinity/lab/wiki/librealsense-sdk-install-jetsontx2#%E6%9C%80%E6%96%B0%E7%89%88cmake%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB).
#### Basic command for different sensors:
  - realsense t265:
  ```
  $ roslaunch realsense2_camera rs_t265.launch
  ```
  - realsense d435/d435i:
  
  ```
$ roslaunch  aerial_robot_perceptionrealsence.launch enable_pointcloud:=true aligh_depth:=false depth_registered_processing:=true alighn_depth:=true
```
- Plane detect:
```
$ roslaunch aerial_robot_perception　hydrus_ceil_detect_real.launch nodelet_manager_name:=/camera/realsense2_camera_manager launch_manager:=false cloud_input:=/camera/depth_registered/points camera_info:=/camera/depth/camera_info
  ```
