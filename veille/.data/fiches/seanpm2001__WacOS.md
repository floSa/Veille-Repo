---
schema: 1
depot: seanpm2001/WacOS
source_readme_sha: c90f5c75e7b5a183
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# seanpm2001/WacOS

> **Projet de distribution Linux** imitant les systèmes Apple, encore au stade de concept.

## Le problème
Obtenir l'ergonomie de macOS demande du matériel Apple.
Le projet veut l'approcher sur d'autres machines.

## Ce que ça fait vraiment
D'après le README, aucune version alpha ni finale n'existe et aucune architecture n'est prise en charge.
L'arborescence juxtapose des dossiers par variante et des copies de langages tiers.
Plusieurs sous-projets sont annoncés comme non fonctionnels.

## Comment c'est branché
```mermaid
flowchart TD
  bas["Basys/"] --> osx["WacOS_X/"]
  bas --> tv["WacTVOS/"]
  prog["Programs/"] --> osx
  py["Python/CPython/"] --> prog
  man["ManPages/"] --> osx
```
Liens logiques seulement, non vérifiés comme dépendances.

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, mais rien à installer qui fonctionne. Traductions automatiques et liens partiellement obsolètes.
Dernier push en 2025.

## Ce que ce n'est pas
Pas un système d'exploitation utilisable.
Pas un portage officiel d'Apple.

## Alternatives
Aucune présentée comme telle dans le README.

## Pour toi
Ignorer : concept non fonctionnel, rien à tester ni à réutiliser.

