# moveit/moveit2_tutorials

> **Official MoveIt 2 documentation with runnable examples for ROS 2 robotics.**

## The problem
Motion planning for a robotic arm is hard to learn without up-to-date, verifiable examples.

## What it actually does
Gathers tutorials, how-to guides and concepts in reStructuredText, with compilable C++ and Python code injected into the pages. A script builds the HTML site locally. Some tutorials remain to be ported from MoveIt 1.

## How it is wired
```mermaid
flowchart TD
  BL["build_locally.sh"] --> CF["conf.py"]
  CF --> TF["_scripts/tutorialformatter.py"]
  TF --> TU["doc/tutorials"]
  EX["doc/examples"] --> MG["move_group_interface/src"]
  CM["CMakeLists.txt"] --> MG
  CM --> MTC["mtc_node.cpp"]
```

## Trying it
```bash
git clone https://github.com/moveit/moveit2_tutorials.git
vcs import < moveit2_tutorials/moveit2_tutorials.repos
rosdep install -r --from-paths . --ignore-src --rosdistro rolling -y
colcon build --event-handlers desktop_notification- status- --cmake-args -DCMAKE_BUILD_TYPE=Release
```

## Cost and gotchas
Requires ROS 2, a colcon workspace and MoveIt built from source (Ubuntu 24.04 for rolling). Compilation is heavy. Separate rolling and Humble versions.

## What it is not
It is not the MoveIt library, only its documentation. Some pages may still carry the MoveIt 1 mark.

## Alternatives
None cited in the README.

## For you
Keep an eye on it only if you move toward robotics; otherwise outside the data and MLOps scope.
