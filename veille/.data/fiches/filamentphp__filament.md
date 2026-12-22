---
schema: 1
depot: filamentphp/filament
source_readme_sha: 3e384b5f75326a3e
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

# filamentphp/filament

> **Composants** d'interface pour construire applications et panneaux d'administration avec Laravel.

## Le problème
Écrire à la main tableaux, formulaires et tableaux de bord d'administration prend beaucoup de temps.

## Ce que ça fait vraiment
Fournit des tables filtrables avec actions groupées, des formulaires réactifs et des vues en lecture seule.
Ajoute notifications, widgets de tableau de bord et modales d'action.
Le tout repose sur Laravel et Livewire, en paquets séparés dans un seul dépôt.

## Comment c'est branché
```mermaid
flowchart TD
  L["Composants Livewire"] --> P["Panel Builder"]
  P --> F["Forms"]
  P --> T["Tables"]
  P --> A["Actions"]
  P --> W["Widgets"]
  S["Support"] --> P
```

## Essayer
Aucune commande documentée dans le README : il renvoie au guide de démarrage et à une démo.

## Coût et pièges
Gratuit, licence MIT. Exige PHP et Laravel (hors liste des prérequis).

## Ce que ce n'est pas
Pas un outil autonome : sans application Laravel, il n'a pas d'usage.
Pas un kit front générique pour d'autres cadres.

## Alternatives
Aucune nommée dans le README.

## Pour toi
En Python, ce choix imposerait toute une pile PHP : à ignorer sauf si ton back-office est déjà sous Laravel.

