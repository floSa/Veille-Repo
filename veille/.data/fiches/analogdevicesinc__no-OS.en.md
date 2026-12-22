# analogdevicesinc/no-OS

> **Bare-metal framework** from Analog Devices with component drivers, for microcontrollers and FPGAs.

## The problem
Without Linux, integrating an ADI component means writing a driver and code specific to each microcontroller.

## What it actually does
It provides platform-independent drivers and an abstraction layer for Xilinx, Intel, Maxim, STM32, ADuCM3029 and Raspberry Pi Pico.
Example projects can be flashed onto evaluation boards.
IIO and network modules make it possible to expose the data.

## How it is wired
```mermaid
flowchart TD
  bc["board_configs/"] --> prj["projects/"]
  prj --> drv["drivers/"]
  drv --> plt["drivers/platform/"]
  drv --> inc["include/no_os_*.h"]
  prj --> iio["iio/"]
  iio --> net["network/"]
```

## Trying it
```bash
git clone https://github.com/analogdevicesinc/no-OS
```
The rest depends on the platform and is in the online build guide.

## Cost and gotchas
Free, but you need an evaluation board and the platform's toolchain.
GitHub does not identify the license; the release branch is recommended for stability.

## What it is not
It is neither an operating system nor an RTOS.
ADI's Linux drivers are a separate effort.

## Alternatives
No alternative named in the README.

## For you
Skip outside embedded electronics; it only helps if your data acquisition goes through ADI hardware.
