---
schema: 1
depot: grassmunk/Chicago95
source_readme_sha: 9ed084aca2c0a537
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

# grassmunk/Chicago95

> **Thème Windows 95** complet pour le bureau XFCE sous Linux.

## Le problème
Les thèmes rétro existants étaient incohérents d'une boîte à outils graphique à l'autre.
Celui-ci vise une apparence homogène.

## Ce que ça fait vraiment
Fournit thèmes GTK2, 3 et 4, icônes, curseurs, polices, sons et thème de démarrage Plymouth.
Un installeur copie les éléments dans le système.
L'outil Chicago95 Plus! installe des thèmes Windows 95, 98, ME et XP.
Thème pour oh-my-zsh et icônes LibreOffice partielles.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> INS["installer.py"]
  INS --> THM["Theme/Chicago95"]
  INS --> ICO["Icons"]
  INS --> CUR["Cursors"]
  INS --> SND["sounds/Chicago95"]
  PLUS["ChicagoPlus.py"] --> THM
```

## Essayer
Aucune commande dans le README : voir INSTALL.md, avec installeur automatique.

## Coût et pièges
Gratuit ; requiert Xfce 4.12 à 4.16, GTK 3.22 ou 3.24 et un compositeur.
Aucune licence déclarée au niveau du dépôt.

## Ce que ce n'est pas
Pas pour GNOME ou KDE, hormis des éléments de connexion.
Le support HiDPI est partiel.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : habillage de poste nostalgique, sans effet sur ton travail.

