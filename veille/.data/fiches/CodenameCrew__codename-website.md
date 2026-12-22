---
schema: 1
depot: CodenameCrew/codename-website
source_readme_sha: d8efa3fdc3efa1fd
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node, version de Python]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# CodenameCrew/codename-website

> **Site, wiki et documentation d'API** du moteur de mods Codename Engine, pour ses contributeurs.

## Le problème
Un moteur de mods a besoin d'un wiki, d'une référence d'API et d'outils accessibles aux moddeurs.
Sans dépôt dédié, ces contenus restent éparpillés et difficiles à corriger.

## Ce que ça fait vraiment
Assemble avec build.js des pages, un wiki Markdown (wiki/wiki.json), des mods mis en avant et des outils.
api-generator produit la documentation de l'API Haxe, filtrée par filter.py.
Le résultat compilé arrive dans le dossier export, servi localement sur le port 4030.

## Comment c'est branché
```mermaid
flowchart TD
  WIKI["wiki et wiki.json"] --> PAGES["src/pages"]
  FEAT["featured-mods"] --> PAGES
  BJS["src/build.js"] --> PAGES
  TOOLS["tools"] --> BJS
  GEN["api-generator/src/Main.hx"] --> FLT["api-generator/api/filter.py"]
  FLT --> BJS
```

## Essayer
```bash
npm install
npm run build
./webserver.sh
```

## Coût et pièges
Node.js requis ; Python et lxml seulement pour régénérer la documentation d'API.
La mise à jour de l'API dépend d'un script .bat du dépôt principal.

## Ce que ce n'est pas
Ce n'est pas le moteur Codename Engine lui-même.
Ce n'est pas un générateur de site réutilisable, et aucune licence n'est déclarée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : c'est le site d'un moteur de jeu, sans lien avec la data ou l'IA.

