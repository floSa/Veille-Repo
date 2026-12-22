---
schema: 1
depot: fluttercommunity/plus_plugins
source_readme_sha: 8977fe8dbabc21ad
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

# fluttercommunity/plus_plugins

> **Ensemble** de plugins Flutter donnant accès à la batterie, au réseau, aux capteurs et au partage.

## Le problème
Appeler les API natives depuis Flutter exige du code spécifique à chaque plateforme.

## Ce que ça fait vraiment
Fournit des plugins indépendants : batterie, connectivité, informations sur l'appareil et le paquet, capteurs, partage, alarmes et intents Android. Chacun relie Dart à une implémentation native.

## Comment c'est branché
```mermaid
flowchart TD
  APP["App Flutter"] --> B["battery_plus"]
  APP --> C["connectivity_plus"]
  APP --> SE["sensors_plus"]
  APP --> SH["share_plus"]
  APP --> AL["android_alarm_manager_plus"]
  AL --> OS["AlarmManager Android"]
```

## Essayer
Aucune commande documentée : chaque plugin a son README et sa page sur pub.dev.

## Coût et pièges
Gratuit. La prise en charge varie selon la plateforme (`android_intent_plus` absent sur iOS), et le support est au mieux des mainteneurs.

## Ce que ce n'est pas
Pas un framework ni des plugins officiels de Flutter.

## Alternatives
non documenté

## Pour toi
À ignorer sauf développement mobile Flutter : aucun usage dans une chaîne data ou IA.

