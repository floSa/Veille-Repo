---
schema: 1
depot: Mbed-TLS/TF-PSA-Crypto
source_readme_sha: 90eee362ce689274
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Mbed-TLS/TF-PSA-Crypto

> **Implémentation en C de l'API PSA Cryptography**, pour logiciels embarqués et plateformes.

## Le problème
Utiliser des accélérateurs ou éléments sécurisés sans réécrire l'application demande une interface cryptographique stable.

## Ce que ça fait vraiment
Fournit la bibliothèque `libtfpsacrypto` : les applications appellent l'API PSA, les clés sont désignées par identifiants, et le noyau route vers des pilotes (intégrés, everest, p256-m). Les mécanismes se choisissent par macros dans `crypto_config.h`.

## Comment c'est branché
```mermaid
flowchart TD
  API["include/psa/crypto.h"] --> CORE["core/"]
  CFG["configs/"] --> CORE
  CORE --> DISP["dispatch/"]
  DISP --> BUILT["drivers/builtin"]
  DISP --> P256["drivers/p256-m"]
  CORE --> PLAT["platform/"]
  TEST["tests/suites"] --> API
```

## Essayer
```bash
git submodule update --init
cmake -B /path/to/build_dir /path/to/TF-PSA-Crypto/source
cmake --build /path/to/build_dir
```

## Coût et pièges
Compilateur C99, CMake 3.20.2+ et Python 3.8+ pour la branche de développement. L'interface des pilotes n'est pas encore stable. Double licence Apache-2.0 ou GPL-2.0+ selon le README.

## Ce que ce n'est pas
Ce n'est pas une pile TLS. L'extension PAKE reste partiellement non conforme.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : cryptographie embarquée en C ; en Python ou en MLOps tu passes par les bibliothèques déjà intégrées.

