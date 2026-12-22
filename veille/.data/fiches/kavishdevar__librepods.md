---
schema: 1
depot: kavishdevar/librepods
source_readme_sha: 74349df8c5065f1f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# kavishdevar/librepods

> **Application** qui rend des fonctions des AirPods disponibles sur Android et Linux.

## Le problème
Hors appareils Apple, les AirPods perdent contrôle du bruit, batterie précise et détection d'oreille.

## Ce que ça fait vraiment
Implémente le protocole propriétaire : modes d'écoute, détection d'oreille, batterie, renommage, gestes de tête.
Client Android en Kotlin avec hook natif, client Linux en Qt et une réécriture en Rust.
Certaines fonctions demandent d'usurper l'identifiant fabricant Apple.

## Comment c'est branché
```mermaid
flowchart TD
  M["MainActivity.kt"] --> S["AirPodsService.kt"]
  S --> B["AACPManager.kt"]
  B --> H["l2c_fcr_hook.cpp"]
  L["linux/main.cpp"] --> Q["Main.qml"]
  L --> BM["BluetoothMonitor.cpp"]
```

## Essayer
```bash
DeviceID = bluetooth:004C:0000:0000
```
Ligne à ajouter dans `/etc/bluetooth/main.conf` pour l'usurpation, aux risques de l'utilisateur. L'installation est renvoyée à des liens Android et Linux.

## Coût et pièges
Gratuit, GPL-3.0. Sur Android, certaines fonctions passent par le root et Xposed.
Un site tiers se fait passer pour le site officiel.

## Ce que ce n'est pas
Pas un produit Apple ni approuvé par Apple.
Pas de Find My ni d'audio spatial ; des parties du code sont générées par IA.

## Alternatives
- CAPod : application compagnon pour Android non rooté.
- MagicPods : équivalent pour Windows.

## Pour toi
Confort personnel si tu portes des AirPods sous Linux ; rien pour ton travail data.

