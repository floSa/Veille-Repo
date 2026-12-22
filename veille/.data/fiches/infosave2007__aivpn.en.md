# infosave2007/aivpn

> **Experimental VPN in Rust** whose UDP traffic mimics other protocols, for network research.

## The problem
A classic VPN tunnel is recognizable by the shape of its traffic.

## What it actually does
It encrypts a UDP tunnel with forward secrecy and shapes sizes and intervals according to profiles.
A small neural network monitors the statistics and switches profiles.
Linux server, desktop and mobile clients, web administration panel.

## How it is wired
```mermaid
flowchart TD
  common["aivpn-common"] --> server["aivpn-server"]
  common --> client["aivpn-client"]
  client --> win["aivpn-windows"]
  client --> android["platforms/android"]
  web["platforms/aivpn-web"] --> server
  deploy["deploy"] --> server
```

## Trying it
```bash
mkdir -p config
docker compose up -d aivpn-server
sudo ufw allow 443/udp
sudo ./aivpn-client -k "aivpn://..."
```

## Cost and gotchas
A VPS at your expense. The server modifies the machine's routing and NAT.
Version 1.2.0 requires updating servers and clients together.

## What it is not
The author guarantees neither anonymity nor blocking circumvention.
A profile name does not prove the traffic is indistinguishable.

## Alternatives
None named in the README.

## For you
Skip, because it is a network research project with no guarantee and outside the data field.
