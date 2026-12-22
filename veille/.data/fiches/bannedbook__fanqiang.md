---
schema: 1
depot: bannedbook/fanqiang
source_readme_sha: 86e77c1810f481b0
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# bannedbook/fanqiang

> **Des tutoriels en chinois pour contourner la censure d'Internet, classés par plateforme.**

## Le problème
Dans les pays censurés, trouver une méthode à jour pour chaque appareil est difficile.
Les guides dispersés deviennent vite obsolètes.

## Ce que ça fait vraiment
Le README sert d'index vers des guides Windows, macOS, iOS, Android, routeur et consoles.
Il renvoie aussi vers des paquets prêts à l'emploi intégrant des serveurs gratuits, et vers une application Android d'actualités.
Des guides couvrent le montage de son propre serveur.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> G["guides par plateforme"]
  R --> A["fqnews2/app"]
  A --> L["fqnews2/libcore"]
  R --> S["v2ss/server-cfg"]
  R --> B["ChromeGo et EdgeGo"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Les paquets à serveurs gratuits sont des binaires tiers : risque réel pour la confidentialité et la sécurité.
Le contournement peut être illégal selon le pays. Le README demande de ne pas faire d'usage commercial.

## Ce que ce n'est pas
Pas un logiciel audité ni un service garanti : les résultats varient selon le réseau.
Aucune licence n'est déclarée.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : sujet hors data et MLOps, et exécuter des binaires à serveurs inconnus sur une machine de travail n'est pas raisonnable.

