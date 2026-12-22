---
schema: 1
depot: rt-bishop/Look4Sat
source_readme_sha: c5dbc3e456799456
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# rt-bishop/Look4Sat

> **Suivi de satellites radio** et prévision de passages sur Android, pour radioamateurs.

## Le problème
Savoir quand un satellite passe au-dessus de chez soi demande des calculs orbitaux à jour et sa position exacte.

## Ce que ça fait vraiment
Prédit positions et passages jusqu'à 10 jours, hors ligne. Affiche trajectoire polaire, émetteurs, empreinte et trace au sol sur carte. Données Celestrak et SatNOGS, plus de 9000 satellites actifs. Import de fichiers TLE personnalisés.

## Comment c'est branché
```mermaid
flowchart TD
  AP["app/src"] --> FR["feature/radar"]
  AP --> FP["feature/passes"]
  FR --> PR["core/presentation"]
  FP --> DM["core/domain"]
  PR --> DM
  DT["core/data"] --> DM
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Régler la position de la station avant tout calcul. Mettre à jour les TLE chaque semaine. La GPL-3.0 s'applique aux redistributions.

## Ce que ce n'est pas
Pas une bibliothèque de mécanique orbitale à importer telle quelle. Pas un pilote de récepteur radio d'après le README. La version Raspberry Pi est un projet indépendant.

## Alternatives
- Gpredict : inspiration citée, sur ordinateur.
- Look4Sat-rPi : portage indépendant pour Raspberry Pi OS.

## Pour toi
Ignorer pour le métier : application de loisir radio, sans apport pour un pipeline data.

