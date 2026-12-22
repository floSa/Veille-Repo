# Paving-Base/APK-Installer

> **APK installer for Windows**, to install Android applications from a PC.

## The problem
Installing an APK from Windows requires typing ADB commands by hand.

## What it actually does
Analyses the package with AAPTForNet or AAPT2ForNet.
Runs the ADB commands and the download.
Discovers network devices via Zeroconf for pairing.

## How it is wired
```mermaid
flowchart TD
  IP["InstallPage.xaml"] --> VM["InstallViewModel.cs"]
  VM --> PK["PackageHelper.cs"]
  VM --> CM["CommandHelper.cs"]
  PK --> AA["AAPTool.cs"]
  PP["PairDevicePage.xaml"] --> ZC["ZeroconfResolver.cs"]
```

## Trying it
No command: download the archive, then right-click `Install.ps1`, "Run with PowerShell".

## Cost and gotchas
Windows 10 build 17763 minimum, 400 MB free. Manual installation adds a certificate to the trusted root authorities.

## What it is not
Not an Android emulator.
The README is mainly in Chinese.

## Alternatives
No alternative named in the README.

## For you
Skip: an Android utility on PC, outside the data and AI field.
