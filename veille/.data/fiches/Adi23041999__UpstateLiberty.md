---
schema: 1
depot: Adi23041999/UpstateLiberty
source_readme_sha: 5ae60c999adda260
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# Adi23041999/UpstateLiberty

> **Mod de carte ajoutant une grande région à GTA III, pour les joueurs PC.**

## Le problème
La carte d'origine est limitée.
Ajouter une région demande aussi de relever les limites du moteur.

## Ce que ça fait vraiment
Ajoute Upstate avec cartes, textures et scripts, chargés par des plugins ASI et CLEO.
Les sources de création sont dans `_dev`.
Un mode libre avec téléportation est documenté.

## Comment c'est branché
```mermaid
flowchart TD
  MAX["_dev/3dsmax"] --> MAPS["data/maps"]
  SRC["_dev/script"] --> SCM["data/main.scm"]
  TEX["_dev/texturesource"] --> TXD["models/txd.img"]
  ASI["III.Upstate.asi"] --> DAT["data/gta3.dat"]
  DAT --> MAPS
  LIM["LimitAdjuster.ini"] --> ASI
```

## Essayer
Aucune commande shell : installer Ultimate ASI Loader puis copier les fichiers dans le jeu, ou utiliser modloader.

## Coût et pièges
Il faut GTA III, exécutable 1.0 uniquement. Les sauvegardes ne sont pas compatibles.

## Ce que ce n'est pas
Ce n'est pas un jeu autonome.
D'anciennes versions de SilentPatch ou gtadebug provoquent des plantages.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : mod de jeu, sans lien avec ton domaine.

