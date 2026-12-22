# microsoft/Windows-driver-samples

> **Official Windows 11 driver samples for developers using the WDK.**

## The problem
Writing a Windows driver without a reference example is long and error-prone.

## What it actually does
Gathers examples by hardware family: network, audio, USB, storage, sensors.
Each folder contains standalone Visual Studio solutions.
PowerShell scripts and MSBuild files compile the whole set with an exclusion list.

## How it is wired
```mermaid
flowchart TD
  A["Build-Samples.ps1"] --> B["Directory.Build.props"]
  A --> C["exclusions.csv"]
  B --> D["network/wlan"]
  B --> G["audio/sysvad"]
  B --> J["filesys/miniFilter"]
  G --> H["avstream/avscamera"]
```

## Trying it
No command documented in the README: you open the solutions with Visual Studio 2022 and the WDK.

## Cost and gotchas
Free under MS-PL; you need Windows, Visual Studio 2022 and the Windows Driver Kit.
The examples require changes before any production use.

## What it is not
Not ready-to-install drivers: it is learning code.

## Alternatives
No alternative named in the README.

## For you
Ignore: Windows kernel development, very far from data or MLOps work.
