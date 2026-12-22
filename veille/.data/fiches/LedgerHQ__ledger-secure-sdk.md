---
schema: 1
depot: LedgerHQ/ledger-secure-sdk
source_readme_sha: a8fddc7e0d84f4eb
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# LedgerHQ/ledger-secure-sdk

> **SDK C** pour développer des applications sur portefeuilles matériels Ledger.

## Le problème
Une application embarquée Ledger doit dialoguer avec l'OS BOLOS et ses fonctions cryptographiques.

## Ce que ça fait vraiment
Bibliothèques de cryptographie, d'interface (NBGL, BAGL) et de transport USB ou Bluetooth.
Les Makefile compilent par appareil ; une branche `API_LEVEL_` par version d'OS.

## Comment c'est branché
```mermaid
flowchart TD
  S["lib_standard_app"] --> C["lib_cxng"]
  S --> U["lib_stusb"]
  S --> B["lib_blewbxx"]
  F["app_features"] --> N["lib_nbgl"]
  M["Makefile.standard_app"] --> T["target script.ld"]
```

## Essayer
```bash
grep API_LEVEL Makefile.defines | head -n1
make doc-wallet
pip install pre-commit
```

## Coût et pièges
La version du SDK doit correspondre à l'OS de l'appareil. L'image Docker de Ledger est la voie recommandée.

## Ce que ce n'est pas
Pas un SDK d'intégration côté ordinateur ou web.

## Alternatives
Non documenté.

## Pour toi
À ignorer : développement embarqué pour crypto-actifs, sans lien avec la data ou l'IA.

