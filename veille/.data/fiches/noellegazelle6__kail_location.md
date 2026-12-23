---
schema: 1
depot: noellegazelle6/kail_location
source_readme_sha: 932c64a68e7b47c2
ecrite_le: 2026-12-23
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# noellegazelle6/kail_location

> **Application Android** de simulation de position et de trajets, destinée aux développeurs qui testent.

## Le problème
Tester une application géolocalisée oblige à se déplacer réellement.
Les scénarios de trajet ou de cadence de pas sont difficiles à rejouer à l'identique.

## Ce que ça fait vraiment
Construit et rejoue des itinéraires, simule une position fixe ou une navigation.
Simule des données de cadence de pas et le NFC.
L'application Compose (MVVM) s'appuie sur le moteur de virtualisation NewBlackbox et un module Xposed.
La documentation est surtout en chinois, avec un README anglais.

## Comment c'est branché
```mermaid
flowchart TD
  gradle["settings.gradle.kts"] --> app["app/src (UI Compose)"]
  gradle --> bcore["NewBlackbox/Bcore"]
  gradle --> xp["KailLocationXposed/app"]
  app --> libs["app/libs (BaiduLBS_Android.jar)"]
  app --> bcore
  bcore --> refl["NewBlackbox/black-reflection"]
  xp --> app
```

## Essayer
Aucune commande documentée. Le README renvoie au téléchargement de l'application.

## Coût et pièges
Gratuit. La cartographie passe par Baidu, dont une clé d'API est à demander. Des autorisations système sont à accorder.
Le README interdit la rétro-ingénierie et le repaquetage, à vérifier face à la licence GPL-3.0.

## Ce que ce n'est pas
Ce n'est pas un outil pour tromper un pointage, une application de course ou de livraison : le README l'interdit.
Ce n'est pas une bibliothèque de test automatisé.

## Alternatives
- ZCShou/GoGoGo : cité en référence pour la simulation de position.
- Lerist/FakeLocation : autre référence de position simulée.
- ella8192/Portal : autre projet cité en référence.

## Pour toi
À ignorer : test mobile géolocalisé, loin d'un travail data, IA ou MLOps, et exposé aux usages abusifs.

