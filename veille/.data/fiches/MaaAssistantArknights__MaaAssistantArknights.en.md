# MaaAssistantArknights/MaaAssistantArknights

> **Automation assistant** for the game Arknights through image recognition, for players.

## The problem
The game's daily tasks (battles, base, recruitment) are repetitive and long.

## What it actually does
It reads the screen and drives the device to chain battles, base rotation, recruitment, roguelike mode and JSON battle scripts.
It exposes a graphical interface, a CLI and a C API with bindings (Python, Java, Rust, Go and others).
Recognition relies on OpenCV, PaddleOCR and ONNX Runtime.

## How it is wired
```mermaid
flowchart TD
  G["GUI et CLI"] --> A["AsstCaller.cpp"]
  A --> S["Assistant.cpp"]
  S --> R["ResourceLoader.cpp"]
  S --> T["InterfaceTask.cpp"]
  T --> F["tâches combat et base"]
  F --> C["Controller.cpp"]
  F --> Rp["ReportDataTask.cpp"]
```

## Trying it
No command documented in the README: download from the official site or the Releases, then follow the getting started guide.

## Cost and gotchas
Free, AGPL-3.0 with an additional user agreement. The logo is not free.
DirectML.dll is provided for the GPU on Windows and is not covered by the AGPL.

## What it is not
Not a generic automation framework: MaaFramework is the separate project.
Foreign servers are little tested. Using bots may run against the game's rules, a point not addressed here.

## Alternatives
- MaaFramework: the same project's new generic framework.

## For you
Skip: a game bot; only the OCR and embedded vision pipeline in C++ may be inspiring.
