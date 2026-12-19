---
schema: 1
depot: frank890417/taiwan-md
source_readme_sha: 1fd0e4ba2fca514f
ecrite_le: 2026-12-19
nature: dataset
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# frank890417/taiwan-md

> Base de connaissances ouverte sur Taïwan, en 13 langues, avec connecteur MCP et CLI pour les assistants.

## Le problème
Les IA décrivent Taïwan de façon fragmentaire ; il manque une source structurée, citée et lisible par des machines.

## Ce que ça fait vraiment
Plus de 1 400 articles en chinois traditionnel (source de référence), projetés en 13 langues. Site Astro, graphe de connaissances D3, CLI `npx taiwanmd`, serveur MCP local sans clé d'API, plugin Claude Code pour contribuer. Un scanner détecte le texte IA creux et les citations manquantes.

## Comment c'est branché
```mermaid
flowchart LR
  A[knowledge/ source zh-TW] --> B[scripts/core/sync.sh]
  B --> C[src/content/ langues]
  C --> D[Site Astro]
  A --> E[cli/ taiwanmd + MCP]
  A --> F[llms.txt / API JSON]
```

## Essayer
```bash
npx taiwanmd
claude mcp add taiwanmd -- npx -y taiwanmd mcp serve
git clone https://github.com/frank890417/taiwan-md.git
cd taiwan-md
npm install
npm run dev
```

## Coût et pièges
Node (ou Bun) pour le CLI et le développement local. Aucune licence détectée par GitHub, alors que le README annonce du CC BY-SA 4.0 pour le contenu : vérifier avant réutilisation du code.

## Ce que ce n'est pas
Pas une encyclopédie neutre : le README parle d'exposition littéraire curatée avec un parti pris éditorial (terminologie imposée). Une partie du texte est générée ou traduite par IA.

## Alternatives
Aucune alternative nommée dans le README, hors Wikipédia écartée comme modèle.

## Pour toi
À ignorer : contenu culturel régional, sans usage direct en data ou MLOps ; l'architecture MCP ne justifie pas à elle seule de suivre le dépôt.

