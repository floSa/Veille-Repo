---
schema: 1
depot: theoden8/webspace_app
source_readme_sha: 1e689b70d1db23d3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# theoden8/webspace_app

> **Application qui range sites et applications web en espaces isolés, sur mobile et macOS.**

## Le problème
Les comptes et cookies de plusieurs sites se mélangent dans un navigateur.
Les traceurs et publicités suivent d'un site à l'autre.

## Ce que ça fait vraiment
Navigateur Flutter avec cookies et langue isolés par site.
Blocage de publicités et de domaines, nettoyage des paramètres de suivi, proxy et scripts utilisateur.
Import et export des réglages.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> CTRL["lib/controllers"]
  CTRL --> SERV["lib/services"]
  SERV --> JS["lib/js"]
  SERV --> AND["android/app"]
  SERV --> LIN["linux/egress_relay.cc"]
  LIN --> TOR["go/iptproxy"]
  TEST["test"] --> SERV
```

## Essayer
```bash
git clone https://github.com/theoden8/webspace_app
cd webspace_app
fvm install
fvm flutter pub get
./scripts/build_rust.sh linux
```

## Coût et pièges
Gratuit, distribué sur les boutiques mobiles et macOS. Sans `cargo`, la compilation réussit mais le blocage de contenu est inactif, et Windows est livré sans la bibliothèque.

## Ce que ce n'est pas
Ce n'est pas un navigateur généraliste.
La build macOS issue de la CI est signée ad hoc : le stockage sécurisé n'y fonctionne pas.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour le travail : confort personnel de navigation, sans lien avec la data ou le MLOps.

