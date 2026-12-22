# valinet/ExplorerPatcher

> **Modification** of the Windows shell that brings back the Windows 10 style taskbar and Start menu.

## The problem
Windows imposes its taskbar, Start menu and Alt+Tab, with few native settings.
The system offers no way back to the Windows 10 behaviour.

## What it actually does
An installer stops `explorer.exe`, copies the files, then applies the patches to the shell.
A "Properties" window lets you choose the style of the taskbar, Start menu and Alt+Tab.
The program also includes a weather flyout and an update mechanism.
Uninstalling goes through Properties, Control Panel or `ep_setup.exe /uninstall`.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> S["ep_setup.c"]
  S --> P["dllmain.c"]
  U --> G["GUI.c"]
  G --> UP["updates.cpp"]
  P --> T["Taskbar10.cpp"]
  P --> M["StartMenu.c"]
  P --> W["ep_weather_host.c"]
```

## Trying it
```bash
ep_setup.exe /uninstall
```
No install command: you download `ep_setup.exe` (or `ep_setup_arm64.exe`) from the Releases and run it. The command above uninstalls.

## Cost and gotchas
Free, donations suggested. Asks for administrator elevation and restarts the explorer.
Some features are missing depending on the Windows version; each new build can break patches.

## What it is not
Neither a theme nor an official setting: it changes the shell's behaviour.
Irrelevant outside Windows. 388 open issues in the catalogue.

## Alternatives
None named in the README.

## For you
Off topic for data or AI work: it is Windows desktop comfort, to install only if the taskbar really bothers you.
