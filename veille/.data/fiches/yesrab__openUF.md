---
schema: 1
depot: yesrab/openUF
source_readme_sha: b16b24c75fd0a48e
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# yesrab/openUF

> **Démon Lua** qui fait apparaître un point d'accès OpenWrt dans un contrôleur UniFi.

## Le problème
Un contrôleur UniFi ne gère que le matériel Ubiquiti.
Des routeurs OpenWrt restent administrés à part.

## Ce que ça fait vraiment
Le point d'accès s'annonce, s'adopte en un clic et reçoit les réseaux WiFi, VLAN et réglages radio.
La configuration est traduite en UCI selon le profil matériel.
Remonte clients et statistiques, avec itinérance vers de vrais AP UniFi via un plugin.

## Comment c'est branché
```mermaid
flowchart TD
  S["setup.sh"] --> I["openuf/etc/init.d/openuf"]
  I --> INF["openuf/inform.lua"]
  A["openuf/announce.lua"] --> INF
  INF --> C["openuf/crypto.lua"]
  INF --> N["openuf/netconfig.lua"]
  N --> M["openuf/modelmap/"]
```

## Essayer
```bash
wget -qO- https://raw.githubusercontent.com/yesrab/openUF/main/setup.sh | sh
openuf deps --install
```

## Coût et pièges
16 Mo de flash minimum et `wpad` complet ; l'installeur retire le rôle routeur (WAN, DHCP, pare-feu).
Le script est exécuté directement depuis internet : le lire avant.

## Ce que ce n'est pas
Pas d'émulation de passerelle ni de switch.
Plusieurs fonctions reprises en amont (WPA-Enterprise, Hotspot 2.0) ne sont pas testées sur ce code.

## Alternatives
- jonasevcik/openUF : projet d'origine dont celui-ci est un fork.
- antoniocosta/unifi-openwrt : démon en Go au même but.

## Pour toi
À ignorer côté métier : projet de réseau domestique, sans apport data ou IA.

