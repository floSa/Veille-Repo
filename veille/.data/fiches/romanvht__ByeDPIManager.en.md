# romanvht/ByeDPIManager

> **Windows interface** that launches ByeDPI and directs applications to this local proxy.

## The problem
Launching ByeDPI by hand and routing chosen applications to it is tedious.

## What it actually does
Starts `ciadpi.exe`, then routes traffic through ProxiFyre for certain applications or through the system proxy. A test tab compares strategies on a list of sites to keep those that get past the filtering.

## How it is wired
```mermaid
flowchart TD
  MW["MainWindow.xaml.cs"] --> TABS["Onglets"]
  TABS --> PM["ProcessManager.cs"]
  TABS --> SPM["SystemProxyManager.cs"]
  TABS --> PTM["ProxyTestManager.cs"]
  PTM --> PROXY["proxytest"]
  PM --> SET["AppSettings.cs"]
```

## Trying it
Download `All_In_One_w64.zip` from the published releases. To compile:
```bash
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-release.ps1
```

## Cost and gotchas
Windows 7 SP1 or higher and .NET Framework 4.8. ProxiFyre mode requires a network filtering driver and a Visual C++ redistributable. An antivirus may block the program.

## What it is not
Not a VPN: no encryption or IP masking is claimed. Check the legality of bypassing filtering in your country.

## Alternatives
None cited in the README.

## For you
Skip it: a Windows network utility unrelated to data or AI.
