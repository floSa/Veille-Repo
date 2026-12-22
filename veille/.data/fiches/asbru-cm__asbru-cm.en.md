# asbru-cm/asbru-cm

> **Graphical remote connection manager** for administering machines under Linux.

## The problem
Multiplying SSH and RDP sessions by hand wastes time and settings.

## What it actually does
Organises and launches SSH, SFTP, RDP and others in tabbed terminals.
Macros, Expect scripts, tunnels, cluster connections, KeePassXC and Wake-on-LAN.
Fork of PAC Manager in Perl and GTK3.

## How it is wired
```mermaid
flowchart TD
  L["asbru-cm"] --> M["PACMain.pm"]
  M --> T["PACTerminal.pm"]
  M --> C["PACConfig.pm"]
  T --> CONN["asbru_conn"]
  CONN --> SSH["PACMethod_ssh.pm"]
  C --> KP["PACKeePass.pm"]
```

## Trying it
```bash
curl -1sLf 'https://dl.cloudsmith.io/public/asbru-cm/release/cfg/setup/bash.deb.sh' | sudo -E bash
sudo apt-get install asbru-cm
```

## Cost and gotchas
The installation runs a remote script with sudo: review it first.
On Windows, you need WSL.

## What it is not
It is not a fleet orchestration tool.

## Alternatives
None cited as a replacement; PAC Manager is the abandoned ancestor.

## For you
Worth considering if you manage several GPU servers by hand from a Linux workstation.
