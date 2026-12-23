# geo-tp/ESP32-Bit-Pirate

> **Firmware** that turns an ESP32 board into a bus analyzer, for electronics hobbyists.

## The problem
Exploring an unknown component often requires a different tool for each protocol.
Writing a throwaway program for each test wastes time.

## What it actually does
A serial or web terminal accepts commands by mode: I2C, SPI, UART, CAN, JTAG, infrared, Bluetooth, Wi-Fi, Sub-GHz, RFID.
It reads and dumps EEPROMs and flash memories, and listens to several protocols.
Python scripts drive it through the serial port.
The Cardputer can run on its own, with its keyboard and screen.

## How it is wired
```mermaid
flowchart TD
  S["SerialTerminalInput.cpp"] --> C["CommandLineManager.cpp"]
  W["WebTerminalInput.cpp"] --> C
  C --> V["src/Views"]
  K["src/Controllers"] --> D["ActionDispatcher.cpp"]
  K --> G["States/GlobalState.h"]
  K --> SV["src/Services"]
  K --> V
```

## Trying it
```bash
mode
help
scan
sniff
```
These commands are typed in the firmware terminal, after flashing with the Web Flasher.

## Cost and gotchas
Free firmware, but you have to buy an ESP32 board. 3.3 V or 5 V voltages only, or you risk damaging the board.
Some radio functions (deauthentication, replay, cloning) are regulated: authorization required.

## What it is not
Not a calibrated measuring instrument, nor the original Bus Pirate, which inspired it.
Not a license to act on third-party devices. The repository seems to share its content with geo-tp/ESP32-Bus-Pirate.

## Alternatives
No third-party repository named in the README.

## For you
Skip for a data or MLOps profile: an embedded electronics tool, useful only if you debug hardware.
