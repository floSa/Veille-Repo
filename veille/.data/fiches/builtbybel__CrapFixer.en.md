# builtbybel/CrapFixer

> **Windows application** that disables ads, data collection and preinstalled apps, for users.

## The problem
Windows 11 arrives with ads in the Start menu, data collection and unrequested apps.
Disabling them one by one takes time.

## What it actually does
You click "Analyze": recommended settings appear in red, already optimized ones in grey.
"Run Fixer" applies them; the author states that almost everything is reversible.
Help via right-click or F1, removal of Appx apps and optional upload of the log to an online analyzer.

## How it is wired
```mermaid
flowchart TD
  MF["MainForm.cs"] --> TW["TweakerView.cs"]
  TW --> TS["TweakerService.cs"]
  TS --> P1["Wintweak2Parser.cs"]
  P1 --> INI1["Wintweak2.ini"]
  TS --> RG["RegistryService.cs"]
  MF --> AS["AppxService.cs"]
  AS --> INI2["Winappx.ini"]
```

## Trying it
```bash
git clone https://github.com/builtbybel/CFixer.git
msbuild CFixer.sln /p:Configuration=Release
```
Or download the latest version from the Releases and extract the archive.

## Cost and gotchas
Free (donations). Administrator rights needed for some registry fixes.
Building requires Visual Studio 2022 and a manual reference to `Windows.winmd`.

## What it is not
Not a fleet administration tool: the old enterprise scripts have been removed.
Not an antivirus nor a full disk cleaner.

## Alternatives
None named in the README apart from CCleaner, cited only as a historical comparison.

## For you
Skip unless cleaning up a personal Windows workstation: nothing here concerns data or MLOps.
