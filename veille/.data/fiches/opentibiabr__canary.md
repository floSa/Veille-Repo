---
schema: 1
depot: opentibiabr/canary
source_readme_sha: 25f03b4fe558ca53
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# opentibiabr/canary

> **Émulateur de serveur** MMORPG OpenTibia en C++ et Lua, pour sa communauté.

## Le problème
Faire tourner son propre serveur compatible Tibia exige un moteur, des scripts et une base.
Assembler ces pièces à la main est long.

## Ce que ça fait vraiment
Le serveur C++20 gère jeu, créatures et objets et expose une API Lua pour les datapacks.
Il persiste dans MariaDB et fournit un démarrage Docker avec site MyAAC et service de connexion.
Tests automatisés et outils de développement sont inclus.

## Comment c'est branché
```mermaid
flowchart TD
  M["canary_server.cpp"] --> G["src/game"]
  G --> CR["src/creatures"]
  G --> L["src/lua"]
  M --> IO["src/io"]
  IO --> SQL["schema.sql"]
  L --> DP["data et datapacks"]
  T["tests"] --> G
```

## Essayer
```bash
cp .env.dist .env
docker compose up -d --build
```
Depuis le dossier `docker`.

## Coût et pièges
Le quickstart est prévu pour un usage local ou LAN : ne pas l'exposer avec les comptes par défaut.
Un client de jeu compatible est à préparer séparément.

## Ce que ce n'est pas
Ce n'est pas un serveur officiel Tibia.
Les builds nocturnes peuvent contenir des comportements non stables.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : serveur de jeu, sans lien avec la data ou l'IA.

