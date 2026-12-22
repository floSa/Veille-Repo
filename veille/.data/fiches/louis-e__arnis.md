---
schema: 1
depot: louis-e/arnis
source_readme_sha: 11c941beae1ddcfe
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, télémétrie]
verdict: surveiller
---

# louis-e/arnis

> **Générateur de mondes Minecraft** à partir de lieux réels, avec interface graphique et ligne de commande.

## Le problème
Reproduire une ville ou un relief réel à la main dans Minecraft est interminable.

## Ce que ça fait vraiment
On choisit un rectangle sur la carte. L'outil récupère OpenStreetMap et des données d'altitude, projette les coordonnées, génère terrain, bâtiments, arbres et structures, puis écrit un monde Java, Bedrock ou Luanti. Un module de télémétrie existe.

## Comment c'est branché
```mermaid
flowchart TD
  G["gui.rs / args.rs"] --> R["retrieve_data.rs"]
  R --> O["osm_parser.rs"]
  R --> E["elevation/"]
  O --> T["map_transformation/"]
  T --> P["element_processing/"]
  E --> GR["ground_generation.rs"]
  P --> W["world_editor/"]
  GR --> W
```

## Essayer
```bash
cargo run --release
nix run github:louis-e/arnis -- --output-dir=YOUR_PATH/.minecraft/saves --bbox="min_lat,min_lng,max_lat,max_lng"
```

## Coût et pièges
Gratuit sous Apache-2.0. Il faut un dossier de sauvegarde Minecraft ; une politique de confidentialité est publiée.

## Ce que ce n'est pas
Pas une copie fidèle : le résultat dépend de la couverture OpenStreetMap et des données d'altitude.

## Alternatives
Non documenté.

## Pour toi
À surveiller pour sa chaîne de traitement géospatial, instructive si tu manipules OpenStreetMap et des altitudes.

