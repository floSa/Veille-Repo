---
schema: 1
depot: randombit/botan
source_readme_sha: 6486662af9de2f0c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# randombit/botan

> **Bibliothèque de cryptographie C++ avec TLS, PKI et algorithmes post-quantiques.**

## Le problème
Assembler TLS, certificats et chiffrements modernes en C++ sans bibliothèque solide est risqué.

## Ce que ça fait vraiment
Elle couvre TLS 1.2 et 1.3, X.509, chiffrements AEAD, hachage de mots de passe, PKCS#11 et TPM.
Elle inclut ML-KEM, ML-DSA et SLH-DSA.
Des API C++, C et Python sont fournies, avec un outil en ligne de commande.
La compilation est modulaire.

## Comment c'est branché
```mermaid
flowchart TD
  CF["configure.py"] --> BD["src/build-data"]
  BD --> LIB["src/lib"]
  LIB --> CLI["src/cli"]
  TST["src/tests"] --> LIB
  SCR["src/scripts"] --> TST
  SCR --> API["doc/api_ref"]
```

## Essayer
Aucune commande documentée. Botan est aussi empaqueté dans Fedora, Debian, Arch et Homebrew.

## Coût et pièges
Gratuit sous BSD simplifiée ; à compiler ou installer via la distribution.
Botan2 est en fin de vie depuis 2025 : partir sur Botan3.

## Ce que ce n'est pas
Pas un protocole clé en main ni une garantie de sécurité : un mauvais usage des primitives reste possible.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À connaître si tu dois chiffrer des données depuis du C++, mais les besoins data courants passent rarement par là.

