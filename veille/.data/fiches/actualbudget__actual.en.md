# actualbudget/actual

> **Personal envelope budgeting application**, with local data and synchronisation.

## The problem
Budgeting applications keep your accounts with a third party, often on a subscription.

## What it actually does
Envelope budgeting, local data, sync between devices.
Desktop interface, Windows, Mac and Linux applications, or a Docker server.
Monorepo: `loot-core`, desktop client and sync server.

## How it is wired
```mermaid
flowchart TD
  D["desktop-client"] --> C["component-library"]
  D --> L["loot-core"]
  L --> S["sync-server"]
  DK["Dockerfile"] --> S
  B["bin/"] --> D
```

## Trying it
No command documented in the README: see the installation instructions.

## Cost and gotchas
Free software; managed hosting around 1.50 to 2 dollars per month from third parties.
The local application alone avoids any server.

## What it is not
Not a bank aggregator as described in the README, nor a business accounting tool.

## Alternatives
None named in the README.

## For you
Keep it for your finances if you want data you can export and analyse at home.
