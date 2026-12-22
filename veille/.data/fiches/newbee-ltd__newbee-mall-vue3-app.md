---
schema: 1
depot: newbee-ltd/newbee-mall-vue3-app
source_readme_sha: 64723e14957bd0ed
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# newbee-ltd/newbee-mall-vue3-app

> **Boutique mobile en Vue 3**, projet d'apprentissage du développement web avec API séparée.

## Le problème
Les tutoriels front montrent rarement un parcours d'achat complet relié à un vrai back-end.

## Ce que ça fait vraiment
Interface de commerce : accueil, catégories, recherche, panier, commandes et adresses.
Vue 3, Vue-Router, Pinia et Vant.
Les pages appellent les modules de `src/service` vers l'API.
Accompagne une série de cours en chinois.

## Comment c'est branché
```mermaid
flowchart TD
  HTML["index.html"] --> MAIN["src/main.js"]
  MAIN --> APP["App.vue"]
  MAIN --> ROUTER["src/router"]
  ROUTER --> VIEWS["src/views"]
  VIEWS --> COMP["src/components"]
  VIEWS --> SERV["src/service"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie à une démo en ligne et aux cours.

## Coût et pièges
Gratuit (GPL-3.0). L'API newbee-mall-api est à déployer à part. Dernier push en mai 2023.

## Ce que ce n'est pas
Ce dépôt ne contient ni back-end ni interface d'administration.
Ce n'est pas une boutique prête pour la production.

## Alternatives
- newbee-mall-vue-app : la version Vue 2.
- newbee-mall : version monolithique Spring Boot.

## Pour toi
Ignorer : exercice de front e-commerce ancien, sans lien avec la data ou l'IA.

