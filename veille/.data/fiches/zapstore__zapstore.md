---
schema: 1
depot: zapstore/zapstore
source_readme_sha: b745acf1958e70ee
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# zapstore/zapstore

> **Magasin d'applications Android** ouvert, alimenté par des relais Nostr, pour développeurs et communautés.

## Le problème
La distribution Android passe par des boutiques centralisées qui filtrent les publications.
Vérifier l'identité d'un éditeur et la confiance d'un APK reste difficile hors de ces boutiques.

## Ce que ça fait vraiment
Ce dépôt est la réécriture Kotlin / Jetpack Compose du client Zapstore.
Catalogue, versions et profils d'éditeurs se synchronisent depuis des relais Nostr par le module `iolite`, stockés en SQLite.
Les APK sont téléchargés, vérifiés puis installés, avec un réseau pouvant passer par Tor.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["MainActivity.kt"] --> SCR["screens/HomeScreen.kt"]
  CAT["catalog/CatalogSync.kt"] --> POOL["RelayPool.kt"]
  SCR --> STO["IoliteStore.kt"]
  POOL --> TOR["EmbeddedArtiEngine.kt"]
  SCR --> INS["install/Installer.kt"]
  INS --> VER["apk/ApkVerifier.kt"]
```

## Essayer
```bash
make build
make run
./gradlew test
```

## Coût et pièges
JDK 21, SDK Android API 37 et un appareil arm64-v8a.
L'APK de production vient encore de l'ancien client Flutter ; ce code est en bêta.

## Ce que ce n'est pas
Ce n'est pas encore la version distribuée aux utilisateurs.
Aucune licence déclarée : la réutilisation du code n'est pas autorisée par défaut.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : distribution d'applications mobiles, sans licence et hors de ton périmètre data.

