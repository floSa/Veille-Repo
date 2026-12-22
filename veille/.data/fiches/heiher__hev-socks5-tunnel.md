---
schema: 1
depot: heiher/hev-socks5-tunnel
source_readme_sha: 41bfd78c6972af32
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# heiher/hev-socks5-tunnel

> **Tunnel** tun2socks léger en C qui fait passer le trafic IP par un proxy Socks5.

## Le problème
Beaucoup de programmes ignorent les réglages de proxy.
Il faut alors capter leur trafic au niveau du réseau.

## Ce que ça fait vraiment
Crée une interface TUN et convertit les paquets IPv4 et IPv6 en sessions TCP ou UDP vers un serveur Socks5.
Gère l'UDP, un DNS mappé optionnel et une configuration YAML.
Tourne sur Linux, Android, FreeBSD, macOS, iOS et Windows, aussi en bibliothèque ou image Docker.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/hev-main.c"] --> CFG["hev-config.c"]
  MAIN --> TUN["hev-socks5-tunnel.c"]
  TUN --> LIN["hev-tunnel-linux.c"]
  TUN --> SES["hev-socks5-session.c"]
  SES --> TCP["session-tcp.c"]
  SES --> UDP["session-udp.c"]
```

## Essayer
```bash
git clone --recursive https://github.com/heiher/hev-socks5-tunnel
cd hev-socks5-tunnel
make
bin/hev-socks5-tunnel conf/main.yml
```

## Coût et pièges
Gratuit, mais il faut un serveur Socks5. Droits réseau et routes à configurer à la main.
Une route mal réglée coupe la connexion ou boucle vers le proxy.

## Ce que ce n'est pas
Ni un serveur proxy ni un VPN chiffrant de bout en bout.
Sous Windows, pas de mode démon et `wintun.dll` requis.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf besoin précis de forcer le trafic d'un conteneur ou d'une machine dans un proxy : c'est de la plomberie réseau.

