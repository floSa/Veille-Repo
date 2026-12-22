# IntelRealSense/realsense-ros

> A ROS 2 driver for RealSense depth cameras, for robotics and vision.

## The problem
Using a RealSense camera in a ROS system requires publishing streams, calibrations and transforms.

## What it actually does
Publishes color, depth, infrared and IMU on topics, with services and parameters adjustable on the fly.
Applies filters, depth alignment and point clouds.
Handles multiple cameras, rosbag replay and a lifecycle node mode.

## How it is wired
```mermaid
flowchart TD
  SRC["base_realsense_node.cpp"] --> MSG["realsense2_camera_msgs"]
  CMK["CMakeLists.txt"] --> SRC
  URDF["realsense2_description"] --> LAUN["view_model.launch.py"]
  RGBD["realsense2_rgbd_plugin"] --> MSG
  TST["test"] --> SRC
```

## Trying it
```bash
git clone https://github.com/realsenseai/realsense-ros.git -b ros2-master
colcon build
ros2 launch realsense2_camera rs_launch.py
```

## Cost and gotchas
You need a RealSense camera, ROS 2 and the librealsense2 SDK.
The repository has moved to the realsenseai organization; the redirect is not guaranteed.

## What it is not
ROS 1 is no longer supported, and Windows is not officially supported.
Enabling the lifecycle mode disables the compressed image topics.

## Alternatives
No external alternative named; the `ros1-legacy` branch remains for ROS 1.

## For you
Relevant if you do 3D vision or robotics with this hardware, otherwise not applicable.
