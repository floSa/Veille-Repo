---
schema: 1
depot: koajs/koa
source_readme_sha: eb5dd75dff8344c2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# koajs/koa

> **Framework HTTP minimal** pour Node.js, fondé sur une pile de middlewares.

## Le problème
Enchaîner traitements avant et après une requête HTTP devient confus avec des rappels imbriqués.

## Ce que ça fait vraiment
Des middlewares async s'exécutent en descente puis remontent pour ajuster la réponse.
Un objet `ctx` réunit requête et réponse.
Noyau d'environ 570 lignes, sans middleware fourni.

## Comment c'est branché
```mermaid
flowchart TD
  H["serveur HTTP Node.js"] --> A["application.js"]
  A --> C["context.js"]
  C --> Q["request.js"]
  C --> R["response.js"]
  A --> M["middlewares"]
  M --> C
```

## Essayer
```bash
npm install koa
npm test
```

## Coût et pièges
Node 18 ou plus. Routage, analyse du corps et autres fonctions sont à ajouter par des middlewares tiers.

## Ce que ce n'est pas
Pas un framework complet. L'ancienne signature de middleware a été retirée en v3.

## Alternatives
Express : mentionné via un guide de Koa destiné à ses utilisateurs.

## Pour toi
Ignorer : pour exposer un modèle, un framework Python reste plus direct.

