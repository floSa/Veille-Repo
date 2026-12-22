# witnessmenow/ESP32-Cheap-Yellow-Display

> **Documentation and examples** for a cheap ESP32 board with a touchscreen.

## The problem
The board ships with poor software support, reduced to an archive on some random site.

## What it actually does
Guides you through setup, describes the pins and troubleshooting.
`User_Setup.h` configures the display library.
Examples in Arduino, ESP-IDF, ESPHome, Rust and LVGL.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> SETUP["SETUP.md"]
  SETUP --> US["User_Setup.h"]
  SETUP --> PINS["PINS.md"]
  US --> BAS["1-HelloWorld"]
  BAS --> PRJ["RollingClock.ino"]
  RD --> ESPH["ESPHome"]
```

## Trying it
No command documented in the README; getting started is on the setup page.

## Cost and gotchas
About 15 dollars per board. Some purchase links are affiliate links. Check that you really have the 2.8-inch version.

## What it is not
Not a product or a library: it is community support around third-party hardware.

## Alternatives
None named for this board; the author cites their earlier ESP32 Trinity, meant for LED matrices.

## For you
Electronics tinkering; only worth remembering for a home-made metrics display.
