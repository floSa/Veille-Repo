---
schema: 1
depot: ruffle-rs/ruffle
source_readme_sha: d0f2dd68f65db7ea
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

# ruffle-rs/ruffle

> **Émulateur Flash** en Rust, pour bureau et navigateur, pour relire les anciens contenus SWF.

## Le problème
Depuis l'abandon de Flash, des jeux et animations SWF sont devenus illisibles.

## Ce que ça fait vraiment
Lit les SWF, exécute ActionScript 1, 2 et 3 et rend via plusieurs backends. Le même cœur sert le bureau et le web en WebAssembly. Des outils analysent des lots de SWF et exportent des captures PNG.

## Comment c'est branché
```mermaid
flowchart TD
  SW["swf/src"] --> CO["core/src avm1 avm2"]
  CO --> RE["render"]
  CO --> DE["desktop/src"]
  CO --> WB["web/src"]
  TS["tests/tests"] --> CO
  EX["exporter/src"] --> CO
```

## Essayer
```bash
cargo run --release --package=ruffle_desktop -- test.swf
```

## Coût et pièges
Gratuit. Compiler demande Rust stable et Java ; des builds nocturnes évitent la compilation.

## Ce que ce n'est pas
Pas une compatibilité complète : le projet se dit inachevé, avec beaucoup d'issues ouvertes.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf besoin de relire un vieux contenu pédagogique en Flash, hors sujet data et IA.

