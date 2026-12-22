---
schema: 1
depot: lichess-org/lila
source_readme_sha: 74fdea8c03a8f45e
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# lichess-org/lila

> **Serveur d'échecs en ligne** en Scala qui fait tourner lichess.org, pour contributeurs.

## Le problème
Faire jouer en temps réel des millions de parties demande un serveur asynchrone, de l'analyse distribuée et une recherche.

## Ce que ça fait vraiment
Gère parties, tournois, simultanées, études, forums, équipes, puzzles et API. Analyse via fishnet et Stockfish, parties dans MongoDB indexées par Elasticsearch, WebSocket dans un serveur séparé relié par Redis.

## Comment c'est branché
```mermaid
flowchart TD
  P["Joueur"] --> H["Routes HTTP"]
  H --> G["Game.scala"]
  G --> M["MongoDB"]
  WS["Service WebSocket"] --> R["Redis"]
  H --> A["Analyser.scala"]
  A --> F["FishnetApi.scala"]
  S["AnySearch.scala"] --> ES["Elasticsearch"]
```

## Essayer
```bash
./lila.sh
run
```

## Coût et pièges
Gratuit, AGPL-3.0. L'environnement de développement (Scala, MongoDB, Redis) est décrit dans le wiki ; la JVM n'est pas dans la liste des prérequis.

## Ce que ce n'est pas
Pas un serveur d'échecs clé en main à déployer chez soi. L'architecture de production décrite date de juillet 2022.

## Alternatives
Non documenté.

## Pour toi
À ignorer en tant qu'outil, mais sa base PGN publique mérite d'être retenue comme source de données.

