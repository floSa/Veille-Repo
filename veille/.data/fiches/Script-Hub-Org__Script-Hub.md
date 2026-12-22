---
schema: 1
depot: Script-Hub-Org/Script-Hub
source_readme_sha: 5e197c47366e40bc
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Script-Hub-Org/Script-Hub

> Convertisseur de règles et modules entre applications de proxy (Surge, Loon, Stash, Quantumult X).

## Le problème
Chaque application de proxy a son format de réécriture et de scripts. Un module écrit pour l'une ne marche pas dans l'autre.

## Ce que ça fait vraiment
Il analyse réécritures, modules, plugins, jeux de règles et scripts, puis produit le format cible. Il permet de modifier les arguments d'un module distant sans le copier localement. Une interface web offre l'import direct. Un déploiement serveur sans application proxy est en test.

## Comment c'est branché
```mermaid
flowchart TD
  IX["index.js"] --> SV["service.js"]
  SV --> SH["script-hub.js"]
  SH --> RP["Rewrite-Parser.js"]
  SH --> RL["rule-parser.js"]
  SH --> SC["script-converter.js"]
  RP --> EN["env/env.js"]
```

## Essayer
Installation décrite dans la documentation externe. Seule commande du README :
```bash
pnpm preview
```

## Coût et pièges
Gratuit, mais il suppose une application de proxy compatible, parfois payante. Les scripts convertis viennent de tiers : les lire avant de les exécuter.

## Ce que ce n'est pas
Ce n'est pas un proxy ni un VPN. La compatibilité des scripts convertis n'est pas garantie.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utilitaire d'amateurs de proxy sur mobile, sans usage en data ou MLOps.

