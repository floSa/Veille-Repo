# openthread/openthread

> Open implementation of the Thread networking protocol, published by Google, for connected devices.

## The problem
Developing a smart home product requires a certified, portable Thread network stack.

## What it actually does
Covers the Thread layers (IPv6, 6LoWPAN, 802.15.4, mesh) and the Border Router, specification 1.4.0.
SoC or network co-processor architectures, with a narrow hardware abstraction.
Nexus, toranj and unit tests; CMake or GN.

## How it is wired
```mermaid
flowchart TD
  CL["src/cli"] --> IN["include/openthread"]
  IN --> CO["src/core"]
  NC["src/ncp"] --> CO
  PX["src/posix"] --> NC
  PL["examples/platforms"] --> CO
  TP["third_party"] --> CO
```

## Trying it
No command documented in the README, which points to openthread.io.

## Cost and gotchas
Free, BSD-3-Clause. 802.15.4 hardware needed for a real network; product certification is separate.

## What it is not
Not a home automation application.
Not an application protocol: Thread only handles the network.

## Alternatives
No alternative named in the README.

## For you
Skip: embedded IoT, far from data unless you have a hardware project.
