---
schema: 1
depot: h3nock/remux
source_readme_sha: 390849a6b776e65d
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# h3nock/remux

> **Client iOS natif pour piloter des sessions tmux distantes, pensé pour le mobile.**

## Le problème
Suivre depuis un téléphone un travail lancé sur un serveur via tmux est pénible.
Voir un fichier ou un serveur de développement distant l'est encore plus.

## Ce que ça fait vraiment
Connexion SSH directe, sans relais ni compte, avec clés gardées dans le trousseau iOS.
Gère sessions, fenêtres et panneaux tmux, palette de commandes (dont Claude Code et Codex) et dictée locale.
Prévisualise fichiers et URL localhost distantes, et envoie photos et fichiers.

## Comment c'est branché
```mermaid
flowchart TD
  YML["project.yml"] --> PROJ["Remux.xcodeproj"]
  PROJ --> SRC["RemuxApp/Sources"]
  GK["fetch_ghosttykit.sh"] --> SRC
  KEY["install_authorized_key.sh"] --> SRC
  T1["RemuxAppTests"] --> SRC
  T2["RemuxAppUITests"] --> SRC
```

## Essayer
Bêta publique sur TestFlight. Depuis les sources :
```bash
scripts/fetch_ghosttykit.sh
xcodegen generate
```

## Coût et pièges
Il faut un serveur joignable en SSH avec tmux.
Compiler demande un Mac, Xcode avec le SDK iOS 18 et XcodeGen.

## Ce que ce n'est pas
Pas un terminal Android ni un service hébergé.
C'est une bêta récente, d'un seul auteur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu as un iPhone : utile pour suivre un entraînement ou un agent sous tmux, mais encore en bêta.

