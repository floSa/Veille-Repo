---
schema: 1
depot: SoftEtherVPN/SoftEtherVPN
source_readme_sha: cd337807caf4bf08
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# SoftEtherVPN/SoftEtherVPN

> **Serveur et client VPN multiprotocoles, pour administrateurs de réseaux distants ou intersites.**

## Le problème
Servir plusieurs protocoles VPN oblige d'ordinaire à maintenir plusieurs logiciels et à contourner NAT et pare-feu.

## Ce que ça fait vraiment
Un seul serveur gère SSL-VPN, WireGuard, OpenVPN, IPsec, L2TP, MS-SSTP, L2TPv3 et EtherIP, en couche 2 ou 3. Authentification par mot de passe, RADIUS ou certificat, et API JSON-RPC d'administration.

## Comment c'est branché
```mermaid
flowchart TD
  BLD["CMakeLists.txt"] --> MAY["src/Mayaqua"]
  CED["src/Cedar"] --> MAY
  BIN["src/bin"] --> CED
  SYS["systemd"] --> BIN
  GEN["vpnserver-jsonrpc-codegen"] --> CLI["vpnserver-jsonrpc-clients"]
```

## Essayer
```bash
pkg install softether5
service softether_server start
```

## Coût et pièges
Gratuit. La branche principale contient du code expérimental ; une édition stable séparée existe. Des antivirus Windows peuvent le signaler à tort.

## Ce que ce n'est pas
Pas un service VPN hébergé : vous exploitez le serveur. La console web HTML5 est annoncée comme très limitée.

## Alternatives
- SoftEtherVPN/SoftEtherVPN_Stable : à préférer pour la stabilité, avec moins de fonctions.

## Pour toi
Utile pour relier des machines de calcul derrière des pare-feu, mais c'est de l'administration réseau à assumer.

