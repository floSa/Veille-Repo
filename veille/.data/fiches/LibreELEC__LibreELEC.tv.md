---
schema: 1
depot: LibreELEC/LibreELEC.tv
source_readme_sha: 2c2ab96e8abed920
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# LibreELEC/LibreELEC.tv

> **Distribution Linux minimale dédiée à Kodi, pour boîtiers et mini-PC multimédias.**

## Le problème
Un système généraliste est trop lourd pour un simple lecteur multimédia.
Il demande un entretien inutile.

## Ce que ça fait vraiment
Le dépôt contient le système de compilation de la distribution.
Il choisit une cible matérielle (Amlogic, Raspberry Pi, Rockchip) et assemble noyau, Kodi et utilitaires.
Des modules complémentaires sont empaquetés à part.

## Comment c'est branché
```mermaid
flowchart TD
  mk["Makefile"] --> sc["scripts/"]
  sc --> cf["config/"]
  mk --> di["distributions/LibreELEC"]
  di --> pr["projects/"]
  pr --> kodi["packages/mediacenter"]
  pr --> kern["packages/linux"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit ; il faut du matériel pris en charge.
Le README annonce GPLv2, mais GitHub ne détecte aucune licence, et les paquets amont ont les leurs.

## Ce que ce n'est pas
Ce n'est pas un Linux généraliste.
Ce n'est pas Kodi lui-même.

## Alternatives
Le README cite OpenELEC, dont le projet est un fork, sans le recommander.

## Pour toi
À ignorer pour le travail : c'est un système de salon, sans rôle dans un pipeline data ou IA.

