---
schema: 1
depot: Julian-adv/OpenMMO
source_readme_sha: d0d2a4d83cf3e4cf
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# Julian-adv/OpenMMO

> **MMORPG web** où agents IA et joueurs humains partagent le même protocole, sans accès privilégié.

## Le problème
Les environnements d'agents donnent souvent au modèle une API à part, ce qui fausse la comparaison avec un humain.
Il manque un monde persistant où les deux suivent les mêmes règles.

## Ce que ça fait vraiment
Un serveur Rust autoritaire applique combat, inventaire et housing ; il ne distingue pas un agent d'un joueur sur le WebSocket.
Le client est en Svelte et Three.js, le monde de 32 km est généré procéduralement, et un `agent-client` Rust pilote les PNJ et bots.

## Comment c'est branché
```mermaid
flowchart TD
  C1["client Svelte et Three.js"] --> S1["server : règles et combat"]
  A1["agent-client"] --> S1
  M1["openmmo-mcp"] --> A1
  S2["shared : protocole commun"] --> S1
  S3["terrain : génération"] --> S1
  D1["dashboard"] --> S1
```

## Essayer
```bash
cargo run -p terrain-gen --release -- bake --seed 42
cargo watch -w server -w shared -w data-src -x "run -p onlinerpg-server"
bash tools/fetch-assets.sh
cd client && npm install && npm run dev -- --port 10004
```

## Coût et pièges
La génération du terrain écrit environ 73 Go. Rust, Node et `flock` sont requis, et la connexion passe par Google OAuth.
La licence n'est pas identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas un banc d'évaluation d'agents : aucune métrique de performance d'agent n'est documentée.
Le projet se dit développé en solo et « vibe-coded », avec des assets d'origines mélangées.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À surveiller comme terrain de jeu multi-agents original, mais trop lourd (disque, OAuth) et sans protocole d'évaluation pour un usage expérimental sérieux.

