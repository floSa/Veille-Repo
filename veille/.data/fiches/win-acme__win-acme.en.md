# win-acme/win-acme

> **ACMEv2 client for Windows** that obtains and renews TLS certificates, for system administrators.

## The problem
Creating, installing and renewing certificates by hand on IIS, Apache or Exchange is repetitive, and one oversight takes the service down.

## What it actually does
Simple interface for local IIS, advanced interface for other cases, non-interactive command-line mode. Creates a scheduled renewal task. Validates via DNS, HTTP or TLS, handles wildcards and stores in the Windows store, PEM, PFX or KeyVault. Extensible through PowerShell scripts and C# plugins.

## How it is wired
```mermaid
flowchart TD
  prog["src/main/Program.cs"] --> wacs["src/main.lib/Wacs.cs"]
  wacs --> exec["src/main.lib/RenewalExecutor.cs"]
  exec --> order["src/main.lib/OrderProcessor.cs"]
  order --> acme["Clients/Acme/AcmeClient.cs"]
  exec --> valid["Plugins/ValidationPlugins/Dns"]
  exec --> inst["Plugins/InstallationPlugins/IIS"]
  wacs --> task["Services/TaskSchedulerService.cs"]
```

## Trying it
```bash
dotnet tool install win-acme --global
wacs.exe
```

## Cost and gotchas
Free; authorities such as ZeroSSL also offer paid certificates. The `dotnet tool` route assumes .NET Core is installed; otherwise download the zip.

## What it is not
Not a Linux tool: it targets Windows. It does not issue certificates itself, it talks to a third-party ACME service. The repository is officially maintained by ZeroSSL.

## Alternatives
None named in the README.

## For you
Skip for data or AI work: useful only if you host a service yourself on a Windows server.
