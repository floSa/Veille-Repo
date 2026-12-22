---
schema: 1
depot: carlelieser/shizzi
source_readme_sha: 07a8eff3c4955c66
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# carlelieser/shizzi

> **Partage de connexion Android par Wi-Fi ou USB sans root, grâce à Shizuku.**

## Le problème
Le partage de connexion peut être limité par le forfait ou mal cohabiter avec un VPN.

## Ce que ça fait vraiment
Crée une interface TUN de test et la désigne comme amont du partage de connexion.
Fait suivre le trafic du point d'accès par un module Go, en IPv4 et IPv6.
Se pilote par une tuile rapide, Tasker ou MacroDroid.

## Comment c'est branché
```mermaid
flowchart TD
  ma["MainActivity.kt"] --> vm["SessionViewModel.kt"]
  vm --> ss["SessionService.kt"]
  ss --> ts["TetherSession.kt"]
  ts --> tc["TetherClient.kt"]
  tc --> sg["ShizukuGate.kt"]
  ts --> dp["datapath/datapath.go"]
```

## Essayer
```bash
go install golang.org/x/mobile/cmd/gomobile@latest && gomobile init
./gradlew assembleDebug
```

## Coût et pièges
Android 11 ARM64 et Shizuku 13.6.0 ; sur Android 11 et 12, un module peut être nécessaire.
Contourner le quota de partage peut enfreindre le contrat de l'opérateur.

## Ce que ce n'est pas
Pas un VPN : il laisse seulement passer le tien aux appareils connectés.
Aucune licence déclarée, donc pas de réutilisation du code.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : astuce réseau mobile au cadre contractuel incertain, sans apport pour la donnée ou le MLOps.

