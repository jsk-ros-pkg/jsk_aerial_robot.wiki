## Basic Setting
- [udev](https://github.com/JSKAerialRobot/aerial_robot/wiki/udev)
- [rqt](https://github.com/JSKAerialRobot/aerial_robot/pull/357)

## Sensors 
### 1. Range sensor for altitude
- [LeddarOne](https://github.com/JSKAerialRobot/aerial_robot/wiki/leddarone)

### 2. GPS
#### 2.1 GPS with Magnetometer module

- [Holybro M8N](https://github.com/JSKAerialRobot/aerial_robot/wiki/Holybro-M8N) (deprecated)
- [DP0105 (NEO-M9N GPS + LIS3MDL Magnetometer](https://github.com/JSKAerialRobot/aerial_robot/wiki/DROTEK-DP0105) (out of production)

#### 2.2 RTK GPS

- [Holybro M8P/ ZED F9P](https://github.com/JSKAerialRobot/aerial_robot/wiki/RTK-GPS-Holybro-M8P)


### 3. Magnetometer

#### 3.1 embedded magnetometer in GPS module
   - [LIS3MDL (in DROTCK DP0105/DP0801)](https://www.st.com/ja/mems-and-sensors/lis3mdl.html)
   - [HMC5883](https://belchip.by/sitedocs/10882.pdf) (stop production -> QMC5883, too noisy)

#### 3.2 magnetic declination

   - rqt: please refer to [this PR](https://github.com/JSKAerialRobot/aerial_robot/pull/395)
   - find correct declination [here](https://www.magnetic-declination.com/Japan/Tokyo/1348515.html)
       - Tokyo: +0.1335 rad (west 7.65 deg)
       - This means that a compass in Tokyo points 7 degrees west of true north.

### 4. VIO sensor

- [Realsense T265](https://github.com/JSKAerialRobot/aerial_robot/wiki/Realsense-T265)

- [ZED stereo camera](https://github.com/JSKAerialRobot/aerial_robot/wiki/ZED-Stereo-Camera)

### 5. RGBD sensor

- [Realsense D435](https://github.com/JSKAerialRobot/aerial_robot/wiki/Realsense-D435)