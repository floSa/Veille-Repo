---
schema: 1
depot: alacritty/alacritty
source_readme_sha: 0dd7c6ea42dc74f2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# alacritty/alacritty

> **Un émulateur de terminal OpenGL, rapide et configurable, pour utilisateurs du clavier.**

## Le problème
Un terminal lent gêne dès que les sorties défilent en masse, comme les logs d'un entraînement.
Les terminaux chargés en fonctions dupliquent aussi ce que font tmux ou le gestionnaire de fenêtres.

## Ce que ça fait vraiment
Il lance un shell dans un pseudo-terminal, tient la grille et l'historique, puis dessine le tout sur le GPU.
Il gère recherche, sélection, presse-papiers et, sous Unix, un canal IPC.
La configuration passe par un fichier TOML surveillé par le programme, qui n'est pas créé automatiquement.
BSD, Linux, macOS et Windows sont pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["cli.rs"] --> MAIN["main.rs"]
  MAIN --> EV["event.rs"]
  EV --> WIN["window_context.rs"]
  WIN --> PTY["event_loop.rs"]
  PTY --> TERM["term/mod.rs"]
  WIN --> DISP["display/mod.rs"]
  DISP --> REN["renderer/mod.rs"]
```

## Essayer
Aucune commande d'installation n'est donnée dans le README : il renvoie vers les gestionnaires de paquets, les binaires des releases GitHub et un guide d'installation séparé.

## Coût et pièges
Gratuit. OpenGL ES 2.0 au minimum, et Windows 10 version 1809 ou plus sur Windows.
Le projet se déclare en version bêta, avec des fonctions manquantes et des bogues.

## Ce que ce n'est pas
Pas d'onglets ni de découpage en panneaux : le README les laisse à tmux ou au gestionnaire de fenêtres.
Pas d'éditeur graphique de configuration. Le classement en vitesse dépend de votre usage.

## Alternatives
- tmux/tmux : complément cité pour les onglets et les panneaux, pas un remplaçant.

## Pour toi
À surveiller : un bon terminal pour qui travaille déjà avec tmux, mais il ne change rien au travail data ou MLOps lui-même.

