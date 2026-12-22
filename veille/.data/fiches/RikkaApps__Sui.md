---
schema: 1
depot: RikkaApps/Sui
source_readme_sha: edab614cd320a78a
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# RikkaApps/Sui

> **Module Magisk exposant des API Java root** aux applications Android, pour leurs développeurs.

## Le problème
La commande `su` renvoie du texte, lance un processus à chaque appel et couvre peu d'API Android.

## Ce que ça fait vraiment
Fournit l'API Shizuku aux applications root.
Lance un processus root et s'injecte dans SystemServer, SystemUI et Settings.
N'ajoute rien au `PATH` et n'installe pas d'application de gestion.
Offre un shell interactif `rish`.

## Comment c'est branché
```mermaid
flowchart TD
  GR["module.gradle"] --> MB["module/build.gradle"]
  MB --> MS["module/src"]
  UI["ui/src"] --> MS
  MS --> TM["template/magisk_module"]
```

## Essayer
```bash
git clone --recurse-submodules
```
Tâches Gradle : `:module:assemble`, `:module:push`, `:module:flash`.

## Coût et pièges
Exige un appareil rooté avec Magisk, et Riru pour la version non Zygisk. Flasher un module comporte un risque.
Dernier push en août 2024.

## Ce que ce n'est pas
Pas une solution de root complète.
Ne change rien aux applications qui n'utilisent que `su`.

## Alternatives
- libsu et librootjava : bibliothèques Java en root citées dans le README.

## Pour toi
À ignorer : développement Android système, sans lien avec la data ou le MLOps.

