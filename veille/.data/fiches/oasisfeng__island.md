---
schema: 1
depot: oasisfeng/island
source_readme_sha: 95a503767fc8a7ee
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# oasisfeng/island

> Application Android de gestion de profil (DPC) avec API ouverte aux applications tierces.

## Le problème
Android n'admet qu'une application DPC à la fois, et en changer coûte cher.

## Ce que ça fait vraiment
Le module `engine` porte les privilèges de profil et d'appareil.
Une API, définie dans la classe `Api`, ouvre ces capacités à d'autres applications avec permission.
Construction modulaire via `assembly`.

## Comment c'est branché
```mermaid
flowchart TD
  ASM["assembly"] --> ENG["engine"]
  ASM --> MOB["mobile"]
  MOB --> SHR["shared"]
  ENG --> SHR
  OPN["open"] --> SHR
  INS["installer"] --> ENG
```

## Essayer
Aucune commande documentée : cloner `deagle` à côté du dépôt, puis compiler avec Gradle.

## Coût et pièges
Gratuit, Apache-2.0. La compilation dépend d'un second dépôt ; 721 issues ouvertes.

## Ce que ce n'est pas
Pas un root.
Le README ne décrit pas l'usage côté utilisateur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : gestion de profils Android, peu maintenue et hors métier.

