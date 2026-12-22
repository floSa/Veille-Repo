---
schema: 1
depot: Azure/azure-sdk-for-cpp
source_readme_sha: fee128ab103e930f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [télémétrie, dépend d'un SaaS]
verdict: ignorer
---

# Azure/azure-sdk-for-cpp

> **Bibliothèques C++ clientes des services Azure, pour développeurs d'applications natives.**

## Le problème
Appeler les services Azure en C++ exige de gérer HTTP, authentification et reprises.
Le faire à la main est long et fragile.

## Ce que ça fait vraiment
Une bibliothèque par service (stockage, Key Vault, identité).
Un socle commun gère réponses, erreurs, reprises, opérations longues et annulation.
Installation par vcpkg et CMake.

## Comment c'est branché
```mermaid
flowchart TD
  ST["sdk/storage"] --> CO["sdk/core"]
  KV["sdk/keyvault"] --> CO
  ST --> ID["sdk/identity"]
  KV --> ID
  ID --> CO
  VC["vcpkg.json"] --> CM["CMakeLists.txt"]
  CM --> CO
```

## Essayer
```bash
vcpkg add port azure-identity-cpp azure-storage-blobs-cpp
```

## Coût et pièges
Abonnement Azure et compilateur C++ requis ; les services sont facturés. La télémétrie est active par défaut et se désactive par une politique HTTP.

## Ce que ce n'est pas
La branche `main` ne correspond pas à la dernière version publiée.
Certains paquets sont en bêta.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : un profil data ou MLOps passe plutôt par les SDK Python, sauf code natif en C++.

