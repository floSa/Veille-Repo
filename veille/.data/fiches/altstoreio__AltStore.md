---
schema: 1
depot: altstoreio/AltStore
source_readme_sha: e4bdcffbc65d9f0f
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# altstoreio/AltStore

> **Boutique alternative** iOS pour installer des fichiers ipa avec son identifiant Apple.

## Le problème
Installer une application hors App Store sur un iPhone non débridé est compliqué.
Les applications ainsi signées expirent.

## Ce que ça fait vraiment
L'application iOS envoie les ipa à AltServer, sur ordinateur, qui les re-signe avec ton certificat personnel et les installe en WiFi.
Elle rafraîchit périodiquement les applications en arrière-plan.
Le modèle de données est partagé avec les widgets.

## Comment c'est branché
```mermaid
flowchart TD
  AS["AltStore/"] --> OPS["AltStore/Operations"]
  OPS --> SH["Shared/Server Protocol"]
  SH --> SRV["AltServer/"]
  AS --> CORE["AltStoreCore/Model"]
  WID["AltWidget/"] --> CORE
```

## Essayer
```bash
git clone https://github.com/rileytestut/AltStore.git
cd AltStore
git submodule update --init --recursive
```

## Coût et pièges
Compilation : Xcode 15 et Swift 5.9. Identifiant Apple requis et AltServer sur le même réseau WiFi.

## Ce que ce n'est pas
Pas un débridage de l'iPhone.
Ne fonctionne pas sans ordinateur exécutant AltServer.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : distribution d'applications iOS, hors du périmètre data et MLOps.

