# torvalds/GuitarPedal

> Digital **guitar pedal** with software effects, with KiCad hardware and a web editor, for tinkerers.

## The problem
A pedal without a screen is hard to adjust, and a pedal with a screen becomes painful to drive with two buttons.

## What it actually does
Firmware on RP2354A with a TI codec: about twenty effects routable in any chosen order, eight scenes in memory.
A web page adjusts the pedal over USB or Bluetooth MIDI; it is built from the description sent by the hardware.
The test bench compiles the same audio code on your computer.

## How it is wired
```mermaid
flowchart TD
  AU["Audio/biquad.h"] --> EF["Effects/signal_chain.h"]
  EF --> PED["Firmware/pedal.c"]
  PED --> USB["usb-device.c"]
  USB --> MID["midi/midi.h"]
  MID --> APP["WebMIDI/app.js"]
  EF --> VAL["Validation/bench"]
  PCB["pedal.kicad_pcb"] --> PED
```

## Trying it
```bash
git clone https://github.com/torvalds/GuitarPedal.git
cd GuitarPedal
echo unified > board.local
make prep
make
make check
```

## Cost and gotchas
Free, GPL-2.0, but the board has to be manufactured. ARM cross toolchain required; the Nordic SDK weighs about 7.5 GB.
Build tested on Linux only.

## What it is not
Not a commercial product ready to plug in.
The expression jack is read but does not act on anything yet.

## Alternatives
None named in the README.

## For you
Read it for the method: a bench that tests the real embedded code with measurements is a model, even outside audio.
