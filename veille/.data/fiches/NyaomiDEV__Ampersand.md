---
schema: 1
depot: NyaomiDEV/Ampersand
source_readme_sha: a4d88a30896a2b9a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# NyaomiDEV/Ampersand

> **Application de suivi et journal** pour les personnes avec troubles dissociatifs complexes (TDI, OSDD).

## Le problème
Suivre les états et noter son vécu dissociatif demande un outil adapté et privé.

## Ce que ça fait vraiment
Suivi et journal, sur mobile et ordinateur.
Interface Vue dans une coque Tauri, avec plugin natif Android et iOS et verrouillage de l'application.
Traductions en JSON par langue.

## Comment c'est branché
```mermaid
flowchart TD
APP["src/App.vue"] --> V["src/views"]
V --> L["src/lib"]
L --> RS["src-tauri commands.rs"]
RS --> PL["src-tauri-plugin"]
PL --> AN["android"]
PL --> IOS["ios"]
TR["translations"] --> APP
```

## Essayer
Aucune commande : installation via Obtainium, AltStore ou SideStore, releases GitHub ou Google Play.

## Coût et pièges
Gratuit, dons par Liberapay.
AGPL-3.0 en cas de réutilisation.

## Ce que ce n'est pas
Pas un dispositif médical ni un avis médical.
Les auteurs la décrivent aussi comme un projet de recherche.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer pour ton métier, car c'est une application d'usage personnel spécialisée.

