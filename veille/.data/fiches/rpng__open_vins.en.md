# rpng/open_vins

> Research platform for Kalman-filter-based visual-inertial estimation, for robotics and vision.

## The problem
A robot or a drone must estimate its position by fusing cameras and an inertial unit, accurately and reliably.

## What it actually does
A sliding-window MSCKF-type extended Kalman filter fuses inertial measurements and point tracks. Supports mono, stereo and multiple cameras, calibration, static or dynamic initialization, a simulator and an evaluation suite (ATE, RPE, NEES). Builds with ROS1, ROS2 or without ROS.

## How it is wired
```mermaid
flowchart TD
  CORE["ov_core"] --> TRK["Tracking"]
  TRK --> VIO["VIO manager"]
  INIT["ov_init"] --> MSCKF["ov_msckf"]
  VIO --> PROP["Propagator"]
  VIO --> UPD["Updates"]
  MSCKF --> EVAL["ov_eval"]
  CFG["config"] --> MSCKF
```

## Trying it
```bash
# Aucune commande dans le README : voir https://docs.openvins.com/getting-started.html
```

## Cost and gotchas
Free. C++ with ROS (not listed in the prerequisites); GPL-3.0: derivative works must stay open. The latest commits are more than a year old.

## What it is not
Not a deep learning tool: estimation relies on a filter, with no neural network. A robotics domain, unrelated to classic data pipelines.

## Alternatives
VINS-Fusion: the `ov_secondary` extension reuses part of its code for loop closure.

## For you
Ignore: robotics and navigation, outside your data / AI / MLOps scope.
