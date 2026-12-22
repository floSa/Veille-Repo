# UZ-SLAMLab/ORB_SLAM3

> **Real-time visual and visual-inertial SLAM library, for robotics and vision researchers.**

## The problem
Localising a camera while mapping an unknown place requires assembling tracking, optimisation and loop closure.
Relocalisation after losing tracking is a classic pitfall.

## What it actually does
Computes the trajectory from monocular, stereo or RGB-D cameras, pinhole or fisheye, with or without IMU.
Handles several maps and merges them.
Provides examples on the EuRoC and TUM-VI datasets, RealSense demos and ROS nodes.

## How it is wired
```mermaid
flowchart TD
  SYS["System.cc"] --> TRK["Tracking.cc"]
  TRK --> FEA["ORBextractor.cc"]
  TRK --> LM["LocalMapping.cc"]
  LM --> OPT["Optimizer.cc"]
  OPT --> G2O["g2o"]
  LC["LoopClosing.cc"] --> DB["KeyFrameDatabase.cc"]
  LC --> ATL["Atlas.cc"]
```

## Trying it
```bash
git clone https://github.com/UZ-SLAMLab/ORB_SLAM3.git ORB_SLAM3
cd ORB_SLAM3
chmod +x build.sh
./build.sh
```

## Cost and gotchas
C++11, Pangolin, OpenCV and Eigen3 to install; tested on Ubuntu 16.04 and 18.04, ROS Melodic.
A fast machine (i7 class) is recommended for real time; the camera must be calibrated.

## What it is not
Not a ready-to-use product nor a navigation system.
The tested environment is dated and the GPL-3.0 licence constrains commercial integration.

## Alternatives
- raulmur/ORB_SLAM2: the predecessor, without the inertial or multi-map parts.

## For you
An academic reference to know if you do embedded vision, but allow time for porting: the repository has not evolved since 2024.
