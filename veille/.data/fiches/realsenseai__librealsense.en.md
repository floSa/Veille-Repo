# realsenseai/librealsense

> **SDK for RealSense depth cameras, for robotics, 3D scanning and vision.**

## The problem
Using a stereo camera means managing streams, calibration and drivers per platform.
Without an SDK, depth is unusable.

## What it actually does
Streams color and depth and provides intrinsic and extrinsic calibration.
C and C++ API, with Python, ROS 2, C#, Unity and REST wrappers.
Visualization and quality measurement tools; optional CUDA or ROCm acceleration.

## How it is wired
```mermaid
flowchart TD
  LX["src/linux"] --> CORE["src/core"]
  DS["src/ds"] --> CORE
  CORE --> PROC["src/proc"]
  CORE --> API["include/librealsense2"]
  API --> WR["wrappers"]
  API --> TL["tools/realsense-viewer"]
  UT["unit-tests"] --> API
```

## Trying it
```bash
pip install pyrealsense2
git clone https://github.com/realsenseai/librealsense.git
cd librealsense
mkdir build && cd build
cmake ..
cmake --build .
```

## Cost and gotchas
You need a RealSense camera, a hardware purchase.
The master branch also receives betas, and APT users must update the key after the change of organization.

## What it is not
Not compatible with other cameras according to the README.
Some recent libraries (Perception Studio) are closed.

## Alternatives
None cited in the README.

## For you
Worth taking if you have this camera for a 3D vision project: the Python API gives depth in a few lines; otherwise not relevant.
