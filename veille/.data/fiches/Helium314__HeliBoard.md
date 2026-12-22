---
schema: 1
depot: Helium314/HeliBoard
source_readme_sha: 7ec7961983db6161
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Helium314/HeliBoard

> **Clavier Android libre et hors ligne**, personnalisable, pour qui veut préserver sa vie privée.

## Le problème
Les claviers propriétaires demandent l'accès réseau et voient tout ce qui est tapé.

## Ce que ça fait vraiment
Fonctionne sans permission internet, basé sur AOSP et OpenBoard.
Dictionnaires, saisie multilingue, thèmes et dispositions personnalisables.
Historique du presse-papiers, mode une main, clavier scindé.
Sauvegarde et restauration des réglages.

## Comment c'est branché
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> APP["app/build.gradle.kts"]
  APP --> SRC["app/src"]
  EMO["tools/make-emoji-keys"] --> SRC
  DIA["tools/diacritics.py"] --> SRC
  REL["tools/release.py"] --> APP
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit (GPL-3.0). La saisie glissée exige une bibliothèque propriétaire à ajouter soi-même.

## Ce que ce n'est pas
Ce n'est pas un clavier à IA ni à synchronisation cloud.
Les tickets rédigés par LLM sont refusés.

## Alternatives
- OpenBoard : le projet dont il dérive.
- FlorisBoard : autre clavier cité.

## Pour toi
Ignorer pour le métier : bon choix personnel de confidentialité, sans apport data.

