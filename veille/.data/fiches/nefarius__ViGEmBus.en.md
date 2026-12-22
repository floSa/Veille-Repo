# nefarius/ViGEmBus

> Windows kernel driver emulating Xbox 360 and DualShock 4 controllers, for peripheral developers.

## The problem
A game does not accept your device, or you want to replay controller inputs. Without a virtual driver, you need proxy DLLs or hooking.

## What it actually does
The driver creates virtual USB devices that Windows and games see as real controllers.
`busenum.cpp` creates the devices, `XusbPdo.cpp` and `Ds4Pdo.cpp` carry their behaviours, `Queue.cpp` processes the requests.
The ViGEmClient library complements the driver. The project is announced as retired by its author.

## How it is wired
```mermaid
flowchart TD
  drv["sys/Driver.cpp"] --> bus["sys/busenum.cpp"]
  bus --> pdo["sys/buspdo.cpp"]
  pdo --> xusb["sys/XusbPdo.cpp"]
  pdo --> ds4["sys/Ds4Pdo.cpp"]
  xusb --> q["sys/Queue.cpp"]
  ds4 --> q
```

## Trying it
No command documented. The README points to a signed Windows installer, or to building in Visual Studio 2019 with the WDK.

## Cost and gotchas
Free, BSD-3-Clause. Building requires Visual Studio, WDK, DMF, and signing the driver (otherwise test mode). Versions 1.17 and later: Windows 10/11 only.

## What it is not
Not a maintained project: it is retired and archived.
Not a cross-platform tool, Windows only.

## Alternatives
No maintained alternative named in the README.

## For you
Skip it: an abandoned Windows driver, unrelated to data or MLOps.
