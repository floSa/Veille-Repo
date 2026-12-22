# Circuit-Digest/ESP-Drone

> **ESP32 drone project** flown over Wi-Fi from a phone, for electronics hobbyists.

## The problem
Building a small drone requires putting together stabilization firmware and a consistent circuit board.

## What it actually does
Provides the firmware code, a ready-to-flash binary, the KiCad files and the manufacturing bill of materials.
Common components: ESP32, MPU6050, coreless motors, plastic propellers.
The project has evolved into LiteWing, a platform that adds altitude and position hold.

## How it is wired
```mermaid
flowchart TD
  CML["esp-drone/CMakeLists.txt"] --> ESP["Firmware/esp-drone"]
  ESP --> BIN["binaire Firmware"]
  PRO["ESP32 drone.kicad_pro"] --> PCB["ESP32 drone.kicad_pcb"]
  PCB --> PROD["production bom.csv"]
  PCB --> IBOM["ibom.html"]
  BIN --> PCB
```

## Trying it
No documented command. The README points to the Circuit Digest article and to a video for assembly.

## Cost and gotchas
Free code, but the board and components have to be bought. With no declared license, reuse is not authorized by default.
The detailed explanations are on the website, not in the repository.

## What it is not
Not an autonomous drone nor a finished product.
The original version is limited to stabilization and Wi-Fi control.

## Alternatives
No repository named; the README points to the LiteWing platform for going further.

## For you
Skip it on the data / AI side: it is an electronics workshop, and the lack of a license hinders any reuse.
