---
schema: 1
depot: mamiiblt/instafel
source_readme_sha: 9733376628bde5f8
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# mamiiblt/instafel

> **Un ensemble d'outils qui modifie l'APK Instagram pour ajouter des fonctions.**

## Le problème
L'application officielle n'offre pas les réglages que certains utilisateurs avancés veulent.
Patcher à chaque nouvelle version à la main est pénible.

## Ce que ça fait vraiment
Récupère l'APK Instagram alpha depuis Google Play (GPlayAPI).
Le patcher y injecte les fonctions Instafel à partir des définitions de patcher-core.
Un updater gère les mises à jour OTA.
Un site documente guides et bibliothèques.

## Comment c'est branché
```mermaid
flowchart TD
  GP["gplayapi"] --> PT["patcher"]
  PC["patcher-core"] --> PT
  CFG[".config/ifl_config.json"] --> PT
  PT --> APP["app"]
  UPD["updater"] --> APP
  WEB["website"] --> UPD
```

## Essayer
Aucune commande documentée. Les binaires se prennent dans les releases.

## Coût et pièges
Gratuit ; l'usage commercial ou le gain personnel est interdit par le README.
Modifier Instagram peut exposer le compte : le projet n'est pas affilié à Meta.

## Ce que ce n'est pas
Ce n'est pas une application officielle ni un client alternatif écrit de zéro.
Il est annoncé à des fins éducatives seulement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : retoucher un APK tiers présente un risque de compte et n'apporte rien à un travail data ou MLOps.

