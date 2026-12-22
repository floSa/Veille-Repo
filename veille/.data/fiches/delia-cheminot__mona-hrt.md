---
schema: 1
depot: delia-cheminot/mona-hrt
source_readme_sha: b94bde51b19e699b
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# delia-cheminot/mona-hrt

> **Appli mobile locale de suivi des traitements hormonaux, pour personnes sous hormonothérapie.**

## Le problème
Suivre doses, stocks et rappels sans confier des données de santé à un serveur.

## Ce que ça fait vraiment
Gère les schémas de traitement, les rappels et les doses manquées.
Décompte le stock à chaque prise.
Simule les niveaux d'estradiol en monothérapie.
Garde toutes les données sur l'appareil.

## Comment c'est branché
```mermaid
flowchart TD
  MN["main.dart"] --> UI["lib/ui"]
  UI --> CT["notification_planner.dart"]
  CT --> SV["backup_service.dart"]
  SV --> DT["lib/data"]
  I18["lib/i18n"] --> UI
  FL["fastlane"] --> AN["android et ios"]
```

## Essayer
Aucune commande documentée. L'application est annoncée pour iOS et Android.

## Coût et pièges
Gratuite sans abonnement ; données uniquement locales, donc prévoir une sauvegarde.
AGPL-3.0 avec exception pour la distribution en boutique.

## Ce que ce n'est pas
Pas un dispositif médical ni un conseil : usage informatif seulement.
Le graphe est une simulation, pas une mesure sanguine.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer côté travail : application de santé Flutter sans composant data ou IA à réutiliser.

