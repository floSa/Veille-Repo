# doronz88/pymobiledevice3

> **CLI tool and Python API** to drive iPhone and iPad from Windows, Linux or macOS.

## The problem
Apple's tools for inspecting an iOS device are tied to macOS and hard to script.

## What it actually does
Device discovery, port forwarding, syslog, app and profile management, file access.
Backup and restore, firmware update, network capture, crash reports.
A CDP bridge lets you debug Safari and WebViews with Chrome DevTools or Playwright.
A skill ships as a Claude Code plugin.

## How it is wired
```mermaid
flowchart TD
  MAIN["__main__.py"] --> CLI["cli/"]
  CLI --> SRV["services/"]
  CLI --> REM["remote/"]
  REM --> DTX["dtx/"]
  BON["bonjour.py"] --> REM
  SRV --> RES["resources/"]
```

## Trying it
```bash
python3 -m pip install -U pymobiledevice3
pymobiledevice3 usbmux list
pymobiledevice3 syslog live
pymobiledevice3 apps list
```

## Cost and gotchas
Free, under GPL-3.0: be careful if you embed it in a closed product.
Developer tools on iOS 17 and later go through a tunnel you have to set up.

## What it is not
Not a jailbreak tool according to the README.
Firmware and restore operations can wipe the device.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful for automating tests on a real device or letting an agent operate an iPhone, outside core data work.
