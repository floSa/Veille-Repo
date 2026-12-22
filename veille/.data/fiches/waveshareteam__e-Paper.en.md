# waveshareteam/e-Paper

> **Drivers and examples** for Waveshare electronic ink displays on Raspberry Pi, Arduino and STM32.

## The problem
Each display model has its protocol and initialisation sequence.
Starting from scratch from the datasheet is slow.

## What it actually does
It provides C and Python code for Raspberry Pi and Jetson Nano, Arduino (UNO R3 and R4) and STM32 examples.
New displays each have their own standalone folder in `E-paper_Separate_Program`.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> S["E-paper_Separate_Program"]
  R --> C["RaspberryPi_JetsonNano/c"]
  C --> P["RaspberryPi_JetsonNano/python"]
  R --> A["Arduino"]
  R --> T["STM32F103ZET6"]
```

## Trying it
No command documented in the README; it points to the Waveshare site.

## Cost and gotchas
You need to buy a compatible display and board.
No licence declared, and the latest displays have no Arduino UNO R3 example.

## What it is not
It is not a unified library: the code is split by board and by display.
The README documentation is very thin.

## Alternatives
Undocumented: the README names no competitor.

## For you
Skip unless you are tinkering with an e-ink dashboard using this hardware, as the interest is limited to these displays.
