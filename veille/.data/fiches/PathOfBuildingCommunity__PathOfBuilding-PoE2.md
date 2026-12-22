---
schema: 1
depot: PathOfBuildingCommunity/PathOfBuilding-PoE2
source_readme_sha: 420d45e3855453c6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# PathOfBuildingCommunity/PathOfBuilding-PoE2

> **Planificateur de personnages** hors ligne pour le jeu Path of Exile 2.

## Le problème
Comparer compétences, objets et arbre passif à la main ne permet pas d'estimer les dégâts et la survie.

## Ce que ça fait vraiment
Calcule attaque et défense, détaille le calcul, gère arbre passif, gemmes, objets et groupe. Importe des personnages, cherche des améliorations sur le site d'échange et partage des builds par code. Écrit en Lua, avec mise à jour automatique.

## Comment c'est branché
```mermaid
flowchart TD
  A["ControlHost.lua"] --> B["TreeTab.lua"]
  A --> C["ItemsTab.lua"]
  B --> D["CalcsTab.lua"]
  C --> D
  D --> E["Modules de calcul"]
  E --> F["Data"]
  C --> G["TradeQuery.lua"]
```

## Essayer
Aucune commande documentée : installateur ou archive portable dans les releases.

## Coût et pièges
Gratuit. Les modificateurs non pris en charge apparaissent en rouge et faussent les estimations. La licence est à lire avant réutilisation.

## Ce que ce n'est pas
Pas un outil officiel du jeu ni une simulation de combat : ce sont des calculs théoriques.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : outil de joueur, sans application data ou IA.

