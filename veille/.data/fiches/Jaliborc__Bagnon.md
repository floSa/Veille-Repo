---
schema: 1
depot: Jaliborc/Bagnon
source_readme_sha: 4154b6117b12447d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# Jaliborc/Bagnon

> **Addon World of Warcraft qui réunit tous les sacs dans une seule fenêtre.**

## Le problème
Les sacs d'origine sont dispersés.
Retrouver un objet entre personnages est pénible.

## Ce que ça fait vraiment
Fenêtre unique pour inventaire, banque, chambre du Vide et banque de guilde.
Recherche, tri, mise en évidence et comptage dans les infobulles.
Apparence et comportement configurables, avec une API pour les plugins.

## Comment c'est branché
```mermaid
flowchart TD
  TOC["Bagnon.toc"] --> XML["main.xml"]
  XML --> FR["frame.lua"]
  FR --> TITLE["title.lua"]
  FR --> SEARCH["searchBar.lua"]
  DEF["defaults.lua"] --> CFG["config.lua"]
  CFG --> FR
  SK["skins.lua"] --> FR
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut le jeu. Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas un outil hors du jeu.
Le code ne peut pas être réutilisé librement faute de licence.

## Alternatives
Bagnonium : cité pour une apparence proche de l'interface d'origine.

## Pour toi
À ignorer : addon de jeu.

