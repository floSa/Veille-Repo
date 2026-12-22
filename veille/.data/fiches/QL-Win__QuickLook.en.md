# QL-Win/QuickLook

> **Instant preview** of files on Windows with the space bar, for everyone.

## The problem
Opening an application just to look at a file wastes time.

## What it actually does
Displays images, videos, PDF, Office, Markdown, code, archives and binaries.
A resident WPF application picks a viewer plugin depending on the file.
Integrates with Explorer and accepts `.qlplugin` plugins.

## How it is wired
```mermaid
flowchart TD
  A["App.xaml"] --> F["FocusMonitor.cs"]
  F --> W["ViewWindowManager"]
  W --> P["PluginManager.cs"]
  P --> I["IViewer.cs"]
  W --> V["ViewerWindow.xaml"]
  H["DialogHook.cpp"] --> A
```

## Trying it
```powershell
scoop bucket add extras
scoop install quicklook
```

## Cost and gotchas
Free. The Microsoft Store version does not support Open and Save dialog boxes well.
Plugins are third-party code, to be installed with caution.

## What it is not
Not an editor, and Windows only.
The durations announced in the README are not a measured benchmark.

## Alternatives
No alternative named apart from macOS Quick Look.

## For you
Keep an eye on it: desktop comfort for skimming files, with no effect on your pipelines.
