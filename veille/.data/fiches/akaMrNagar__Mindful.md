---
schema: 1
depot: akaMrNagar/Mindful
source_readme_sha: 01f07a733b0c7fd9
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# akaMrNagar/Mindful

> **Application Android** qui limite le temps d'écran et bloque les distractions, hors ligne.

## Le problème
Réseaux sociaux et vidéos courtes mangent le temps de concentration.

## Ce que ça fait vraiment
Sessions de concentration, limites par application, blocage d'internet par VPN local.
Statistiques d'usage, regroupement des notifications, mode coucher et contrôle parental.
L'interface Flutter pilote du code natif Android.

## Comment c'est branché
```mermaid
flowchart TD
  MN["lib/main.dart"] --> IN["lib/initializer.dart"]
  IN --> MA["lib/mindful_app.dart"]
  MA --> UI["lib/ui"]
  UI --> PV["lib/providers"]
  PV --> CO["lib/core"]
  CO --> AA["android/app"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, GPL-2.0. La permission réseau sert au VPN local, selon l'auteur.
Dernier push en août 2025.

## Ce que ce n'est pas
Ce n'est pas disponible sur iOS d'après le README.
Ce n'est pas un VPN vers un serveur distant.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour le travail, car c'est un outil de bien-être personnel peu actif.

