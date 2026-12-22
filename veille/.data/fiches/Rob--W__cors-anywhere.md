---
schema: 1
depot: Rob--W/cors-anywhere
source_readme_sha: 25b42575ac0e67be
ecrite_le: 2026-12-22
nature: service
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# Rob--W/cors-anywhere

> **Proxy Node** qui ajoute les en-têtes CORS aux requêtes d'un navigateur.

## Le problème
Le navigateur bloque les appels vers une API tierce qui n'envoie pas d'en-têtes CORS.

## Ce que ça fait vraiment
L'URL cible est placée dans le chemin ; le proxy la valide, relaie et ajoute les en-têtes.
Listes d'origines autorisées ou bloquées, limitation de débit, en-têtes requis.
Les identifiants utilisateur sont interdits.

## Comment c'est branché
```mermaid
flowchart TD
  CL["Navigateur"] --> SRV["server.js"]
  SRV --> COR["lib/cors-anywhere.js"]
  COR --> RL["lib/rate-limit.js"]
  COR --> TLD["regexp-top-level-domain.js"]
  COR --> CIB["API cible"]
```

## Essayer
```bash
export PORT=8080
export CORSANYWHERE_WHITELIST=https://example.com,http://example.com
node server.js
```

## Coût et pièges
Hébergement à ta charge. Sans liste d'origines, c'est un proxy ouvert exploitable par n'importe qui.
Le serveur de démonstration exige une inscription.

## Ce que ce n'est pas
Pas une solution de production clé en main ; corriger le CORS côté API reste préférable.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : au plus un dépannage de prototype, et le dépôt n'a pas bougé depuis 2024.

