---
schema: 1
depot: chipsalliance/diplomacy
source_readme_sha: 036ec445691c3f74
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [matière insuffisante]
verdict: ignorer
---

# chipsalliance/diplomacy

> **Cadre de négociation de paramètres** pour Chisel, destiné aux concepteurs de circuits.

## Le problème
Les paramètres d'interconnexion entre blocs matériels doivent concorder avant la génération.
Les propager à la main est source d'erreurs.

## Ce que ça fait vraiment
S'organise autour de LazyModule et d'un graphe de nœuds.
Les nœuds source, puits, nexus et adaptateurs échangent des paramètres avant l'instanciation du matériel.
Le tout est compilé avec Mill et empaqueté avec Nix.

## Comment c'est branché
```mermaid
flowchart TD
  FLAKE["flake.nix"] --> PKG["nix/pkgs/diplomacy.nix"]
  PKG --> MILL["build.sc et common.sc"]
  MILL --> LM["lazymodule"]
  LM --> NODES["nodes BaseNode"]
  NODES --> VAR["SourceNode SinkNode"]
  NODES --> BB["bundlebridge"]
```

## Essayer
```bash
nix develop .#diplomacy -c mill mill.bsp.BSP/install
```

## Coût et pièges
Nix avec les flakes. La documentation est annoncée mais quasi absente, et le dernier push date de plus d'un an (décembre 2025).

## Ce que ce n'est pas
Ce n'est pas un générateur de puce complet.
Ce n'est pas un projet documenté pour débuter.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil de conception matérielle Chisel, sans lien avec un travail data ou MLOps.

