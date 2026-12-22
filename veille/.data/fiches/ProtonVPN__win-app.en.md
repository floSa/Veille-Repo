# ProtonVPN/win-app

> Official Proton VPN **Windows client**, published for its free or paying users.

## The problem
Using Proton VPN on Windows requires a client that manages the tunnel, firewall and DNS leaks.
Publishing the code allows it to be verified.

## What it actually does
A WPF interface and a Windows service in C# and C++.
OpenVPN with a TAP adapter maintains the tunnel.
A kernel driver manages split tunneling and blocks DNS leaks.
Statistical event components are present.

## How it is wired
```mermaid
flowchart TD
  C["src/Client"] --> A["src/Api"]
  C --> S["src/StatisticalEvents"]
  C --> O["src/OperatingSystems"]
  O --> N["Setup/Native"]
  O --> T["Setup/tap"]
  I["Setup.x64.iss"] --> N
```

## Trying it
No command documented in the README: download the stable version, or see BUILD to compile.

## Cost and gotchas
A Proton account is mandatory; some features are paid.
GPL-3.0 license.

## What it is not
It is not a generic VPN client: it only serves Proton VPN.
Sign-up happens on the website, not in the application.

## Alternatives
None named in the README.

## For you
Skip as far as work goes: a desktop utility unrelated to data.
