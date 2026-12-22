---
schema: 1
depot: AztecProtocol/aztec-packages
source_readme_sha: 108a6ed6be45fe09
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: ignorer
---

# AztecProtocol/aztec-packages

> **Monorepo** du protocole Aztec : prouveur, circuits Noir et contrats Ethereum pour développeurs blockchain.

## Le problème
Exécuter des transactions confidentielles sur Ethereum exige des preuves à divulgation nulle et des contrats capables de les vérifier. Construire cette chaîne soi-même est très lourd.

## Ce que ça fait vraiment
`barretenberg` est le prouveur et héberge la machine virtuelle Aztec. `l1-contracts` contient les contrats Solidity qui traitent les rollups. `noir-projects` regroupe les circuits du protocole. Le nœud, le client et la documentation vivent dans le sous-module `labs`.

## Comment c'est branché
```mermaid
flowchart TD
  noir["noir-projects : circuits Noir"] --> bb["barretenberg/cpp : prouveur"]
  avm["avm-transpiler"] --> bb
  bb --> l1["l1-contracts : Solidity"]
  bb --> bbts["barretenberg/ts"]
  boot["bootstrap.sh, ci.sh"] --> noir
```

## Essayer
Aucune commande documentée dans le README. Les paquets sont publiés sur npm sous `@aztec-foundation` et dans les releases GitHub.

## Coût et pièges
Licence Apache-2.0. Le README ne détaille ni l'installation ni les besoins de compilation, il renvoie vers CI.md.

## Ce que ce n'est pas
Ce n'est pas un kit de démarrage pour écrire une application Aztec : pour cela, le README renvoie au dépôt `labs`.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf projet de preuve à divulgation nulle : rien ici ne touche à la data ou au MLOps.

