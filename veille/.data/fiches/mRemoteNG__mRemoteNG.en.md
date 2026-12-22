# mRemoteNG/mRemoteNG

> A tabbed **remote connection manager** for Windows: RDP, SSH, VNC and others.

## The problem
Administering many machines with a different client for each protocol scatters your access.

## What it actually does
Brings RDP, VNC, SSH, Telnet, HTTP, rlogin, sockets, PowerShell and AnyDesk together in one window.
Plugins add SSH transfer, AWS and other features.
Connectors read secrets from external vaults.
Shipped as an MSI or a portable ZIP.

## How it is wired
```mermaid
flowchart TD
  ui["mRemoteNG/UI"] --> conn["mRemoteNG/Connection"]
  conf["mRemoteNG/Config"] --> conn
  vault["ExternalConnectors"] --> conf
  plug["Plugins.SshTransfer"] --> contr["PluginContracts"]
  contr --> ui
```

## Trying it
```powershell
winget install -e --id mRemoteNG.mRemoteNG
```

## Cost and gotchas
Free; donations requested. Windows only, with .NET Desktop Runtime 10 and Visual C++ Redistributable.
The connections file concentrates sensitive access; 834 open issues.

## What it is not
Not a VPN or a bastion: it opens connections, it does not control them.
Building it requires Visual Studio 2026.

## Alternatives
None mentioned in the README.

## For you
Skip it: a Windows administration tool, whereas a terminal and an SSH configuration file cover access to compute servers.
