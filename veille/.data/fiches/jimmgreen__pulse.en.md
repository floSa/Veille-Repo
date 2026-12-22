# jimmgreen/pulse

> Tabbed **Windows file manager** with indexed search and quick preview.

## The problem
Windows Explorer struggles to search the whole disk quickly, compare folders and preview varied formats.

## What it actually does
Tabs, up to four panes, folder comparison and text comparison.
File name search through the PulseIndex index and content search in PDFs and Office documents.
Preview with the space bar, including CSV, XLSX, JSON and Jupyter notebooks.

## How it is wired
```mermaid
flowchart TD
  APPD["src/app/"] --> UI["src/ui/ Direct2D"]
  APPD --> IDX["src/index/"]
  APPD --> NAT["native/ crates Rust"]
  APPD --> EXD["extensions/desktop/"]
  EXD --> SDK["sdk/"]
  CM["CMakeLists.txt"] --> APPD
```

## Trying it
```bash
.\build_release.bat
.\build\pulse.exe
```
Otherwise, the `PulseSetup` installer from the releases page.

## Cost and gotchas
Windows 8.1, 10 or 11, 64-bit. The indexing service requires administrator rights at installation.
Updates go first through third-party mirrors (ghproxy.net, gh-proxy.com), with signature checking.

## What it is not
It is not cross-platform.
Project created in August 2026 with 415 open tickets; no more portable version since 1.0.58.

## Alternatives
None cited in the README.

## For you
Worth watching if you work on Windows, for the CSV and notebook preview, but the project is still young.
