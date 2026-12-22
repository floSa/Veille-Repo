---
schema: 1
depot: hanxinhao000/ZeroTermux
source_readme_sha: ffb3ebe08084561f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# hanxinhao000/ZeroTermux

> Dérivé de Termux avec sauvegarde et changement de conteneur, pour débutants sur Android.

## Le problème
Termux demande des réglages manuels pour sauvegarder, changer de sources ou installer une distribution.

## Ce que ça fait vraiment
Il ajoute sauvegarde et restauration, bascule de conteneurs et de sources, et installation de distributions Linux.
Les sources par défaut sont des miroirs chinois.
Le README conseille de passer ensuite à Termux officiel.

## Comment c'est branché
```mermaid
flowchart TD
  set["settings.gradle"] --> app["app/src"]
  libs["app/libs"] --> app
  app --> shared["termux-shared"]
  app --> view["terminal-view"]
  view --> emu["terminal-emulator"]
```

## Essayer
Aucune commande documentée : télécharger l'APK compilé à l'adresse indiquée dans le README.

## Coût et pièges
Gratuit ; l'APK vient d'un serveur tiers et les paquets de restauration d'Internet, aux risques de l'utilisateur.

## Ce que ce n'est pas
Pas le Termux officiel, recommandé par le README aux utilisateurs hors de Chine.
Usage commercial interdit selon le README, malgré la GPL annoncée.

## Alternatives
- termux/termux-app : le projet d'origine, que le README recommande.

## Pour toi
À ignorer : préfère Termux officiel, la provenance des binaires est ici difficile à contrôler.

