---
schema: 1
depot: TelegramMessenger/Unigram
source_readme_sha: 3919eb6fc6c6199d
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# TelegramMessenger/Unigram

> Client Telegram natif pour Windows 10 et 11, pour qui veut une vraie application de bureau.

## Le problème
Utiliser Telegram sur Windows sans passer par un navigateur ni une application web emballée.

## Ce que ça fait vraiment
Client Telegram écrit pour Windows : discussions, canaux, stories, dossiers, discussions secrètes, sondages, appels voix et vidéo, directs vidéo. Gère plusieurs comptes, des raccourcis clavier, plus de 30 langues. Le README affirme ne collecter aucune donnée utilisateur ; la politique de confidentialité de Telegram s'applique.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  U["Utilisateur Windows 10/11"] --> A["Unigram"]
  A --> T["Compte Telegram"]
  A --> M["Plusieurs comptes"]
  A --> L["Packs de langues Telegram"]
  W["Windows 10 N : Media Feature Pack"] --> A
```

## Essayer
Aucune commande documentée. Seule consigne : sur Windows 10 N, installer le Media Feature Pack via `Settings > Apps and Features > Add a feature`, puis redémarrer.

## Coût et pièges
Gratuit. Windows uniquement. Le README ne décrit pas la méthode d'installation. Licence GPL-3.0 (copyleft).

## Ce que ce n'est pas
Ni une bibliothèque ni une API Telegram : c'est une application à utiliser. Elle ne tourne pas sous Linux ni macOS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : c'est un client de messagerie Windows, sans lien avec un travail data, IA ou MLOps.

