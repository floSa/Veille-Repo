---
schema: 1
depot: gedoor/legado
source_readme_sha: 74b621c3f3724f7d
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# gedoor/legado

> **Un ancien lecteur de romans Android, dont le contenu a été retiré pour contrefaçon.**

## Le problème
Non documenté : le README actuel ne décrit plus l'outil.

## Ce que ça fait vraiment
Le README est un avis indiquant que le projet impliquait des actes de contrefaçon, que son contenu a été supprimé et qu'il faut cesser ces activités.
L'analyse d'architecture décrit un lecteur Android avec moteur de règles et interface web, non confirmé par le README.

## Comment c'est branché
```mermaid
flowchart TD
  UI["Presentation Layer"] --> BIZ["Business Logic"]
  BIZ --> DATA["Data Layer"]
  BIZ --> BOOK["modules/book"]
  BIZ --> RH["modules/rhino"]
  BIZ --> WEB["modules/web"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Risque juridique : le mainteneur dit avoir assumé une responsabilité légale.
Aucune licence n'est déclarée.

## Ce que ce n'est pas
Ce n'est plus un projet à installer ni à reprendre.
Le schéma peut ne pas refléter l'état actuel du dépôt.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : projet retiré pour raisons légales et sans rapport avec la data.

