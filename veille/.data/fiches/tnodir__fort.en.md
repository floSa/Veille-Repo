# tnodir/fort

> **Firewall for Windows with its own driver**, to control each program's network access.

## The problem
The built-in firewall makes it hard to see and limit what each program sends.

## What it actually does
Per-program filtering with learning or prompting, rules by address, port and protocol.
Rate limits, updated block lists, log, statistics and command line.

## How it is wired
```mermaid
flowchart TD
  PRO["FortFirewall.pro"] --> UI["src/ui/"]
  PRO --> DRV["src/driver/"]
  UI --> DRV
  UI --> DNS["src/dns/"]
  ISS["FortFirewall.iss"] --> UI
  CAB["deploy/driver-cab/"] --> DRV
```

## Trying it
No command documented; installer on the releases page.

## Cost and gotchas
Visual C++ redistributables required and HVCI (memory integrity) to be disabled on Windows 10+, which weakens a system protection.

## What it is not
Not a complement to the Windows firewall: it is independent. No Linux version.

## Alternatives
None named in the README.

## For you
Skip it: disabling a kernel protection for network convenience is a bad trade on a workstation.
