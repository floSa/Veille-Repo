# ocornut/imgui

> **Immediate-mode graphical interface** in C++ for embedded debugging and visualisation tools.

## The problem
Adding a settings panel to an engine or 3D application with a classic interface forces you to keep duplicate state in sync.

## What it actually does
The code calls widgets every frame; the library produces vertex buffers that the application displays.
It has no external dependency and provides backends for DirectX, Metal, OpenGL, Vulkan, WebGPU, GLFW and SDL.

## How it is wired
```mermaid
flowchart TD
  app(("Application")) --> api["imgui.h"]
  api --> ctx["imgui.cpp"]
  ctx --> widgets["imgui_widgets.cpp"]
  ctx --> draw["imgui_draw.cpp"]
  platform["Platform backends"] --> ctx
  draw --> renderer["Renderer backends"]
  renderer --> gpu{{"Graphics API"}}
```

## Trying it
No command documented: add the `imgui*.cpp` and `imgui*.h` files to your project, then call `ImGui::ShowDemoWindow()`.

## Cost and gotchas
Free under MIT, with a call for sponsorship. C++ and a render loop are required.

## What it is not
Not meant for an end-user interface: no accessibility or right-to-left text. Python bindings are third-party.

## Alternatives
No alternative repository named in the README.

## For you
Interesting only for a real-time visualisation tool in C++ or via a Python binding; not for classic dashboards.
