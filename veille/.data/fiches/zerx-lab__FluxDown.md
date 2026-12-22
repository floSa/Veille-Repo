---
schema: 1
depot: zerx-lab/FluxDown
source_readme_sha: 3cf39a1c965a9ece
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, télémétrie]
verdict: surveiller
---

# zerx-lab/FluxDown

> **Gestionnaire de téléchargements** multiprotocole avec API et serveur MCP, pour bureau, mobile et NAS.

## Le problème
Les gros téléchargements lents ou interrompus, et leur pilotage à distance ou par script, restent pénibles.

## Ce que ça fait vraiment
Moteur Rust à segmentation dynamique : HTTP, FTP, BitTorrent, eD2K, HLS et DASH, avec reprise via SQLite ou PostgreSQL.
Clients bureau, web, mobile et CLI, extension navigateur.
API REST, JSON-RPC compatible aria2 et serveur MCP à 12 outils.

## Comment c'est branché
```mermaid
flowchart TD
  ui["crates/app"] --> agent["native/agent"]
  web["web/src"] --> agent
  agent --> daemon["native/daemon"]
  daemon --> engine["native/engine"]
  cli["native/cli"] --> agent
  mob["mobile/Android"] --> agent
```

## Essayer
```bash
docker compose -f docker/docker-compose.yml up -d
fluxdown ping
fluxdown add "https://example.com/file.zip"
```

## Coût et pièges
Local gratuit sans compte ; FluxCloud optionnel. Statistiques d'installation et d'activité actives, désactivables par `analytics_enabled`. Ne pas exposer le port 17800 avant d'avoir défini la clé.

## Ce que ce n'est pas
Le README précise que ce n'est pas une application sans télémétrie.
Les anciens APK Flutter ne se mettent pas à jour vers la nouvelle version Android. Projet jeune, avec beaucoup d'issues ouvertes.

## Alternatives
Aucun autre dépôt nommé dans le README.

## Pour toi
À surveiller si tu veux faire télécharger des jeux de données ou des poids par un agent via MCP ; la jeunesse du projet invite à attendre.

