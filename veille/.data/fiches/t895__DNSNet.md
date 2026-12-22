---
schema: 1
depot: t895/DNSNet
source_readme_sha: f95c6f88ee6e9b7d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# t895/DNSNet

> **Bloqueur** de publicités et domaines malveillants pour Android, filtrant le DNS sur l'appareil.

## Le problème
Bloquer publicités et domaines nuisibles sur Android sans root ni serveur distant.

## Ce que ça fait vraiment
Ouvre un service VPN local, lit chaque requête DNS et la bloque selon des listes d'hôtes.
Aucun trafic n'est envoyé vers un serveur VPN distant.
Cœur de filtrage en Rust, interface Kotlin ; successeur de DNS66.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app"] --> UI["ui-app"]
  UI --> SET["settings"]
  SVC["service/src"] --> LIB["service/libnet"]
  LIB --> BIND["libnet_bindings"]
  SVC --> LOG["blocklogger"]
```

## Essayer
```bash
rustup target add x86_64-linux-android aarch64-linux-android armv7-linux-androideabi
./gradlew assembleDebug
```

## Coût et pièges
Gratuit ; occupe l'unique emplacement VPN d'Android et consomme un peu de batterie. La compilation sous Windows est cassée.

## Ce que ce n'est pas
Pas un VPN d'anonymisation.
Le filtrage par nom de domaine ne bloque pas tout.

## Alternatives
- AdAway : avec root, moins gourmand.
- DNS66 : l'application d'origine.

## Pour toi
À ignorer pour ton métier ; c'est un outil personnel pour ton téléphone.

