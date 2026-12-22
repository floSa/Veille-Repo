---
schema: 1
depot: haskell/ghcup-metadata
source_readme_sha: f65cce7a40bfb3b3
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# haskell/ghcup-metadata

> **Tables YAML** associant versions d'outils Haskell et URL de binaires, pour GHCup.

## Le problème
GHCup doit savoir où télécharger chaque version selon architecture, plateforme et distribution.

## Ce que ça fait vraiment
Publie plusieurs canaux : principal, vanilla, préversions, compilation croisée, outils tiers.
`ghcup-gen` valide les fichiers et teste les liens.
Les YAML modifiés sont signés en GPG.

## Comment c'est branché
```mermaid
flowchart TD
  GEN["ghcup-gen/Generate.hs"] --> M["ghcup-0.1.0.yaml"]
  VAL["ghcup-gen/Validate.hs"] --> M
  VAL --> P["ghcup-prereleases-0.1.0.yaml"]
  M --> SIG["signatures GPG"]
  V["ghcup-vanilla-0.1.0.yaml"] --> SIG
```

## Essayer
```bash
ghcup config add-release-channel prereleases
ghcup config set url-source vanilla
cabal run ghcup-gen -- check -f ghcup-0.0.8.yaml
```

## Coût et pièges
Gratuit ; les préversions et compilateurs croisés sont expérimentaux.
Aucune licence déclarée.

## Ce que ce n'est pas
Pas GHCup lui-même ni un dépôt de binaires.

## Alternatives
Non documenté.

## Pour toi
À ignorer : utile seulement si tu gères une chaîne Haskell.

