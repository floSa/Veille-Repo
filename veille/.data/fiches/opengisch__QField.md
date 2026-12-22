---
schema: 1
depot: opengisch/QField
source_readme_sha: 58dfb2839a9df97a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# opengisch/QField

> **Version tactile de QGIS** pour collecter des données géographiques sur le terrain.

## Le problème
QGIS de bureau est inutilisable en déplacement, et la saisie papier impose une ressaisie.

## Ce que ça fait vraiment
Il ouvre des projets QGIS dans une interface tactile, hors ligne ou connectée.
La synchronisation terrain-bureau passe par QFieldCloud, optionnel, dont le serveur est ouvert.
Il comporte des formulaires de saisie et une vue 3D.

## Comment c'est branché
```mermaid
flowchart TD
  app["src/app/"] --> gui["src/gui/"]
  gui --> core["src/core/"]
  gui --> d3["src/3d/"]
  app --> sentry["src/sentry/"]
  vcpkg["vcpkg/"] --> cmake["cmake/"]
  cmake --> app
```

## Essayer
Aucune commande d'installation documentée ; pour vérifier un APK :
```bash
apksigner verify --print-certs [filename.apk] | grep "5a7dd946a4b700c081a5bd375dbc8f0d11aa89d53832567ce5b8a92088e0e898"
```

## Coût et pièges
Application libre ; le service QFieldCloud hébergé n'est pas détaillé ici.
Le code contient des rapports d'erreurs Sentry.

## Ce que ce n'est pas
Ce n'est pas un remplaçant de QGIS pour la préparation et l'analyse.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À garder en tête si un projet data demande de collecter des points géolocalisés sur le terrain.

