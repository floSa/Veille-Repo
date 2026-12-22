---
schema: 1
depot: Polymarket/polymarket-cli
source_readme_sha: e7dc1a50b294b253
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée, dépend d'un SaaS]
verdict: surveiller
---

# Polymarket/polymarket-cli

> **CLI Rust pour consulter et échanger sur les marchés prédictifs Polymarket, scripts inclus.**

## Le problème
Interroger les marchés et passer des ordres demande de câbler API et contrats on-chain.
Les scripts et agents veulent une sortie JSON simple.

## Ce que ça fait vraiment
Il liste marchés, événements, carnets et historiques de prix sans portefeuille.
Avec une clé privée : ordres, approbations de contrats, opérations de jetons et pont entre chaînes.
Sortie tableau ou JSON, shell interactif.

## Comment c'est branché
```mermaid
flowchart TD
  main["src/main.rs"] --> conf["src/config.rs"]
  main --> cmd["commands/mod.rs"]
  cmd --> mk["markets.rs"]
  cmd --> clob["clob.rs"]
  clob --> auth["src/auth.rs"]
  mk --> out["output/mod.rs"]
  clob --> out
```

## Essayer
```bash
brew tap Polymarket/polymarket-cli https://github.com/Polymarket/polymarket-cli
brew install polymarket
polymarket markets list --limit 5
polymarket -o json markets list --limit 3
```

## Coût et pièges
Les ordres engagent de l'argent réel et les opérations on-chain coûtent du gas en MATIC.
La clé privée est stockée en clair dans `~/.config/polymarket/config.json`.

## Ce que ce n'est pas
Ce n'est pas un logiciel stable : l'éditeur le dit expérimental.
Ce n'est pas un robot de trading ; l'accès peut être géobloqué.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller en lecture seule : les prix en JSON sont un jeu de données de probabilités collectives exploitable, sans donner de clé à un agent.

