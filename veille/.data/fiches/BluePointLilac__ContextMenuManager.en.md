# BluePointLilac/ContextMenuManager

> **Windows context menu manager**, for users who want to clean it up or customize it.

## The problem
The Windows right-click menu gets cluttered with entries added by software, which are painful to remove through the registry.

## What it actually does
Enables, disables, renames, changes the icon of, or deletes entries for files, folders, New, Send to, Open with, WinX and IE, and adds new ones. It reads and modifies the registry.

## How it is wired
```mermaid
flowchart TD
  P["Program.cs"] --> M["MainForm.cs"]
  M --> S["ShellList.cs"]
  M --> O["OpenWithList.cs"]
  S --> I["ShellItem.cs"]
  I --> R["RegistryEx.cs"]
  M --> U["Updater.cs"]
```

## Trying it
No documented command: download the zip or exe from the GitHub or Gitee releases.

## Cost and gotchas
Free. Requires .NET Framework 3.5 or 4.0, and the registry modifications may trigger a Windows Defender alert.

## What it is not
Not a cleaner for badly uninstalled software. The author advises against stacking several managers, and the announced support stops at Windows 10.

## Alternatives
Not documented.

## For you
Skip it: it is a Windows workstation tweak, with no recent commit and no link to your work.
