## Configuration
###  X86_64 (e.g. upboard)
- https://github.com/IntelRealSense/librealsense/blob/master/scripts/setup_udev_rules.sh
- `$ git clone https://github.com/IntelRealSense/librealsense.git`
- `$ cd librealsense & ./scripts/setup_udev_rules.sh`
###  Nvidia Jetson TX2:
- Please refer to [here](https://github.com/atinfinity/lab/wiki/librealsense-sdk-install-jetsontx2#%E6%9C%80%E6%96%B0%E7%89%88cmake%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB).

## Basic usage:
- RGBD pointcluod:
```
$ roslaunch  aerial_robot_perception realsence.launch enable_pointcloud:=true aligh_depth:=false depth_registered_processing:=true alighn_depth:=true
```
- Plane detect:
```
$ roslaunch aerial_robot_perception　hydrus_ceil_detect_real.launch nodelet_manager_name:=/camera/realsense2_camera_manager launch_manager:=false cloud_input:=/camera/depth_registered/points camera_info:=/camera/depth/camera_info
  ```
