# Azure/azure-powershell

> **PowerShell cmdlets** for developing, deploying and administering Microsoft Azure resources.

## The problem
Managing Azure through the portal can be neither repeated nor automated.

## What it actually does
Az module: sign-in by browser or service principal, context and subscriptions, per-service cmdlets (compute, network, storage, Key Vault, Service Bus), built-in help.

## How it is wired
```mermaid
flowchart TD
  U["administrateur"] --> A["src/Accounts"]
  U --> C["src/Compute"]
  U --> S["src/Storage"]
  U --> R["src/Resources"]
  A --> AZ["Azure"]
  C --> AZ
  S --> AZ
  R --> AZ
```

## Trying it
```powershell
Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force
Connect-AzAccount
Get-AzContext
```

## Cost and gotchas
Azure resources are billed. PowerShell 7 recommended. Telemetry enabled by default, can be disabled with `Disable-AzDataCollection`.

## What it is not
Not compatible side by side with the old AzureRM module. Not a declarative infrastructure tool.

## Alternatives
No alternative named in the README.

## For you
Watch it: useful if your MLOps runs on Azure and PowerShell; otherwise irrelevant.
