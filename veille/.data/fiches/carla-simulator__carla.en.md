# carla-simulator/carla

> **Open source simulator** for autonomous driving on Unreal Engine, for research.

## The problem
Training and validating autonomous driving on real roads is costly and dangerous.

## What it actually does
Simulates cities and vehicles, with configurable sensors and conditions.
Python or C++ clients drive the simulation through LibCarla.
The 3D assets are open; a native ROS 2 bridge is enabled at compile time.

## How it is wired
```mermaid
flowchart TD
  SET["CarlaSetup.sh"] --> CM["CMakeLists.txt"]
  CM --> LIB["LibCarla"]
  CM --> UE["CarlaUnreal"]
  LIB --> UE
  LIB --> PY["PythonAPI"]
  ROS["Ros2Native"] --> LIB
```

## Trying it
```bash
git clone -b ue58-dev https://github.com/carla-simulator/carla.git CarlaUE5
cd CarlaUE5
./CarlaSetup.sh --interactive
```

## Cost and gotchas
RTX 3070 or better, 16 GB of VRAM, more than 32 GB of RAM. GitHub account linked to Epic Games for the engine; long and disk-hungry build.

## What it is not
The `ue58-dev` branch differs markedly from the Unreal Engine 4.26 version.
Not embedded software for a real vehicle.

## Alternatives
The `ue4-dev` branch: Unreal Engine 4.26 version.

## For you
Worth watching: very relevant for vision or reinforcement learning applied to driving, but the required hardware is heavy.
