---
schema: 1
depot: hugeBlack/GetMoreRam
source_readme_sha: 7a9298da5a07136b
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# hugeBlack/GetMoreRam

> **Application iOS** qui active la limite de mémoire étendue sur des apps installées en sideload.

## Le problème
Activer « Increased Memory Limit » sur une application sideloadée demande normalement Xcode.

## Ce que ça fait vraiment
On se connecte avec le compte Apple ayant signé l'app visée, on rafraîchit la page des App IDs, on choisit l'app et on ajoute l'option.
Il faut ensuite réinstaller l'app depuis SideStore ou AltStore. L'app s'appuie sur StosSign.

## Comment c'est branché
```mermaid
flowchart TD
  APP["GetMoreRamApp.swift"] --> CV["ContentView.swift"]
  CV --> SV["SettingsView.swift"]
  CV --> AV["AppIDView.swift"]
  SV --> LVM["LoginViewModel.swift"]
  AV --> AVM["AppIDViewModel.swift"]
  LVM --> KC["Keychain.swift"]
  AVM --> SA["SideStoreAccount.swift"]
```

## Essayer
Aucune commande documentée : sideloader l'app, puis suivre les étapes dans ses réglages.

## Coût et pièges
Gratuit, mais on saisit ses identifiants Apple dans une app tierce. Le code Anisette est repris de SideStore.

## Ce que ce n'est pas
Pas un moyen d'ajouter de la mémoire à l'appareil : c'est une autorisation demandée pour une app.
Sans licence déclarée, la réutilisation du code n'est pas autorisée par défaut.

## Alternatives
- Xcode : la voie officielle que l'outil cherche à éviter.

## Pour toi
Ignorer : utilitaire de sideload iOS sans rapport avec la data, et il réclame tes identifiants Apple.

