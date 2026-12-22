# Livox-SDK/livox_ros_driver2

> **ROS and ROS2 driver** for connecting Livox LiDARs, for roboticists.

## The problem
Without a driver, data from a Livox LiDAR is not available in ROS.

## What it actually does
Reads the sensor's packets and publishes point clouds in PointCloud2 or Livox format. Launch and JSON files set model, ports, frequency and extrinsic parameters, including for several sensors.

## How it is wired
```mermaid
flowchart TD
  LR["launch_ROS1 et ROS2"] --> DN["driver_node.cpp"]
  CJ["config/MID360_config.json"] --> PC["parse_cfg_file"]
  DN --> PC
  DN --> LL["lds_lidar.cpp"]
  LL --> CB["livox_lidar_callback.cpp"]
  CB --> PH["pub_handler.cpp"]
  PH --> LD["lddc.cpp"]
```

## Trying it
```bash
git clone https://github.com/Livox-SDK/livox_ros_driver2.git ws_livox/src/livox_ros_driver2
source /opt/ros/humble/setup.sh
./build.sh humble
ros2 launch livox_ros_driver2 rviz_HAP_launch.py
```

## Cost and gotchas
You need a Livox sensor, Ubuntu, ROS and Livox-SDK2 installed separately. The repository must be placed in `src/`.

## What it is not
According to the publisher, a debugging tool not advised for production. It does neither mapping nor perception.

## Alternatives
None cited in the README.

## For you
Skip unless you have a robotics project with this hardware, since it has no use without the sensor.
