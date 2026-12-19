# sabrogden/Ditto

> Clipboard history manager for Windows, for people who often copy text or images.

## The problem
The Windows clipboard only keeps the last copied item: the previous one is lost.

## What it actually does
Records every copy (text, images, HTML, custom formats) in a local SQLite database. A notification-area icon or the Ctrl+` shortcut opens the history, and you pick an item to paste it into the previous window. The code shows DLL add-ins, ChaiScript scripts run on copy, optional encryption and transfer between machines.

## How it is wired
```mermaid
flowchart TD
  APP["CP_Main.cpp"] --> V["ClipboardViewer.cpp"]
  V --> CT["CopyThread.cpp"]
  CT --> CL["Clip.cpp"]
  CL --> DB["DatabaseUtilities.cpp SQLite"]
  QP["QPasteWnd.cpp"] --> DB
  QP --> PP["ProcessPaste.cpp"]
```

## Trying it
```bash
choco install ditto
winget install -e --id Ditto.Ditto
```

## Cost and gotchas
Free. Windows only; installer, portable version, Chocolatey, winget or Windows Store. The README states: no login, no cloud, no telemetry.

## What it is not
Not cross-platform, no cloud sync. The repository has many open issues (797) for a single maintainer.

## Alternatives
No alternative named in the README.

## For you
Ignore: a Windows convenience unrelated to your data/AI work, unless you are on Windows and paste a lot of snippets.
