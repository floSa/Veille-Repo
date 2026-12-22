# awalol/DS5Dongle

> **Pico 2 W firmware** that makes a wireless DualSense controller appear as wired.

## The problem
Over direct Bluetooth, the DualSense loses features reserved for the wired link, such as HD haptics.

## What it actually does
Connects to the controller over Bluetooth and presents it to the computer over USB.
HD haptics, headphone and speaker output, microphone exposed as an audio input.
Customisable shortcuts, optional PC wake-up, settings via a web page.

## How it is wired
```mermaid
flowchart TD
  bt["src/bt.cpp"] --> main["src/main.cpp"]
  main --> fake["src/fake_ds5.h"]
  fake --> usb["src/usb.cpp"]
  main --> audio["src/audio.cpp"]
  main --> btn["src/button_remap.cpp"]
  cfg["src/config.cpp"] --> main
```

## Trying it
```bash
git submodule update --init --recursive
cmake --build build --target ds5-bridge
python tools/config_tool.py shortcut
```

## Cost and gotchas
Buy a Pico 2 W; drag the `.uf2` file over after holding BOOTSEL.
Slight audio stutters are reported; wake-up only works from S3 sleep.

## What it is not
Not a Sony product.
The first-version Pico W only offers haptics, with no speaker.

## Alternatives
- SundayMoments/DS5_Bridge: more audio, light and button settings.
- MarcelineVPQ/DS5Dongle-OLED-Edition: with OLED screen.
- snipem/DS4Dongle: for a DualShock 4.

## For you
Skip for work: a gaming hardware gadget.
