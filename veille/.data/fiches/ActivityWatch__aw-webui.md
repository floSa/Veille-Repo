---
schema: 1
depot: ActivityWatch/aw-webui
source_readme_sha: 659754c8b68e186e
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# ActivityWatch/aw-webui

> **Interface web Vue** d'ActivityWatch, qui montre le temps passé par application et site.

## Le problème
Les événements bruts d'activité ne se lisent pas.
Il faut des requêtes, des catégories et des graphiques.

## Ce que ça fait vraiment
Construit des requêtes, interroge `aw-server` et affiche les résultats en visualisations.
Permet de catégoriser par règles regex, avec des jeux de catégories préchargeables.
Empaqueté par Vite, couvert par des tests unitaires et de bout en bout.

## Comment c'est branché
```mermaid
flowchart TD
  idx["index.html"] --> main["src/main.ts"]
  main --> views["src/views"]
  views --> comp["src/components"]
  views --> viz["src/visualizations"]
  views --> q["src/queries.ts"]
  q --> util["src/util"]
```

## Essayer
```bash
aw-server --testing
npm install
npm run serve
```

## Coût et pièges
Nécessite un serveur ActivityWatch et une configuration CORS en développement.
Les regex des catégories doivent être compatibles JavaScript et Python.

## Ce que ce n'est pas
Pas le collecteur : les watchers et le serveur sont ailleurs.
Une version de développement peut être incompatible avec un vieux serveur.

## Alternatives
Aucune citée dans le README.

## Pour toi
Surveiller : ActivityWatch donne des données locales de temps passé, exploitables pour de l'analyse personnelle.

