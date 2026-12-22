# 1Remote/1Remote

> A **remote session manager** and launcher for Windows, bringing together RDP, SSH, VNC and SFTP.

## The problem
Connections are scattered across several clients and configuration files.
Finding the right machine takes time.

## What it actually does
Manages RDP, SSH, VNC, Telnet, (S)FTP, RemoteApp and NoMachine from a single interface.
Launcher via Alt+M, detachable tabs, tags, icons and connection scripts.
Imports from mRemoteNG and lets you replace the internal runners with your own tools.
Portable version to unzip.

## How it is wired
```mermaid
flowchart TD
  BS["Bootstrapper.cs"] --> MW["MainWindowViewModel.cs"]
  MW --> DS["DataSourceService.cs"]
  DS --> DB["DapperDataBase.cs"]
  MW --> SC["SessionControlService.cs"]
  SC --> RN["Runner.cs"]
  SC --> TW["TabWindowViewModel.cs"]
```

## Trying it
No command documented: download the release and unzip it.

## Cost and gotchas
Free, GPL-3.0. A WPF application, hence Windows.
Credentials are stored by the application: the README does not say how they are protected.

## What it is not
It is not a remote desktop server or a team bastion.
No documented Linux or macOS version.

## Alternatives
mRemoteNG: a tool whose connections 1Remote can import.

## For you
Skip it unless you administer many machines from Windows: workstation comfort, not a data tool.
