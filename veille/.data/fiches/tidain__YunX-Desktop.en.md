# tidain/YunX-Desktop

> **Windows downloader** for Chinese cloud drive links, platform videos and P2P links.

## The problem
Chinese cloud drives throttle downloads and impose their clients. Platform videos cannot be saved directly.

## What it actually does
Parses share and video links, then downloads in parallel segments with resume.
Manages several accounts with credentials encrypted locally.
Hands magnets and torrents to the Gopeed engine, and preview to ffplay.
A browser extension forwards downloads over the loopback interface.

## How it is wired
```mermaid
flowchart TD
  CONT["content.js"] --> BG["background.js"]
  BG --> SRC["desktop/src"]
  SRC --> LIBS["desktop/libs sqlite"]
  SRC --> NAT["darkmode.cpp"]
  PS["installer-package.ps1"] --> ISS["YunX-Desktop.iss"]
  PS --> LAU["Launcher.cs"]
```

## Trying it
```powershell
git clone https://github.com/tidain/YunX-Desktop.git
cd YunX-Desktop
.\run.ps1 run
```

## Cost and gotchas
Windows 10 or 11, and a C++ compiler to build. You need accounts on the targeted services. The README warns that Baidu may block the account, and the project relies on reverse-engineered protocols.

## What it is not
It is not an official service of these platforms. The terms of use and the rights on downloaded content remain to be checked.

## Alternatives
No alternative named in the README, apart from the Android and Docker versions of the same project.

## For you
Skip it: a consumer tool tied to Chinese platforms, with a risk to accounts and no contribution to data work.
