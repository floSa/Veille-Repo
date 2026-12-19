---
schema: 1
depot: degenview/degenview
source_readme_sha: e9f03817b45364ec
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# degenview/degenview

> Application de bureau en Rust, alternative libre à TradingView, avec Pine Script v6 exécuté en local.

## Le problème
TradingView impose compte et abonnement, et tes scripts, alertes et portefeuilles vivent sur leurs serveurs.

## Ce que ça fait vraiment
Graphiques crypto, actions, forex et marchés de prédiction, 18 types de graphiques, plus de 80 outils de dessin, plus de 25 indicateurs. Exécute Pine Script v6 en local, avec débogueur. Alertes, trading papier, portefeuilles, serveur MCP optionnel. Données stockées sur ta machine.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    D["Sources de marché"] --> C["Graphiques"]
    C --> P["Pine Script local"]
    C --> A["Alertes"]
    C --> T["Trading papier"]
    M["Serveur MCP local"] --> C
```

## Essayer
```bash
brew install --cask degenview/degenview/degenview
flatpak install --user DegenView-<tag>-linux-<x64|arm64>.flatpak
flatpak run es.nico.degenview
```

## Coût et pièges
Gratuit. Certaines sources demandent une clé (Oanda, Tiingo, Alpaca) ; l'assistant IA utilise ta propre clé. Installateur Windows non signé. Compilation : voir BUILDING.md.

## Ce que ce n'est pas
Pas un outil de trading réel : le trading est simulé. Pas affilié à TradingView. Certaines données sont retardées de 15 minutes.

## Alternatives
TradingView, nommé comme l'outil remplacé.

## Pour toi
À surveiller : utile pour visualiser des séries financières et scripter localement, mais hors périmètre direct data/IA.

