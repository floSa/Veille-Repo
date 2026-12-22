---
schema: 1
depot: dotnetdreamer/open-android-dex
source_readme_sha: 379879050279aee3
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

# dotnetdreamer/open-android-dex

> **Bureau complet tiré d'un téléphone Android, sur PC, Mac, Linux ou écran externe.**

## Le problème
Le mode bureau est réservé à certains téléphones et les miroirs n'offrent qu'une fenêtre.

## Ce que ça fait vraiment
Une appli Tauri installe un lanceur et affiche le bureau par scrcpy, avec fenêtres, barre des tâches et notifications.
Ouvre des apps en fenêtres séparées, en USB ou Wi-Fi.
Lance Ubuntu 24.04 et Docker sans root, et un accès par navigateur.

## Comment c'est branché
```mermaid
flowchart TD
  TA["open-android-dex-tauri"] --> SC["openandroiddex-scrcpy"]
  TA --> L["openandroiddex-launcher"]
  SC --> L
  L --> LX["openandroiddex-linux"]
  L --> DK["openandroiddex-docker"]
  TA --> RM["openandroiddex-remote"]
  RM --> SG["signal server.js"]
```

## Essayer
```bash
xattr -dr com.apple.quarantine "/Applications/Open Android DeX.app"
```
Sinon télécharger l'installeur ; l'usage PC demande le débogage USB.

## Coût et pièges
Android 8 ou plus ; prévoir 3 Go pour Ubuntu ; Docker est lent sur téléphone.
L'app macOS n'est pas notariée et l'accès aux notifications est sensible.

## Ce que ce n'est pas
Les fenêtres en mode autonome dépendent du téléphone.
Pas un serveur Docker de production.

## Alternatives
- scrcpy : un simple miroir suffit si tu ne veux pas de bureau.

## Pour toi
À surveiller : Ubuntu et Docker sur un vieux téléphone ouvrent un terrain d'essai, mais sans valeur directe pour tes modèles.

