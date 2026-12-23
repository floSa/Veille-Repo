---
schema: 1
depot: Ackites/Nrfr
source_readme_sha: a057bf16c62cae3b
ecrite_le: 2026-12-23
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# Ackites/Nrfr

> **Application Android** changeant sans root le code pays vu pour la carte SIM.

## Le problème
Des applications et des réglages opérateur dépendent du pays lu sur la SIM.
Avec une carte étrangère, certaines fonctions sont refusées ou mal configurées.

## Ce que ça fait vraiment
L'application modifie la configuration opérateur via l'API Android `CarrierConfigLoader`, avec les droits fournis par Shizuku.
La carte SIM n'est pas touchée, les deux emplacements sont gérés et la modification est réversible.
Un outil de bureau installe Shizuku et l'application par ADB.

## Comment c'est branché
```mermaid
flowchart TD
  F[nrfr-client/frontend] --> G[nrfr-client/app.go]
  G --> ADB[ADB]
  ADB --> APP[app : Nrfr]
  APP --> SH[Shizuku]
  SH --> C[CarrierConfigLoader]
```

## Essayer
Pour construire l'outil de bureau puis l'application :
```bash
cd nrfr-client
npm install
wails build
cd app
./gradlew assembleDebug
```

## Coût et pièges
Gratuit. Demande le débogage USB et Shizuku, et peut perturber des services de l'opérateur.
Certains appareils ne le permettent pas. Dernier push en juillet 2025.

## Ce que ce n'est pas
Pas un VPN ni un changement d'adresse IP.
Ne modifie pas la carte SIM et ne garantit pas l'accès à un service restreint, dont les conditions peuvent l'interdire.

## Alternatives
Aucune alternative n'est nommée dans le README.

## Pour toi
Ignorer : réglage de téléphone pour restrictions régionales, sans rapport avec un travail data, IA ou MLOps.

