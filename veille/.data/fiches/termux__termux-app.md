---
schema: 1
depot: termux/termux-app
source_readme_sha: 3a72268adae0835c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# termux/termux-app

> **Un terminal Android avec environnement Linux, pour développer et administrer depuis un téléphone.**

## Le problème
Android n'offre pas de shell Linux avec gestionnaire de paquets.
Sans lui, pas de scripts ni d'outils en ligne de commande sur le téléphone.

## Ce que ça fait vraiment
L'application ouvre des sessions shell dans un pseudo-terminal et affiche leur sortie.
Les paquets s'installent avec `apt` ou `pkg` et sont maintenus dans le dépôt termux/termux-packages.
Des applications compagnes ajoutent API Android, démarrage automatique, widgets ou Tasker.

## Comment c'est branché
```mermaid
flowchart TD
  ACT["TermuxActivity.java"] --> SVC["TermuxService.java"]
  SVC --> SM["TermuxShellManager.java"]
  SM --> SESS["TermuxSession.java"]
  SESS --> PTY["TerminalSession.java"]
  PTY --> EMU["TerminalEmulator.java"]
  ACT --> VIEW["TerminalView.java"]
```

## Essayer
Aucune commande d'installation documentée : on installe un APK depuis F-Droid ou les releases GitHub.
```bash
logcat -d > logcat.txt
```

## Coût et pièges
Android 12 et plus peut tuer les processus au-delà de 32 ou trop gourmands en CPU.
Il ne faut pas mélanger les sources d'installation (signatures différentes), et les builds GitHub sont signés avec une clé de test publique.

## Ce que ce n'est pas
Ce dépôt ne contient que l'application, pas les paquets installables.
La version Google Play est une branche expérimentale, issue d'un dépôt séparé, avec des fonctions manquantes.
Le projet cherche des mainteneurs pour l'application.

## Alternatives
Aucune alternative équivalente nommée dans le README.

## Pour toi
À ignorer pour le métier data ou MLOps : utile pour dépanner en SSH depuis un téléphone, sans rapport avec l'entraînement ou le déploiement de modèles.

