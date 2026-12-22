# eclipse-iceoryx/iceoryx2

> **Zero-copy inter-process communication**, Rust core, C, C++ and Python bindings.

## The problem
Exchanging large volumes between processes over sockets copies the data and adds latency.
Hand-managed shared memory is delicate.

## What it actually does
Publish/subscribe, request/response, events and blackboard through shared memory.
The core is layered: POSIX porting, building blocks, abstraction, service API.
A CLI and ROS2 and Zenoh gateways complete the set.

## How it is wired
```mermaid
flowchart TD
  P["iceoryx2-pal/posix"] --> B["iceoryx2-bb"]
  B --> C["iceoryx2-cal"]
  C --> K["iceoryx2/src"]
  K --> F["iceoryx2-ffi/c"]
  F --> PY["ffi/python"]
  F --> CX["iceoryx2-cxx"]
  K --> I["ros2 et zenoh"]
```

## Trying it
No command documented in this README excerpt; see the iceoryx2 book and the examples folder.

## Cost and gotchas
Free; commercial support offered.
Check the coverage for your platform; the pipeline is only planned.

## What it is not
It is not a network message broker: the host-to-host link is a separate component.
Go, Java and TypeScript are only planned.

## Alternatives
- eclipse-iceoryx/iceoryx: the older version, with more platforms according to the README.

## For you
Worth watching for passing images or tensors between inference processes in Python or Rust without copying them.
