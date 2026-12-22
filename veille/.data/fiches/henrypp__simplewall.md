---
schema: 1
depot: henrypp/simplewall
source_readme_sha: dd60d056f686dcb4
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# henrypp/simplewall

> **Outil Windows pour filtrer le réseau application par application, destiné aux utilisateurs avancés.**

## Le problème
Voir et bloquer les connexions sortantes de chaque programme sous Windows est fastidieux.
La télémétrie et les logiciels bavards passent inaperçus.

## Ce que ça fait vraiment
Configure la Windows Filtering Platform, sans toucher au pare-feu Windows.
Bloque tout par défaut, puis applique des règles globales ou par application (IP, plages CIDR, ports).
Journalise et notifie les paquets rejetés, gère WSL, le Store et les services.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.c"] --> PRO["src/profile.c"]
  EDI["src/editor.c"] --> PRO
  XML["bin/profile_internal.xml"] --> PRO
  PRO --> WF["src/wfp.c"]
  WF --> LOG["src/log.c"]
  LOG --> NOT["src/notifications.c"]
```

## Essayer
```bash
simplewall.exe -install -temp
simplewall.exe -uninstall
```

## Coût et pièges
Droits administrateur requis ; le blocage total par défaut peut couper des services, dont Windows Update.
Les filtres restent actifs après fermeture et même après désinstallation tant qu'on ne les désactive pas.

## Ce que ce n'est pas
Pas une interface du pare-feu Windows.
Pas un outil grand public, et pas d'intégration au Centre de sécurité Windows.

## Alternatives
Aucune citée dans le README.

## Pour toi
Utile si tu travailles sous Windows et veux contrôler ce que tes outils envoient ; sans rapport direct avec la data ou le MLOps.

