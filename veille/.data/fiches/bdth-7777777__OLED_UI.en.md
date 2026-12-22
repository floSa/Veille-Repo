# bdth-7777777/OLED_UI

> **C library** of animated menus for OLED screens on microcontrollers, documented in Chinese.

## The problem
Building smooth menus on a small screen takes a lot of repetitive graphics code.

## What it actually does
Provides list or icon menus, windows and animations, driven by four keys and an optional encoder.
Does not use U8G2, and is ported by adapting GPIO, keys and delays.
The author claims more than 80 Hz on an STM32F103 for a 128x128 screen.

## How it is wired
```mermaid
flowchart TD
  HAL["OLED_UI_Core/HAL"] --> STM["STM32G031"]
  HAL --> M07["MSPM0G3507"]
  HAL --> M19["MSPM0G3519"]
  F["STM32F103 zip"] --> STM
  RD["README.md"] --> HAL
```

## Trying it
No documented command: copy the files into your project, then call `OLED_UI_Init` and `OLED_UI_MainLoop`.

## Cost and gotchas
Requires a supported microcontroller and screen; only a few models have an example. Adjust the encoding macro for UTF-8.

## What it is not
Not a finished product: the author reports bugs on ESP32 and announces a rewrite. The claimed compatibility goes beyond the available examples.

## Alternatives
- U8G2: graphics library the project chose not to use.

## For you
Skip: embedded electronics, outside data and AI.
