---
schema: 1
depot: spaceandtimefdn/sxt-proof-of-sql
source_readme_sha: 04469c98b1e0aa40
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence à vérifier, matière insuffisante]
verdict: surveiller
---

# spaceandtimefdn/sxt-proof-of-sql

> **Bibliothèque de preuves cryptographiques** attestant qu'un résultat de requête SQL est correct.

## Le problème
Un résultat SQL calculé par un tiers ne peut pas être vérifié sans refaire le calcul.

## Ce que ça fait vraiment
`crates/proof-of-sql` génère les preuves, le planner traduit le SQL en plans.
Des contrats Solidity vérifient les preuves sur blockchain.
Le README se limite à un renvoi vers celui du crate.

## Comment c'est branché
```mermaid
flowchart TD
  pl["proof-of-sql-planner"] --> core["crates/proof-of-sql"]
  bench["proof-of-sql-benches"] --> core
  core --> sol["solidity/src"]
  pre["solidity/preprocessor"] --> sol
  tau["powers-of-tau-util"] --> core
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Compilation Rust. Licence non identifiée par GitHub : la lire avant tout usage.

## Ce que ce n'est pas
Ce n'est pas une base de données ni un moteur SQL complet.
La couverture SQL, les performances et le coût de vérification ne sont pas documentés ici.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller par curiosité pour le calcul vérifiable sur des données ; la matière fournie ne permet pas d'envisager un usage.

