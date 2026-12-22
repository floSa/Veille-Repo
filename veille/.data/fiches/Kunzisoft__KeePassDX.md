---
schema: 1
depot: Kunzisoft/KeePassDX
source_readme_sha: e2efa09fe0c07ff1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# Kunzisoft/KeePassDX

> **Gestionnaire local de mots de passe et de passkeys pour Android, compatible avec les bases KeePass.**

## Le problème
Retenir un mot de passe différent par service est impraticable sans coffre chiffré.

## Ce que ça fait vraiment
Lit et écrit des bases `.kdb` et `.kdbx` chiffrées (AES, Twofish, ChaCha20, Argon2).
Gère passkeys, codes OTP, remplissage automatique, clavier dédié et déverrouillage biométrique.
Reste compatible avec KeePass, KeePassXC et KeeWeb.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> DB["database/src"]
  DB --> CR["crypto/src"]
  APP --> ICO["icon-pack"]
  APP --> SCH["app/schemas"]
  GR["libs.versions.toml"] --> APP
```

## Essayer
```shell
apksigner --version
apksigner verify --verbose --print-certs -min-sdk-version 24 KeePassDX-*.apk
```

## Coût et pièges
Gratuit sous GPL-3.0 ; la version Pro payante n'ajoute que des styles.
F-Droid est la voie recommandée par le projet.

## Ce que ce n'est pas
Pas un service synchronisé dans le nuage : la base est un fichier à gérer et sauvegarder soi-même.

## Alternatives
KeePassXC : pour le bureau.
KeeWeb : version web compatible.

## Pour toi
Utile à titre personnel pour protéger tes clés et mots de passe sur Android ; ce n'est pas un gestionnaire de secrets pour pipelines.

