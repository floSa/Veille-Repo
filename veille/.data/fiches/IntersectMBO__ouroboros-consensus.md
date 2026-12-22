---
schema: 1
depot: IntersectMBO/ouroboros-consensus
source_readme_sha: ffcbc24578485871
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# IntersectMBO/ouroboros-consensus

> **Implémentation Haskell** des algorithmes de consensus Ouroboros, utilisés par les nœuds Cardano.

## Le problème
Un nœud de chaîne doit choisir la bonne chaîne, valider les blocs et survivre aux changements d'ère du protocole.

## Ce que ça fait vraiment
Cinq bibliothèques : consensus générique, protocoles, intégration Cardano, diffusion réseau et backend LSM. Les blocs sont validés puis ChainDB choisit et persiste la chaîne. Un combinateur gère les hard forks. Des outils analysent ou génèrent des chaînes.

## Comment c'est branché
```mermaid
flowchart TD
  CARD["Cardano.hs"] --> HF["Combinator.hs"]
  HF --> VAL["validation"]
  VAL --> CDB["ChainDB Impl.hs"]
  CDB --> IMM["ImmutableDB.hs"]
  CDB --> VOL["VolatileDB.hs"]
  CDB --> MEM["Mempool API.hs"]
  MEM --> FORGE["Forging.hs"]
```

## Essayer
```bash
cabal build all
cabal test all
cabal run db-analyser
```

## Coût et pièges
Chaîne Haskell avec Cabal, éventuellement Nix, et le dépôt de paquets CHaP. La mémoire nécessaire n'est pas chiffrée dans le README ; prévoir des compilations lourdes.

## Ce que ce n'est pas
Ce n'est pas un nœud Cardano complet. Les sous-bibliothèques `unstable-` peuvent casser sans changement de version.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : infrastructure blockchain en Haskell, loin d'un profil data ; utile seulement pour étudier une architecture très typée avec spécification formelle.

