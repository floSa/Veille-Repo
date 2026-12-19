---
schema: 1
depot: grapedjuice/ytm-rs
source_readme_sha: e081028c10f3100b
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# grapedjuice/ytm-rs

> Client de bureau natif pour YouTube Music, écrit en Rust, sans navigateur embarqué (Aeri).

## Le problème
La plupart des applications YouTube Music de bureau sont le site dans un navigateur caché, gourmand en mémoire et en espace disque.

## Ce que ça fait vraiment
Interface native qui lit le flux de YouTube Music : bibliothèque, file d'attente, égaliseur, paroles karaoké mot à mot, 30 thèmes, téléchargements en `.m4a` ou `.opus`, écoute partagée à 16 personnes, transfert depuis Spotify, scrobbling Last.fm et ListenBrainz. Le README annonce environ 130 Mo de mémoire en lecture contre 496 Mo pour Chrome.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  UI["Interface native Rust"] --> YT["YouTube Music"]
  UI --> LY["Fournisseurs de paroles"]
  UI --> JAM["Relais Cloudflare Worker (server/)"]
  UI --> SC["Last.fm, ListenBrainz, Discord"]
```

## Essayer
```bash
git clone https://github.com/grapedjuice/ytm-rs.git
cd ytm-rs
cargo build --release
```

## Coût et pièges
Gratuit. Client non officiel : les changements de YouTube Music peuvent casser lecture, connexion ou paroles. Application macOS non notariée. Compilation : chaîne Rust.

## Ce que ce n'est pas
Pas un lecteur hors ligne généraliste : il dépend du service YouTube Music. Le relais d'écoute partagée est hébergé par l'auteur.

## Alternatives
Pear Desktop : comparé dans le README, plus lourd (638 Mo en lecture) car il embarque un navigateur.

## Pour toi
À ignorer pour un profil data, IA ou MLOps : lecteur de musique grand public, sans rapport avec ton métier.

