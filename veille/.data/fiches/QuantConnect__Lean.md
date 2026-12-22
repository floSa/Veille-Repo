---
schema: 1
depot: QuantConnect/Lean
source_readme_sha: c93d2d649740ffdb
ecrite_le: 2026-12-22
nature: outil
deploiement: pip
prerequis: [Docker, version de Python]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# QuantConnect/Lean

> **Moteur de trading algorithmique** événementiel pour backtests et exécution réelle, destiné aux quants.

## Le problème
Construire un backtest réaliste puis le passer en production exige beaucoup de plomberie.

## Ce que ça fait vraiment
Le moteur assemble des composants enfichables, diffuse les données de marché à l'algorithme et route les ordres vers un courtier.
Les stratégies s'écrivent en C# ou Python, avec options, futures et données alternatives.
La CLI `lean` lance recherche, backtest, optimisation et live dans Docker.

## Comment c'est branché
```mermaid
flowchart TD
  A["Engine.cs"] --> S["BrokerageSetupHandler.cs"]
  A --> D["Data Feed"]
  S --> Al["Trading Algorithm"]
  D --> Al
  Al --> T["BrokerageTransactionHandler.cs"]
  T --> B["Brokerage Adapter"]
  T --> P["SecurityPortfolioManager.cs"]
```

## Essayer
```bash
pip install lean
lean project-create
lean backtest
```

## Coût et pièges
Gratuit sous Apache-2.0 ; les données et les services cloud QuantConnect peuvent être payants, à vérifier. Docker requis pour la CLI.

## Ce que ce n'est pas
Pas une source de stratégies rentables ni un conseil financier.
Le moteur est en C# : le déboguer localement demande le SDK dotnet 10.

## Alternatives
non documenté

## Pour toi
À surveiller : bon terrain d'application pour des modèles sur séries temporelles financières, seulement si tu travailles en finance.

