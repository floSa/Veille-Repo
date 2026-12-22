---
schema: 1
depot: ucb-bar/constellation
source_readme_sha: 1e1bd38e2e77d1e4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [dernier commit ancien]
verdict: ignorer
---

# ucb-bar/constellation

> **Générateur Chisel** de réseaux sur puce, pour concepteurs de SoC à nombreux cœurs.

## Le problème
Relier de nombreux cœurs et accélérateurs sans interblocage demande une interconnexion vérifiée.

## Ce que ça fait vraiment
Génère des réseaux à commutation de paquets, wormhole, avec réseaux virtuels et contrôle par crédits.
Gère des topologies arbitraires et compile des tables de routage sans interblocage.
Transporte AXI-4 et TileLink, et s'intègre à Chipyard.

## Comment c'est branché
```mermaid
flowchart TD
  A["build.sbt"] --> B["src/main"]
  C["scripts/install-espresso.sh"] --> D["espresso"]
  D --> B
  B --> E["src/test"]
  F["scripts/vis.py"] --> B
  G["docs/source"] --> H[".readthedocs.yaml"]
```

## Essayer
Aucune commande documentée dans le README ; la documentation est sur constellation.readthedocs.io.

## Coût et pièges
Gratuit. Il faut la chaîne Scala et Chisel, souvent au sein de Chipyard.

## Ce que ce n'est pas
Ce n'est pas un réseau logiciel : c'est de la génération RTL.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf recherche en architecture matérielle, loin du MLOps.

