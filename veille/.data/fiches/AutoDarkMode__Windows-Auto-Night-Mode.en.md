# AutoDarkMode/Windows-Auto-Night-Mode

> **Windows application** that switches between light and dark theme based on time or ambient light.

## The problem
Changing the Windows theme by hand morning and evening is repetitive.
Otherwise you keep a screen too bright at night or too dark by day.

## What it actually does
Switches the theme based on sunrise and sunset or a light sensor.
Also changes wallpaper, cursor, accent color, touch keyboard or .theme file.
Can run custom scripts, and avoids switching during a game.
An interface talks to a service that applies the changes.

## How it is wired
```mermaid
flowchart TD
  APP["AutoDarkModeApp"] --> COM["AutoDarkModeComms PipeClient.cs"]
  COM --> SVC["AutoDarkModeSvc Service.cs"]
  SVC --> HND["Handlers et Monitors"]
  SVC --> SWC["SwitchComponents"]
  SVC --> LIB["AutoDarkModeLib AdmConfig.cs"]
  APP --> LIB
```

## Trying it
```bash
winget install autodarkmode
```

## Cost and gotchas
Free, without administrator rights. Windows 10 earlier than 22H2 not supported.
The built-in update does not handle installations for all users.

## What it is not
Not a dark theme for applications that lack one: it changes Windows settings.
Nothing for Linux or macOS. The Chocolatey and Scoop packages are unofficial.

## Alternatives
None named in the README.

## For you
Skip for work tech watch: Windows workstation comfort, unrelated to data or AI.
