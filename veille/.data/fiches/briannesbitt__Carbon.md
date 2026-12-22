---
schema: 1
depot: briannesbitt/Carbon
source_readme_sha: 1ce90047854f69e8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# briannesbitt/Carbon

> **Extension de DateTime** en PHP pour manipuler dates et durées, en de nombreuses langues.

## Le problème
L'API DateTime native est verbeuse pour comparer, ajouter des durées ou afficher « il y a deux minutes ».

## Ce que ça fait vraiment
Fournit des classes mutables et immuables, des intervalles et des périodes.
Affiche des durées relatives dans plus de 200 langues.
Permet de figer « maintenant » avec `setTestNow` pour les tests.

## Comment c'est branché
```mermaid
flowchart TD
  CMP["composer.json"] --> SC["src/Carbon"]
  LZ["lazy/Carbon"] --> SC
  BIN["bin/carbon"] --> SC
  TL["tests/Localization"] --> SC
  PU["phpunit.xml.dist"] --> TC["tests/Carbon"]
  TC --> SC
  PHS["phpstan.neon et psalm.xml"] --> SC
```

## Essayer
```bash
composer require nesbot/carbon
```

## Coût et pièges
Gratuit ; support commercial via Tidelift. Nécessite PHP, et le dépôt migre vers CarbonPHP/carbon : chercher les tickets aux deux endroits.

## Ce que ce n'est pas
Pas une bibliothèque Python ni un ordonnanceur.
Elle ne remplace pas la gestion des fuseaux côté base de données.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer hors projet PHP : en data et IA, ce besoin se traite dans l'écosystème Python.

