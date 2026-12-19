---
schema: 1
depot: ManageIQ/manageiq-ui-classic
source_readme_sha: ab5dcc3ef44636da
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# ManageIQ/manageiq-ui-classic

> Interface web classique de ManageIQ, séparée du dépôt principal, pour contributeurs du projet.

## Le problème
L'interface était mêlée au dépôt principal `manageiq`, ce qui compliquait le développement.

## Ce que ça fait vraiment
L'interface utilisateur de ManageIQ, extraite de son dépôt principal. Le README indique seulement comment la développer : cloner côte à côte `manageiq` et `manageiq-ui-classic`, puis ouvrir des PR sur l'un ou l'autre. Le reste n'est pas documenté ici.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  A["manageiq"] --> B["manageiq-ui-classic"]
  C["Développeur"] --> A
  C --> B
```

## Essayer
```bash
git clone git@github.com:ManageIQ/manageiq-ui-classic.git
```

## Coût et pièges
Gratuit, Apache-2.0. Inutilisable seul : il faut le dépôt `manageiq` à côté. 229 issues ouvertes.

## Ce que ce n'est pas
Pas une application autonome ni un outil installable : c'est une partie d'un projet de gestion de cloud.

## Alternatives
Aucune alternative nommée.

## Pour toi
Ignorer : simple composant d'interface, le README ne donne pas assez pour juger, et il n'a de sens qu'avec ManageIQ.

