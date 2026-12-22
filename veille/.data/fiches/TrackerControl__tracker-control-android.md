---
schema: 1
depot: TrackerControl/tracker-control-android
source_readme_sha: 82074671ad0578a2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# TrackerControl/tracker-control-android

> **Application Android** qui montre et bloque les traceurs des autres applications, sans root.

## Le problème
La collecte de données par les applications mobiles est invisible pour leur utilisateur.

## Ce que ça fait vraiment
Utilise un VPN local pour analyser le trafic par DNS, sans intercepter le SSL.
Identifie les entreprises destinataires à partir de listes de traceurs et détecte les bibliothèques embarquées.
Blocage en trois niveaux, export CSV, demandes RGPD, routage WireGuard facultatif.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> NAT["app/CMakeLists.txt natif"]
  NAT --> RS["wgbridge-rs/src"]
  RS --> DNS["wgbridge-rs/tc-dns"]
  GR["app/build.gradle"] --> APP
  SC["scripts/build_and_sign.sh"] --> GR
  FL["fastlane/metadata"] --> APP
```

## Essayer
```bash
./scripts/setup_rust_android.sh
```
Sinon, installer depuis F-Droid, GitHub ou Google Play.

## Coût et pièges
Gratuit. La version Play Store est réduite au mode de blocage minimal. Les applications doivent tourner pour être analysées.
La liste de Peter Lowe interdit l'usage commercial.

## Ce que ce n'est pas
Ce n'est pas une protection totale, et l'analyse peut être inexacte, le README le dit.
Il ne déchiffre pas le contenu des échanges.

## Alternatives
Aucune nommée dans le README comme remplacement.

## Pour toi
À surveiller pour auditer les fuites d'une application, avec un export CSV analysable.

