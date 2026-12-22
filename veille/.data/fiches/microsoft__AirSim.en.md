# microsoft/AirSim

> **Drone and car simulator** on Unreal Engine, for autonomous AI research.

## The problem
Testing vision and reinforcement learning on real vehicles is expensive and breaks hardware.

## What it actually does
Unreal plugin (Unity experimental) with a C++ core, AirLib, controllable through an RPC API in Python, C++, C# and Java. Software or hardware-in-the-loop simulation with PX4 and ArduPilot, collection of images, depth, segmentation and weather.

## How it is wired
```mermaid
flowchart TD
  PY["PythonClient"] --> AL["AirLib"]
  RL["reinforcement_learning"] --> PY
  RO["ros2/src"] --> AL
  UE["Unreal/Plugins"] --> AL
  AL --> MV["MavLinkCom"]
  AL --> SG["SGM stéréo"]
```

## Trying it
No command documented in the README: download the binaries (Windows, Linux) or build via the documentation.

## Cost and gotchas
Free; you need Unreal and, in practice, a GPU. The README announces "Project AirSim" as news, a sign that the effort has moved elsewhere.

## What it is not
Not a standalone Python library: the simulator is heavy to install and build.

## Alternatives
Not documented.

## For you
Worth watching for generating synthetic vision data, but check the maintenance status before investing.
