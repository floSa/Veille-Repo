---
schema: 1
depot: tv-logo/tv-logos
source_readme_sha: 9e9caf532919925d
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# tv-logo/tv-logos

> **Logos de chaînes de télévision par pays, pour fonds sombres, au format PNG.**

## Le problème
Les guides de programmes et lecteurs IPTV ont besoin de logos homogènes et lisibles.
Les rassembler chaîne par chaîne est long.

## Ce que ça fait vraiment
Logos PNG de 512 px de large classés par pays et thèmes dans `countries` et `misc`.
Nommage régulier en minuscules avec code pays.
Un script PHP génère une mosaïque par dossier.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> FR["countries/france"]
  RD --> US["countries/united-states"]
  RD --> MISC["misc/vod"]
  GEN["generate-all-logos-mosaics.php"] --> MO["mosaïques markdown"]
  FR --> MO
```

## Essayer
Aucune commande : copier l'URL brute d'un logo, par exemple `discovery-channel-us.png`.

## Coût et pièges
Gratuit pour usage personnel selon l'auteur, revente interdite.
Les logos sont des marques ; le README évoque des licences CC BY-SA et BY-NC-SA, et aucune licence n'est déclarée.

## Ce que ce n'est pas
Pas un jeu de données librement réutilisable en commercial.
Les liens directs ne sont pas garantis.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : les droits sont trop flous pour entraîner ou publier quoi que ce soit avec ces images.

