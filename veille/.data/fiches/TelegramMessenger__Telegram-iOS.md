---
schema: 1
depot: TelegramMessenger/Telegram-iOS
source_readme_sha: a4fbb531084525f0
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [clé d'API, compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# TelegramMessenger/Telegram-iOS

> **Code source** du client iOS de Telegram, avec son guide de compilation.

## Le problème
Créer un client Telegram ou vérifier celui distribué suppose d'avoir son code.

## Ce que ça fait vraiment
Compile avec Bazel les modules Postbox, TelegramCore et TelegramUI en application.
Inclut extensions Siri, widgets et Watch.
Un script Python génère le projet Xcode ou l'IPA.

## Comment c'est branché
```mermaid
flowchart TD
  MK["build-system/Make/Make.py"] --> TG["Telegram/Telegram-iOS"]
  PB["Postbox"] --> CORE["TelegramCore"]
  CORE --> UI["TelegramUI"]
  UI --> TG
  TP["third-party"] --> CORE
  TG --> EXT["Siri, Widget, Watch"]
```

## Essayer
```bash
git clone --recursive -j8 https://github.com/TelegramMessenger/Telegram-iOS.git
openssl rand -hex 8
```
Puis `python3 build-system/Make/Make.py ... generateProject`.

## Coût et pièges
macOS, Xcode à la version exacte de versions.json, ton propre api_id.
Signature Apple requise hors simulateur.

## Ce que ce n'est pas
Pas le serveur Telegram. Nom et logo interdits pour ton application ; aucune licence déclarée ici.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : grosse base mobile Swift, hors sujet pour un profil data.

