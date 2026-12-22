# ESPARGOS/esp-sdr

> **Firmware** turning an ESP32 board into a software-defined radio receiver, for tinkerers and researchers.

## The problem
Capturing I/Q signals usually requires dedicated SDR hardware.

## What it actually does
It reads, through an undocumented debug path, the samples of the Wi-Fi/Bluetooth receiver.
All chips do burst captures and on-board FFTs of 256 to 2048 points.
The ESP32-S3 streams a continuous decimated flow; the experimental S31 version goes up to 40 MS/s over Ethernet.
A text protocol with CRC32 drives the board over USB or UART.

## How it is wired
```mermaid
flowchart TD
  T["main/targets receiver.c"] --> R["ring_capture.c"]
  R --> S["spectrum.c"]
  S --> B["burst_serial.c"]
  C["rx_recalibration.c"] --> R
  S31["esp32s31 streaming"] --> B
  F["firmware-targets.json"] --> P["tools/build_firmware.py"]
```

## Trying it
```bash
idf.py -B build-s3 -DIDF_TARGET=esp32s3 -DSDKCONFIG=build-s3/sdkconfig -DSDKCONFIG_DEFAULTS=sdkconfig.defaults.esp32s3 build
idf.py -B build-s3 -p /dev/ttyACM0 flash
python3 -m unittest discover -s tests
```
Without compiling: flash from the web installer then open the viewer.

## Cost and gotchas
An ESP32 board and a proper power supply. ESP-IDF is pinned to a specific commit. Part of the firmware is AI-generated.

## What it is not
Not a transmitter: receive only. Burst captures and spectra analyse only part of the signal, except for the low-rate continuous mode.

## Alternatives
No alternative repository named in the README.

## For you
Watch it if you want radio data for a low-cost signal classification project; otherwise off topic.
