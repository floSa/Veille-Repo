---
schema: 1
depot: JoyinJoester/Monica
source_readme_sha: d692eed71a6affa5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# JoyinJoester/Monica

> **Un coffre de mots de passe Android local, compatible Bitwarden et KeePass.**

## Le problème
Jongler entre Bitwarden, KeePass et une application de codes à usage unique est pénible.

## Ce que ça fait vraiment
Stocke identifiants, cartes, notes et pièces jointes chiffrés en local.
Lit et écrit les fichiers `.kdbx`, synchronise avec Bitwarden.
Génère les TOTP et remplit automatiquement.
Sauvegarde optionnelle par WebDAV.

## Comment c'est branché
```mermaid
flowchart TD
  A["app"] --> K["kotpass"]
  A --> M["mdbx-engine"]
  A --> L["rust-lan-sync"]
  M --> S["mdbx/docs"]
  G["CLIENT_INTEGRATION_GUIDE.md"] --> S
  C["docs/storage"] --> S
```

## Essayer
Aucune commande documentée. APK depuis les Releases, Android 8.0+.

## Coût et pièges
Gratuit. Passkeys impossibles sur certains appareils Xiaomi HyperOS.
Le format MDBX est encore en cours d'élaboration.

## Ce que ce n'est pas
Ce n'est pas un service hébergé, et le README ne mentionne pas d'audit de sécurité réalisé.

## Alternatives
- Keyguard : cité comme référence d'interface pour un gestionnaire Android.
- Bitwarden : écosystème de coffre avec synchronisation.

## Pour toi
À surveiller seulement : confier des secrets à un projet individuel sans audit annoncé mérite d'attendre.

