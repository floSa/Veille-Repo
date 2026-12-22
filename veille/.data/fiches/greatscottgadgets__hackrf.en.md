# greatscottgadgets/hackrf

> **Hardware design and software for HackRF, a low-cost open source software-defined radio.**

## The problem
Experimenting with radio signals required specialised, closed hardware.

## What it actually does
Provides the board designs, the USB firmware, the programmable logic, the `libhackrf` library and host tools such as `hackrf_transfer` and `hackrf_sweep` to receive, transmit and sweep frequencies.

## How it is wired
```mermaid
flowchart TD
  tools["hackrf-tools"] --> lib["hackrf.c"]
  lib --> usb["hackrf_usb.c"]
  usb --> trx["usb_api_transceiver.c"]
  trx --> sgpio["sgpio.c"]
  trx --> rf["rf_path.c"]
  sgpio --> fpga["standard.py"]
  rf --> hw["hardware/hackrf-one"]
```

## Trying it
No usage command in the README. For the documentation:
```bash
sudo apt install latexmk texlive-latex-extra
make latexpdf
```

## Cost and gotchas
You must buy or build the hardware. Radio transmission is regulated. Technical support announced within two weeks. GPL-2.0.

## What it is not
Not software usable without the board, nor a ready-to-use consumer receiver.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have a radio signal processing project, where it would serve to build datasets.
