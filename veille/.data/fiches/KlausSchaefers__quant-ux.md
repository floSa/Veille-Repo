---
schema: 1
depot: KlausSchaefers/quant-ux
source_readme_sha: 33a59bb765feff6c
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# KlausSchaefers/quant-ux

> **Outil de prototypage** et de tests d'utilisabilité auto-hébergeable, pour concepteurs d'interfaces.

## Le problème
Dessiner une maquette ne dit pas si les utilisateurs savent s'en servir.

## Ce que ça fait vraiment
Édite des maquettes sur un canevas, les fait tester et produit des données d'usage.
Ce dépôt contient le front Vue et un petit serveur qui relaie vers le backend Java `qux-java`.
Des fonctions IA optionnelles utilisent un jeton OpenAI.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.js"] --> R["src/router.js"]
  R --> C["src/canvas"]
  C --> CO["src/core"]
  C --> TH["src/themes"]
  DC["docker-compose.yml"] --> SRV["server/start.js"]
  SRV --> BE["backend qux-java"]
```

## Essayer
```bash
npm install
npm run serve
docker compose up
```

## Coût et pièges
MongoDB, serveur SMTP et backend Java nécessaires en plus du front. Changer le secret JWT.
`QUX_AI_TOKEN` est partagé entre tous les utilisateurs et peut coûter cher : plafonner le budget.

## Ce que ce n'est pas
Ce dépôt seul n'est pas un service complet : sans backend, rien n'est enregistré.
La licence est GPL-3.0.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller pour tester l'ergonomie d'une application data avant de la coder.

