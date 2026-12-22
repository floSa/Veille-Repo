---
schema: 1
depot: waditu/czsc
source_readme_sha: 437ca8db4b2f2e77
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# waditu/czsc

> **Bibliothèque d'analyse technique** selon la théorie de Chan, cœur Rust et interface Python.

## Le problème
Identifier à la main fractales, segments et pivots de cette théorie est lent et subjectif.

## Ce que ça fait vraiment
Détecte fractales, « bi » et zones pivot sur des chandeliers.
Plus de 220 fonctions de signaux, logique signal, événement, position.
Backtest par poids via `wbt` et graphiques HTML.
Connecteurs Tushare, TQSdk et CCXT.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["czsc-core"] --> PY["czsc-python"]
  SIG["czsc-signals"] --> PY
  TR["czsc-trader"] --> PY
  PY --> INIT["czsc/__init__.py"]
  CONN["czsc/connectors"] --> INIT
  UT["czsc/utils"] --> INIT
```

## Essayer
```bash
pip install czsc -U
uv pip install czsc
```

## Coût et pièges
Bibliothèque gratuite ; les sources de données peuvent demander compte ou jeton. Python 3.10 minimum ; Rust et maturin pour compiler. La 1.0 est incompatible avec la 0.9.

## Ce que ce n'est pas
Ce n'est pas un système de gain garanti : la théorie n'est pas validée par le README.
Documentation surtout en chinois.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller pour l'architecture Rust et PyO3 ; la méthode de trading reste à valider avant tout usage.

