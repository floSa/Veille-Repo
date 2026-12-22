---
schema: 1
depot: orailnoor/DroidDesk
source_readme_sha: 122c94ffc929bfd7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# orailnoor/DroidDesk

> **Bureau Linux complet sur Android**, via Termux, pour transformer un téléphone en PC.

## Le problème
Sans lui, un téléphone n'offre qu'un terminal ou un environnement limité pour les applications de bureau.

## Ce que ça fait vraiment
Un script installe XFCE4, LXQt, MATE ou KDE dans Termux, avec un conteneur Proot pour les paquets absents.
Une application Flutter automatise l'ensemble avec un serveur X11 embarqué (chroot si le téléphone est rooté).
Un script pour Raspberry Pi Zero 2W affiche le bureau sur un moniteur.

## Comment c'est branché
```mermaid
flowchart TD
  MD["app/lib/main.dart"] --> AND["app/android (X11)"]
  FD["fetch_deps.sh"] --> AND
  AND --> TL["termux-linux-setup.sh"]
  TL --> DESK["Bureau Linux"]
  PI["pi-launch_phone.sh"] --> DESK
```

## Essayer
```bash
curl -sL https://raw.githubusercontent.com/orailnoor/DroidDesk/main/termux-linux-setup.sh -o setup.sh
bash setup.sh
bash ~/start-x11.sh
```

## Coût et pièges
Android ARM64, Termux et Termux-X11 depuis F-Droid. Android peut tuer les processus : désactiver la restriction dans les options développeur.
L'accélération graphique n'est bonne que sur GPU Adreno.

## Ce que ce n'est pas
Pas un poste de travail performant : Blender est décrit comme lent.
L'inférence locale annoncée dépasse à peine 5 jetons par seconde.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Curiosité de bricolage : trop limité pour entraîner ou servir des modèles.

