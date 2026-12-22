---
schema: 1
depot: jdx/usage
source_readme_sha: cf07935cbe8dd7f3
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# jdx/usage

> Spécification KDL et outil pour décrire une CLI une fois et générer ses annexes.

## Le problème
Aide, complétions shell, pages de manuel et documentation d'une commande se maintiennent à la main et divergent.

## Ce que ça fait vraiment
On décrit commandes, options et arguments dans un fichier KDL, puis `usage` génère complétions, Markdown, pages man et SDK TypeScript ou Python. Un framework Rust (`usage-rs`) dérive l'analyseur et la spécification depuis les structures. Les scripts peuvent déclarer leurs arguments en commentaires.

## Comment c'est branché
```mermaid
flowchart TD
  EXA["examples usage.kdl"] --> LIB["lib/src"]
  LIB --> CLI["cli/src"]
  DER["derive/src"] --> RS["usage-rs/src"]
  RS --> ARGV["argv/src"]
  CLAP["clap_usage/src"] --> LIB
  CORP["corpus"] --> CONF["conformance/tests"]
  CONF --> ARGV
```

## Essayer
```bash
mise use -g usage
brew install usage
cargo install usage-cli --locked
usage lint mycli.usage.kdl
usage generate markdown --file mycli.usage.kdl --out-file reference.md
```

## Coût et pièges
Gratuit, MIT. Les scripts de complétion générés ont besoin de `usage` au moment de compléter.

## Ce que ce n'est pas
Ce n'est pas un framework CLI Python. La version Go est une préversion à ne pas adopter.

## Alternatives
Aucune nommée comme remplacement ; le README propose une migration depuis clap.

## Pour toi
À surveiller si tu maintiens des scripts shell d'exploitation : déclarer les arguments en commentaires évite de réécrire l'aide.

