---
schema: 1
depot: evildmp/diataxis-documentation-framework
source_readme_sha: 1210717a471b8f6a
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: adopter
---

# evildmp/diataxis-documentation-framework

> **Une méthode pour organiser une documentation selon les besoins de ses lecteurs.**

## Le problème
Les documentations mélangent apprentissage, recette, référence et explication.
Le lecteur ne trouve pas ce qu'il cherche.

## Ce que ça fait vraiment
Décrit quatre formes : tutoriel, guide pratique, référence, explication.
Traite contenu, architecture et forme à partir des besoins des utilisateurs.
Le dépôt est le site diataxis.fr, construit avec Sphinx et publié sur Read the Docs.
Des traductions sont synchronisées par Transifex.

## Comment c'est branché
```mermaid
flowchart TD
  I["source/index.rst"] --> T["source/tutorials.rst"]
  I --> H["source/how-to-guides.rst"]
  I --> R["source/reference.rst"]
  I --> E["source/explanation.rst"]
  C["source/conf.py"] --> P[".readthedocs.yaml"]
  I --> C
  X["translation/fr"] --> C
```

## Essayer
Aucune commande documentée. La lecture se fait sur https://diataxis.fr.

## Coût et pièges
Gratuit. Contenu sous CC-BY-SA 4.0 : partage à l'identique si tu le réutilises.

## Ce que ce n'est pas
Ce n'est pas un générateur de documentation ni un outil à installer.
La méthode ne rédige rien à ta place.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter pour documenter tes pipelines et modèles, car la grille en quatre formes s'applique sans installation.

