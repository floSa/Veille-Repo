---
schema: 1
depot: termux/termux-x11
source_readme_sha: a5ed7ee102793285
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# termux/termux-x11

> **Serveur X** pour Android, compagnon de Termux, qui affiche des applications Linux graphiques.

## Le problème
Termux donne un terminal Linux sur Android, mais sans affichage graphique. Les applications de bureau ne peuvent pas s'y lancer.

## Ce que ça fait vraiment
Associe une application Android et un paquet Termux, les deux à installer.
La commande `termux-x11` démarre le serveur, puis un bureau comme XFCE s'affiche dans l'application.
Gère le toucher, le clavier, des touches supplémentaires et plusieurs écrans en fenêtres distinctes.
Fonctionne aussi avec proot ou chroot.

## Comment c'est branché
```mermaid
flowchart TD
  SH["Shell Termux"] --> CMD["CmdEntryPoint.java"]
  CMD --> APP["LorieApp.java"]
  APP --> ACT["MainActivity.java"]
  ACT --> VIEW["LorieView.java"]
  ACT --> TOUCH["TouchInputHandler.java"]
  NAT["cmdentrypoint.cpp"] --> REN["renderer.cpp"]
  REN --> OUT["InitOutput.c"]
```

## Essayer
```bash
pkg i x11-repo && pkg i termux-x11-nightly
pkg i xfce
termux-x11 :1 -xstartup "xfce4-session"
```

## Coût et pièges
Android 8 ou plus récent. L'APK vient des versions nightly du dépôt. Android ralentit les applications hors écran, ce que corrige la variante sharedUid, réservée à Termux installé depuis GitHub. Certains appareils exigent `-legacy-drawing` ou `-force-bgra`.

## Ce que ce n'est pas
Ce n'est pas un bureau Linux complet ni une machine virtuelle. Sans environnement de bureau installé, il n'y a rien à afficher.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un travail data ou IA : utile seulement pour bricoler un Linux graphique sur téléphone, loin de tout usage d'entraînement ou de production.

