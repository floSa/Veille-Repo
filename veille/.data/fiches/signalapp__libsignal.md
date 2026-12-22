---
schema: 1
depot: signalapp/libsignal
source_readme_sha: 6b4d0a158971c7cf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# signalapp/libsignal

> **Bibliothèques cryptographiques** des clients et serveurs Signal, écrites en Rust, exposées en Java, Swift, TypeScript.

## Le problème
Réimplémenter le protocole Signal et ses primitives sur chaque plateforme multiplie les risques d'erreurs cryptographiques.
Signal a besoin d'un socle commun à ses applications et à ses serveurs.

## Ce que ça fait vraiment
Implémente le protocole Signal avec Double Ratchet, des primitives comme AES-GCM, l'attestation d'enclaves SGX et de HSM.
Fournit les preuves à divulgation nulle des groupes, les noms d'utilisateur et les clés dérivées de PIN.
Des couches « bridge » (JNI, Node, C) enveloppent les crates Rust pour chaque langage.

## Comment c'est branché
```mermaid
flowchart TD
  P["protocol crate"] --> J["JNI bridge crate"]
  P --> N["Node-API bridge crate"]
  P --> F["C-API bridge crate"]
  J --> A["java/client"]
  N --> NP["node package"]
  F --> S["LibSignalClient"]
```

## Essayer
```bash
apt-get install clang libclang-dev cmake make protobuf-compiler libprotobuf-dev python3 git
cargo build
cargo test
```

## Coût et pièges
Gratuit, mais AGPL-3.0 : toute intégration dans un service impose de publier le code. La compilation exige Rust, Clang, CMake, protoc et Python 3.9+, plus JDK 21 et NDK pour Android.

## Ce que ce n'est pas
L'usage hors de Signal n'est pas pris en charge et les API peuvent changer sans préavis.
Les paquets publiés le sont pour les besoins propres de Signal.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer comme dépendance : AGPL et aucun support hors Signal, à lire seulement pour étudier une architecture Rust multi-langage.

