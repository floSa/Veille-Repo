# LingCore/WinShun

> File search and launcher for Windows: double Ctrl, instant results, pinyin included.

## The problem
Native Windows search is slow and does not handle Chinese filenames or document contents well.

## What it actually does
Indexes NTFS through the master file table (MFT): millions of files in seconds. Searches names, pinyin, content (Word, PDF, Excel, code), applications, settings, clipboard history. Plugins (translation, OCR, local models) and three agent skills (`ws`).

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart LR
  A["Double Ctrl"] --> B["Boîte de recherche"]
  B --> C["Index MFT / USN"]
  B --> D["Contenu des fichiers"]
  B --> E["Plugins"]
  F["ws (CLI)"] --> C
```

## Trying it
```powershell
winget install LingCore.WinShun
scoop bucket add winshun https://github.com/LingCore/WinShun
scoop install winshun
```
```bash
npx skills add LingCore/WinShun
```

## Cost and gotchas
Free. Windows 10/11 64-bit only. Unsigned installer. Daily anonymous statistics and version check to lcstp.com (can be disabled). Build: Visual Studio 2022, Qt 6.8, CMake. README provided is truncated.

## What it is not
Not cross-platform; not a code or data indexing tool. Translation and AI plugins may send text to a service you choose.

## Alternatives
Everything and Listary, compared in the README FAQ.

## For you
Ignore: useful to a Windows user who searches many files, but neither data nor MLOps; Everything already covers the need.
