---
schema: 1
depot: netchx/netch
source_readme_sha: e8a45323c029becc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# netchx/netch

> **Client proxy pour Windows** redirigeant le trafic de processus ou du système vers un serveur.

## Le problème
Beaucoup de programmes, dont des jeux, n'offrent aucun réglage de proxy.

## Ce que ça fait vraiment
Intercepte le trafic par processus (pilote Netfilter), par carte virtuelle (WinTUN), en partage réseau ou en proxy web.
Gère Socks5, Shadowsocks, WireGuard, Trojan, VMess et VLESS.
L'interface pilote un contrôleur qui lance le cœur de protocole adapté au mode.

## Comment c'est branché
```mermaid
flowchart TD
  UI["Netch.App/MainWindow.xaml"] --> MC["MainController.cs"]
  MC --> MS["ModeService.cs"]
  MS --> MD["Storage/mode-v2"]
  MC --> SRV["Servers"]
  MC --> NF["NFController.cs"]
  NF --> RD["Redirector.cpp"]
  MC --> TC["TUNController.cs"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut un serveur proxy à soi ou loué, et Windows avec .NET 6. Des pilotes réseau s'installent au niveau système.

## Ce que ce n'est pas
Pas un service VPN : aucun serveur n'est fourni.
Le dépôt annonce la suppression des versions et du code 1.0 en vue d'une 2.0.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car il est limité à Windows, en transition vers une réécriture et étranger à la data et au MLOps.

