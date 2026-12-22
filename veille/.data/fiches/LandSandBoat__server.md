---
schema: 1
depot: LandSandBoat/server
source_readme_sha: 573192527ea2ee8a
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# LandSandBoat/server

> **Émulateur libre de serveur pour le jeu en ligne Final Fantasy XI.**

## Le problème
Les joueurs veulent héberger et modifier leur propre serveur FFXI.
Le serveur officiel n'est pas modifiable.

## Ce que ça fait vraiment
Un moteur C++ gère carte et monde et charge la logique de jeu écrite en Lua.
Les données viennent de fichiers YAML et de tables SQL, avec des migrations.
Des modules ajoutent des variantes personnalisées.

## Comment c'est branché
```mermaid
flowchart TD
  CMN["src/common"] --> MAP["src/map"]
  CMN --> WLD["src/world"]
  ZON["scripts/zones"] --> MAP
  MOD["modules"] --> MAP
  SQL["sql"] --> MAP
  TLS["tools - migrations"] --> SQL
```

## Essayer
Aucune commande documentée dans le README ; suivre le guide de démarrage du wiki.

## Coût et pièges
Compilation C++ et base MariaDB à exploiter.
La liste de ce qui fonctionne est sur le wiki : l'émulation n'est pas complète.

## Ce que ce n'est pas
Pas le jeu ni son client.
Pas un produit autorisé par l'éditeur, à notre connaissance non documenté dans le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : émulation de serveur de jeu, sans lien avec tes sujets.

