---
schema: 1
depot: perma-id/w3id.org
source_readme_sha: 064afc0460ab3432
ecrite_le: 2026-12-22
nature: service
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: surveiller
---

# perma-id/w3id.org

> **Redirections permanentes d'identifiants web, utiles aux données liées et ontologies.**

## Le problème
Les URL d'ontologies et de vocabulaires cassent quand l'hébergement change.

## Ce que ça fait vraiment
Chaque dossier sous `ids/` contient un `.htaccess` qui redirige `w3id.org/nom/` vers la cible actuelle. Ajout par pull request avec contrôle automatique. Un consortium assure l'exploitation.

## Comment c'est branché
```mermaid
flowchart TD
  CK["tools/check"] --> IDS["ids/"]
  SV["tools/server"] --> IDS
  GD["docs/guides"] --> IDS
  RU["docs/rules"] --> CK
  AG["AGENTS.md"] --> CK
  CF["docs/.vitepress/config.js"] --> NW["docs/news"]
```

## Essayer
```bash
(cd tools/check && npm ci)
node tools/check/bin/w3id-check.js ids/my-project
```

## Coût et pièges
Gratuit, compte GitHub requis. Une erreur de syntaxe `.htaccess` renvoie 500 sur tout le dossier. Le contact publié comprend nom et courriel.

## Ce que ce n'est pas
N'héberge pas de fichiers, seulement des redirections. Géré par un groupe communautaire du W3C, sans soutien officiel du W3C.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu publies des vocabulaires ou des jeux de données à identifiants durables ; sinon sans usage.

