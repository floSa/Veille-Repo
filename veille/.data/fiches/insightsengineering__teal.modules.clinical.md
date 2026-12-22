---
schema: 1
depot: insightsengineering/teal.modules.clinical
source_readme_sha: 6344bd1b2fb877de
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# insightsengineering/teal.modules.clinical

> **Modules R Shiny** pour les tableaux et graphiques standards d'essais cliniques CDISC.

## Le problème
Reprogrammer à chaque étude les mêmes sorties cliniques coûte du temps.

## Ce que ça fait vraiment
Forest plots, Kaplan-Meier, MMRM, régressions logistique et de Cox, profils patients.
Chaque fichier `tm_` définit un module Shiny ; la plupart s'appuient sur `tern`.

## Comment c'est branché
```mermaid
flowchart TD
  D["data/tmc_ex_adsl.rda"] --> T["R/tm_t_summary.R"]
  T --> U["R/utils.R"]
  G["R/tm_g_km.R"] --> U
  A["R/tm_a_mmrm.R"] --> V["R/validate_standard_inputs.R"]
  T --> TT["tests/testthat"]
```

## Essayer
```r
install.packages('teal.modules.clinical')
pak::pak("insightsengineering/teal.modules.clinical")
```

## Coût et pièges
Nécessite R et des données au format CDISC.
Une démo Shinylive permet de tester sans installer.

## Ce que ce n'est pas
Pas une validation réglementaire de tes résultats.
Peu utile hors essais cliniques.

## Alternatives
Non documenté.

## Pour toi
À surveiller si tu travailles en pharma sous R ; sinon sans usage, car tout suppose CDISC.

