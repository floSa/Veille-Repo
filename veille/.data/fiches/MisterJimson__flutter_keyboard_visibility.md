---
schema: 1
depot: MisterJimson/flutter_keyboard_visibility
source_readme_sha: 97ce5eb6bbcb0cf7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# MisterJimson/flutter_keyboard_visibility

> **Paquet Flutter** qui signale l'apparition du clavier et permet de le fermer au tap.

## Le problème
Une interface mobile doit réagir quand le clavier s'ouvre, sans code natif propre à chaque plateforme.

## Ce que ça fait vraiment
Offre un builder, un provider et un contrôleur avec flux pour connaître la visibilité du clavier.
`KeyboardDismissOnTap` ferme le clavier au tap extérieur ; un réglage global simule la visibilité en test.
Android et iOS sont natifs ; web et bureau renvoient faux.

## Comment c'est branché
```mermaid
flowchart TD
  FK["flutter_keyboard_visibility/lib"] --> PI["platform_interface/lib"]
  FK --> AN["android"]
  FK --> IO["ios"]
  WE["web/lib"] --> PI
  LI["linux/lib"] --> PI
  EX["example"] --> FK
```

## Essayer
Aucune commande documentée : ajouter le paquet puis entourer l'arbre de widgets avec `KeyboardVisibilityBuilder` ou `KeyboardVisibilityProvider`.

## Coût et pièges
Gratuit, nécessite un projet Flutter. Sur web et bureau, la valeur reste toujours fausse.

## Ce que ce n'est pas
Pas une gestion des marges ou de la hauteur du clavier.
Pas un support réel du bureau malgré les paquets présents.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : brique d'interface mobile Flutter, hors de ton terrain data et MLOps.

