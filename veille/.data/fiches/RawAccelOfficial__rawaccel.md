---
schema: 1
depot: RawAccelOfficial/rawaccel
source_readme_sha: aed1c90bf51df3f9
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# RawAccelOfficial/rawaccel

> **Pilote Windows** qui applique des courbes d'accélération à la souris, pour joueurs exigeants.

## Le problème
L'accélération native de Windows offre peu de contrôle sur la courbe.

## Ce que ça fait vraiment
Un pilote signé filtre les mouvements selon des formules définies dans `common/`.
Une interface C# trace les courbes et applique les réglages, avec une seconde de délai pour limiter les abus.

## Comment c'est branché
```mermaid
flowchart TD
  C["common/rawaccel.hpp"] --> K["driver/driver.cpp"]
  C --> W["wrapper/wrapper.cpp"]
  W --> G["grapher/Form1.cs"]
  G --> A["AccelCalculator.cs"]
  R["writer/Program.cs"] --> W
```

## Essayer
Aucune commande documentée : télécharger la version depuis les releases GitHub et suivre le guide.

## Coût et pièges
Pilote noyau, Windows 10/11 x86-64 uniquement.
Se méfier des sites rawaccel.net et rawaccel.com, sans affiliation d'après le README.

## Ce que ce n'est pas
Ce n'est pas un logiciel d'aide à la visée.
Compatibilité anti-triche affirmée par l'auteur, sans garantie par jeu.

## Alternatives
InterAccel, cité comme l'outil que Raw Accel remplace.

## Pour toi
À ignorer : réglage de souris, sans lien avec la data ou le MLOps.

