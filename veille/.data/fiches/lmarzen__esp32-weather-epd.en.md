# lmarzen/esp32-weather-epd

> Low-power e-paper **weather station** for ESP32, to build yourself.

## The problem
A permanent weather display uses too much battery or depends on a closed commercial device.

## What it actually does
Queries OpenWeatherMap (One Call and air pollution), reads temperature and humidity with a BME280 and displays on a 7.5-inch screen. About 14 µA in sleep and 6 to 12 months on 5000 mAh. Configurable languages, units and formats.

## How it is wired
```mermaid
flowchart TD
  API["API OpenWeatherMap"] --> SRC["platformio/src"]
  CRT["cert/cert.py"] --> SRC
  FNT["fontconvert"] --> INC["platformio/include"]
  ICO["icons generate script"] --> INC
  INC --> SRC
  LIB["platformio/lib"] --> SRC
```

## Trying it
No shell command: open the `platformio` folder in VSCode, adjust `config.cpp` then upload with PlatformIO.

## Cost and gotchas
Hardware to buy (ESP32, screen, adapter, sensor, battery). The One Call 3.0 key gives 1,000 calls a day; cap this quota to avoid a bill. Non-standardised JST polarity.

## What it is not
It is not a finished product: wiring, adapter switches and compilation are left to do. Without Wi-Fi or API, nothing is displayed.

## Alternatives
None named in the README.

## For you
Pleasant electronics tinkering, with no value for data or AI work.
