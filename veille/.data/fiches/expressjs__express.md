---
schema: 1
depot: expressjs/express
source_readme_sha: 3cf5f3e224dbb9b5
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# expressjs/express

> Framework web minimaliste pour Node.js, pour écrire des API HTTP et sites sans cadre imposé.

## Le problème
Écrire un serveur HTTP Node à la main oblige à refaire routage, parsing et gestion des réponses.

## Ce que ça fait vraiment
Routage, aides pour requêtes et réponses, négociation de contenu, en-têtes de cache, fichiers statiques, rendu de vues avec plus de 14 moteurs de gabarits. Pas d'ORM ni de moteur imposé. Nécessite Node.js 18 ou plus.

## Comment c'est branché
```mermaid
flowchart TD
  CL["Client HTTP"] --> S["Serveur HTTP Node"]
  S --> A["Application : application.js"]
  A --> RT["Routeur"]
  RT --> HD["Handlers applicatifs"]
  A --> RQ["request.js / response.js"]
  RQ --> V["view.js : rendu de vues"]
```

## Essayer
```bash
npm install express
npm install -g express-generator@4
express /tmp/foo && cd /tmp/foo
npm install
npm start
```

## Coût et pièges
Gratuit. Le routeur, le service de fichiers statiques et le gestionnaire d'erreurs final sont des dépendances externes. Le générateur `express-generator@4` est un paquet à part.

## Ce que ce n'est pas
Pas un framework structuré : rien sur la validation, l'authentification ou l'architecture. Ce n'est pas non plus un outil data/IA.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : référence du web Node, mais utile seulement si tu écris un petit service JavaScript pour exposer un modèle.

