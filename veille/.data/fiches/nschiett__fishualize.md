---
schema: 1
depot: nschiett/fishualize
source_readme_sha: 79236b1b5818e953
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# nschiett/fishualize

> Paquet R de palettes de couleurs inspirées de poissons, pour ggplot2 et les graphiques de base.

## Le problème
Les palettes par défaut sont ternes ; on veut des couleurs naturelles, cohérentes et utilisables en continu ou en discret.

## Ce que ça fait vraiment
Une palette par espèce, définie par cinq couleurs dominantes. `fish()` génère une palette pour les graphiques de base ; `scale_color_fish()` et `scale_fill_fish_d()` servent à ggplot2. `add_fishape()` ajoute des silhouettes de poissons. Les exemples utilisent rfishbase et des cartes du monde.

## Comment c'est branché
```mermaid
flowchart LR
    A["fish_palettes : liste d'espèces"] --> B["fish : palette"]
    B --> C["Graphiques de base R"]
    A --> D["scale_color_fish et scale_fill_fish"]
    D --> E["ggplot2"]
    F["add_fishape"] --> E
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```r
install.packages("fishualize")
library(fishualize)
pal <- fish(256, option = "Trimma_lantana")
image(volcano, col = pal)
```

## Coût et pièges
Gratuit, demande R. Dernier push en avril 2024 et aucune licence déclarée dans le catalogue.

## Ce que ce n'est pas
Pas une bibliothèque Python ni un outil de visualisation complet : seulement des échelles de couleurs et des silhouettes pour R.

## Alternatives
Le paquet `harrypotter`, dont la structure a inspiré celle-ci (cité dans les crédits).

## Pour toi
À ignorer : seulement utile si tu graphes en R pour le plaisir ; sans licence déclarée, peu d'intérêt pour un profil data, IA ou MLOps en Python.

