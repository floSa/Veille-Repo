---
schema: 1
depot: netdisco/snmp-info
source_readme_sha: 057291237b47c6be
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# netdisco/snmp-info

> **Module Perl** orienté objet pour interroger des équipements réseau en SNMP.

## Le problème
Chaque fabricant expose ses données SNMP dans des MIB différentes.

## Ce que ça fait vraiment
Choisit une sous-classe de Layer1 à Layer7 selon l'appareil.
Offre des méthodes communes : ports, duplex, voisins CDP et LLDP.
Un nouvel équipement s'ajoute avec quatre tables.

## Comment c'est branché
```mermaid
flowchart TD
  I["lib/SNMP/Info.pm"] --> L2["Layer2.pm"]
  I --> L3["Layer3.pm"]
  L2 --> B["Bridge.pm"]
  L3 --> C["CDP.pm"]
  L3 --> LL["LLDP.pm"]
  L3 --> CI["Layer3/Cisco.pm"]
```

## Essayer
Aucune commande d'installation de SNMP::Info. Pour Net-SNMP, depuis son arborescence :
```bash
./configure --with-perl-modules
```

## Coût et pièges
Net-SNMP et son module Perl `SNMP` (pas celui du CPAN), plus le paquet de MIB Netdisco.
SNMPv2 transmet la communauté en clair.

## Ce que ce n'est pas
Pas un outil de supervision : c'est la couche de collecte, créée pour Netdisco.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf collecte réseau en Perl : un pipeline data passerait par un autre collecteur.

