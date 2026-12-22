---
schema: 1
depot: mixmark-io/turndown
source_readme_sha: b89ca1bb16bcb4d4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# mixmark-io/turndown

> **Convertisseur de HTML en Markdown** en JavaScript, extensible par règles.

## Le problème
Le HTML brut est verbeux et pénible à stocker, relire ou donner à un modèle de langage.

## Ce que ça fait vraiment
Prend une chaîne HTML ou un nœud DOM et rend du Markdown, sous Node ou dans le navigateur.
Des règles `filter` et `replacement` adaptent la conversion, avec `keep` et `remove`.
Des plugins ajoutent des formats, par exemple tableaux et texte barré.
Les caractères Markdown du texte sont échappés par expressions régulières.

## Comment c'est branché
```mermaid
flowchart TD
  td["src/turndown.js"] --> hp["src/html-parser.js"]
  hp --> root["src/root-node.js"]
  root --> ws["src/collapse-whitespace.js"]
  td --> rules["src/rules.js"]
  rules --> cm["src/commonmark-rules.js"]
  rc["config/rollup.config.mjs"] --> td
```

## Essayer
```bash
npm install turndown
npm run build
```

## Coût et pièges
Gratuit, MIT. Les tableaux demandent le plugin `turndown-plugin-gfm`.
L'échappement peut être agressif ; il se remplace en surchargeant `TurndownService.prototype.escape`.

## Ce que ce n'est pas
Pas un extracteur de contenu : menus et publicités sont convertis comme le reste si on ne les retire pas.
Pas un scraper : il ne télécharge ni n'exécute les pages.

## Alternatives
Aucune citée dans le README.

## Pour toi
Utile dans une chaîne d'ingestion RAG en JavaScript pour alléger le HTML avant découpage ; en Python, ce n'est pas le bon écosystème.

