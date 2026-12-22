---
schema: 1
depot: Adapta-Projects/Adapta-Colorpack
source_readme_sha: 5e5a3cd9f408284a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [archivé, dernier commit ancien, licence copyleft, matière insuffisante]
verdict: ignorer
---

# Adapta-Projects/Adapta-Colorpack

> **Variantes de couleurs** du thème Adapta pour les bureaux GTK 3 et GNOME Shell.

## Le problème
Le thème Adapta n'offre pas toutes les couleurs souhaitées.

## Ce que ça fait vraiment
Fournit des feuilles CSS claires et sombres pour GTK 3 et GNOME Shell.
Des scripts rendent les icônes listées dans `assets.txt`.
Le README annonce une nouvelle version basée sur Materia.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/icons/assets.txt"] --> R["render-assets.sh"]
  R --> S["render-asset.sh"]
  S --> I["icônes rendues"]
  L["gtk-light.css"] --> T["thème GTK3 et GNOME Shell"]
  D["gtk-dark.css"] --> T
  I --> T
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Dépôt archivé, sans mise à jour depuis 2021 : compatibilité avec un GNOME récent non garantie.

## Ce que ce n'est pas
Pas un thème complet documenté ni maintenu.

## Alternatives
Non documenté.

## Pour toi
À ignorer : thème de bureau abandonné, sans rapport avec ton métier.

