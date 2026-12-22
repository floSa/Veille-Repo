---
schema: 1
depot: logicog/RTLPlayground
source_readme_sha: 7f0fd9de96fbb378
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# logicog/RTLPlayground

> **Firmware alternatif** pour switchs 2,5 Gbit à puce RTL8372/8373, pour bricoleurs avertis.

## Le problème
Les switchs bon marché non administrés cachent des fonctions matérielles, et le firmware d'origine des versions administrées reste limité.

## Ce que ça fait vraiment
Écrit en C, il ajoute interface web et console série : VLAN, IGMP, agrégation de liens, miroir, statistiques, informations SFP, mise à jour par le web. Un Spanning Tree simplifié est disponible ; un simulateur permet de tester l'interface sous Linux.

## Comment c'est branché
```mermaid
flowchart TD
  RP["rtlplayground.c"] --> MC["machine.c"]
  RP --> INIT["rtl837x_init.c"]
  INIT --> PORT["rtl837x_port.c"]
  PORT --> SFP["sfp.c"]
  RP --> UIP["uip/uip.c"]
  UIP --> HTTP["httpd/httpd.c"]
  HTTP --> APP["html/app.js"]
  RP --> CLI["cmd_parser.c"]
```

## Essayer
```bash
docker build -t rtlplayground-dev .
docker run --rm -v $(pwd):/workspace rtlplayground-dev make MACHINE=DEFAULT_8C_1SFP
```

## Coût et pièges
Gratuit, mais prévoir un clip SOIC-8 et un programmateur pour sauvegarder et dépanner. Ouvrir le boîtier annule la garantie. Mot de passe par défaut `1234`, à changer.

## Ce que ce n'est pas
Ce n'est pas un remplaçant complet d'un switch administré : ni protocoles propriétaires anti-boucle ni DHCP. TLS et IPv6 sont des objectifs, pas des fonctions livrées.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf homelab avec ce matériel précis : le risque de brique est réel et le lien avec la data est nul.

