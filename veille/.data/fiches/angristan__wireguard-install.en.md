# angristan/wireguard-install

> **Bash script** that installs a WireGuard VPN server on Linux by answering a few questions.

## The problem
Configuring keys, NAT, service and client files by hand is repetitive and error-prone.

## What it actually does
Installs the WireGuard module and tools, configures the server with NAT, IPv4 and IPv6.
Creates the systemd service and a client configuration file.
Run again, it adds or removes clients.
It covers Debian, Ubuntu, Fedora, Arch, Alpine and RHEL derivatives.

## How it is wired
```mermaid
flowchart TD
  wg["wireguard-install.sh"] --> pkg["module et outils WireGuard"]
  wg --> conf["configuration serveur et NAT"]
  wg --> sysd["service systemd"]
  wg --> client["fichier client"]
  conf --> sysd
```

## Trying it
```bash
curl -O https://raw.githubusercontent.com/angristan/wireguard-install/master/wireguard-install.sh
chmod +x wireguard-install.sh
./wireguard-install.sh
```

## Cost and gotchas
The script is free; the server is paid to a hosting provider (from 4 or 5 dollars or euros per month according to the README).
It modifies the system with administrator rights: read it before running it.

## What it is not
Not a VPN service nor a management interface.
It routes all client traffic through the server; it is not a mesh network.

## Alternatives
- openvpn-install: by the same author, if WireGuard does not suit the environment.

## For you
Handy for reaching a personal GPU server remotely without exposing its ports; at work, follow the existing infrastructure instead.
