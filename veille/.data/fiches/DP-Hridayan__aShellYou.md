---
schema: 1
depot: DP-Hridayan/aShellYou
source_readme_sha: 84f7f779af2e5b62
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# DP-Hridayan/aShellYou

> **Terminal ADB sur Android** pour lancer des commandes sur son appareil ou un autre.

## Le problème
Exécuter des commandes ADB suppose normalement un PC.

## Ce que ça fait vraiment
Commandes via Shizuku, root ou débogage sans fil, et vers d'autres appareils par OTG.
Explorateur de fichiers, logcat en direct, favoris, export de la sortie.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> N["core/navigation"]
  N --> SH["feature/shell"]
  N --> L["feature/logcat"]
  SH --> Z["core/shizuku"]
  SH --> AD["adblib"]
  AD --> LA["libadb"]
```

## Essayer
Aucune commande d'installation documentée : voir le wiki du projet.

## Coût et pièges
Shizuku ou root pour l'appareil local.
Une commande mal choisie peut abîmer l'appareil ; l'auteur décline toute responsabilité.

## Ce que ce n'est pas
Ce n'est pas un apprentissage d'ADB : des bases sont supposées.
Fastboot et le shell interactif ne sont pas terminés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil de développeur Android, sans usage en data ou MLOps.

