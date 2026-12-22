---
schema: 1
depot: dovecoteescapee/ByeDPIAndroid
source_readme_sha: a93ef361e4c5eea3
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# dovecoteescapee/ByeDPIAndroid

> **Application Android** qui contourne l'inspection de paquets et la censure via un VPN local.

## Le problème
Certains fournisseurs ou États bloquent des sites par inspection profonde des paquets.

## Ce que ça fait vraiment
Lance le proxy SOCKS5 ByeDPI sur l'appareil et y redirige tout le trafic par le mode VPN d'Android, sans serveur distant ni root. Peut aussi tourner en mode proxy, par exemple avec AdGuard.

## Comment c'est branché
```mermaid
flowchart TD
  gradle["build.gradle.kts"] --> app["app/build.gradle.kts"]
  app --> src["app/src/"]
  subm[".gitmodules"] --> src
  app --> pro["app/proguard-rules.pro"]
  meta["fastlane/metadata/"] --> readme["README.md"]
```

## Essayer
```bash
git clone --recurse-submodules
./gradlew assembleRelease
```

## Coût et pièges
Gratuit. Les réglages dépendent du blocage visé ; la compilation demande JDK, SDK, NDK et CMake.

## Ce que ce n'est pas
Pas un VPN : aucun chiffrement ni masquage d'adresse IP. Dernier push en septembre 2024.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utilitaire réseau personnel, sans usage en data ou IA, et peu actif.

