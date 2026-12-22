---
schema: 1
depot: MuFengDR/AstrBot-Bubble-Android-App
source_readme_sha: 673b2e11bf5545a3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [clé d'API, compte à créer]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# MuFengDR/AstrBot-Bubble-Android-App

> **Application Android** qui transforme un compte QQ en robot conversationnel piloté par un LLM.

## Le problème
Héberger un robot QQ demande normalement un serveur et la ligne de commande.

## Ce que ça fait vraiment
Installe par étapes, dans un Ubuntu embarqué, les composants NapCat et AstrBot.
Connecte plusieurs comptes QQ et Telegram, avec une console WebView.
Branche des fournisseurs de modèles (OpenAI, Ollama, DeepSeek) et des plugins.
L'exécuteur de code n'est pas disponible.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> U["lib/ui"]
  U --> C["lib/core"]
  C --> P["flutter_pty"]
  U --> X["xterm.dart"]
  M --> A["android/app"]
```

## Essayer
Aucune commande documentée : installer l'APK depuis les Releases, installer les composants, scanner le QR et saisir une clé d'API.

## Coût et pièges
Clé de modèle à ta charge. Identifiants par défaut `astrbot` à changer tout de suite.
L'installation de NapCat échoue facilement sur réseau lent. Un compte QQ automatisé risque une sanction (non traité).

## Ce que ce n'est pas
Pas un assistant de discussion local ni un modèle embarqué.
Documentation en chinois, en partie générée par IA d'après le README.

## Alternatives
- AstrBot-Android-App : la version d'origine dont celle-ci est dérivée.
- AstrBot : le framework seul, pour un déploiement Docker sur serveur.

## Pour toi
Ignorer : ciblé sur QQ ; si le robot multiplateforme t'intéresse, regarde AstrBot directement.

