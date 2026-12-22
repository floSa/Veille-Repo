---
schema: 1
depot: Leviidev/Husk
source_readme_sha: 30cfd12655db48b9
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Leviidev/Husk

> Application iOS qui lance des jeux et applications Android sur iPhone, par installation manuelle.

## Le problème
Un iPhone n'exécute pas les APK. Certains jeux Android restent donc inaccessibles aux utilisateurs d'iOS.

## Ce que ça fait vraiment
Une couche de traduction exécute le code Android 64 bits en simulant bibliothèques C, Java, GL, Vulkan, audio et entrées. Pour le reste, un LineageOS complet tourne sous QEMU. Des paquets PS4 sont annoncés à partir d'iOS 17.4.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/app"] --> TL["src/translation-layer"]
  A --> TN["src/translation-layer-next"]
  A --> J["src/ios-jit"]
  TL --> JF["src/java-framework"]
  P["patches QEMU"] --> J
```

## Essayer
```sh
./scripts/ci_build.sh
./scripts/package_ipa.sh
```

## Coût et pièges
iOS 15.5 minimum, installation par SideStore, AltStore ou TrollStore, JIT souvent requis. Compiler demande un Mac avec Xcode et Rust.

## Ce que ce n'est pas
Ce n'est pas une application de l'App Store. La compatibilité des jeux n'est pas garantie.

## Alternatives
Aucune nommée dans le README comme substitut.

## Pour toi
À ignorer : prouesse d'émulation pour le jeu mobile, sans usage professionnel pour vous.

