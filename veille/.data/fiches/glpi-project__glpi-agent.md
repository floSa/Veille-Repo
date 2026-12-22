---
schema: 1
depot: glpi-project/glpi-agent
source_readme_sha: 66d5f3b581f0dab5
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# glpi-project/glpi-agent

> **Agent d'inventaire et de gestion de parc informatique, piloté par un serveur GLPI.**

## Le problème
Tenir à la main l'inventaire matériel et logiciel d'un parc est impraticable.
Les équipements réseau échappent aux relevés manuels.

## Ce que ça fait vraiment
Fork de FusionInventory en Perl : inventaire local, découverte et inventaire réseau par SNMP, déploiement, réveil réseau.
Envoie les résultats au serveur GLPI ou reste compatible avec le greffon FusionInventory.
Paquets Windows, macOS et Linux.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["bin/glpi-agent"] --> CORE["lib/GLPI/Agent.pm"]
  CFG["etc/*.cfg"] --> CORE
  CORE --> INV["Task/Inventory"]
  CORE --> NET["Task/NetInventory"]
  NET --> SNMP["SNMP.pm"]
  INV --> HTTP["HTTP/Client"]
  HTTP --> SRV["serveur GLPI"]
```

## Essayer
Aucune commande documentée dans le README : télécharger les paquets des releases.

## Coût et pièges
Gratuit, mais utile avec un serveur GLPI à exploiter.
Nombreux modules Perl et outils optionnels si installation depuis les sources.

## Ce que ce n'est pas
Pas le serveur GLPI ni une solution de supervision en temps réel.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil d'administration de parc, pas de MLOps.

