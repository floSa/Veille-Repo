---
schema: 1
depot: d4rken-org/sdmaid-se
source_readme_sha: 9d5a0ed2a187ba44
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# d4rken-org/sdmaid-se

> **Application Android de nettoyage et de gestion de fichiers pour libérer de l'espace.**

## Le problème
Caches, restes d'applications désinstallées et doublons remplissent le stockage d'un téléphone.

## Ce que ça fait vraiment
Repère les données orphelines, supprime les caches, applique des filtres, planifie des actions, contrôle les applications, analyse le stockage, dédoublonne et compresse les images. Accès root ou ADB (Shizuku) possible.

## Comment c'est branché
```mermaid
flowchart TD
  dash["DashboardMainActionEngine.kt"] --> clean["AppCleaner.kt"]
  dash --> corpse["Corpse Finder"]
  dash --> dedup["Deduplicator"]
  ana["Analyzer.kt"] --> scan["StorageScanner.kt"]
  sched["Scheduler"] --> store["ScheduleStorage.kt"]
  clean --> root["RootManager.kt"]
```

## Essayer
Aucune commande documentée : installation par Google Play, GitHub ou F-Droid.

## Coût et pièges
GPL-3.0. Le README annonce une application encore incomplète. Elle supprime des données : relire avant de valider. Vérifier l'APK selon SECURITY.md.

## Ce que ce n'est pas
Pas un antivirus ni un accélérateur. Le détail interne de la plupart des outils n'est pas établi par les sources fournies.

## Alternatives
- SD Maid : le prédécesseur, réécrit par ce projet.

## Pour toi
À ignorer : utilitaire personnel Android, rien à reprendre pour un projet data.

