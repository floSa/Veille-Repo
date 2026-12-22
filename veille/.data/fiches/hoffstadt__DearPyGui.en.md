# hoffstadt/DearPyGui

> **Graphical interface framework** for Python, GPU-rendered, for desktop tools.

## The problem
Building a responsive desktop interface in Python, with dense plots, is painful.

## What it actually does
It exposes Dear ImGui, ImPlot and imnodes from Python.
Widgets, charts and node editor are drawn in immediate mode.
The README claims more than a million points displayed at 60 frames per second.

## How it is wired
```mermaid
flowchart TD
  DM["demo.py"] --> DP["dearpygui.py"]
  DP --> DC["dearpygui.cpp"]
  DC --> CTX["mvContext.cpp"]
  CTX --> REG["mvItemRegistry.cpp"]
  REG --> PL["mvPlotting.cpp"]
  CTX --> VL["mvViewport_linux.cpp"]
```

## Trying it
```bash
pip install dearpygui
python -m dearpygui.demo
```

## Cost and gotchas
Free, MIT. Python 3.8 64-bit minimum and a graphical display with DirectX, Metal or OpenGL.

## What it is not
Not a web framework nor a dashboard shareable by URL.
Rendering looks not very native compared to the system.

## Alternatives
No alternative named in the README.

## For you
Watch: a good choice for a local tool to inspect signals or metrics in real time.
