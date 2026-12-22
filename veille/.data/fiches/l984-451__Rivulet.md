---
schema: 1
depot: l984-451/Rivulet
source_readme_sha: 65731ab2e483c4f9
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: ignorer
---

# l984-451/Rivulet

> **Lecteur natif Apple TV et iOS pour Plex, Jellyfin, Emby et télévision en direct.**

## Le problème
Les lecteurs existants gèrent mal la télévision en direct et la sortie HomePod sur tvOS.

## Ce que ça fait vraiment
Lit de nombreux conteneurs et codecs avec HDR et sous-titres.
Gère les sources IPTV, un guide et quatre chaînes simultanées.
Propose la musique avec paroles et des anecdotes pendant la lecture.
Le code commun sert trois cibles Apple.

## Comment c'est branché
```mermaid
flowchart TD
  PX["RivuletCore/Plex"] --> MP["MediaProvider"]
  MP --> TV["Rivulet tvOS"]
  PB["Playback Aether"] --> TV
  LT["LiveTV"] --> TV
  MP --> IOS["RivuletiOS"]
  MP --> MAC["RivuletMac"]
```

## Essayer
```bash
cp RivuletCore/Config/Secrets.swift.template RivuletCore/Config/Secrets.swift
open Rivulet.xcodeproj
```

## Coût et pièges
Xcode 27 et une source média à fournir.
PolyForm Noncommercial : interdiction de vendre ou d'intégrer à un produit payant.

## Ce que ce n'est pas
Pas un serveur média ni un fournisseur de chaînes.
Pas un logiciel libre au sens usuel ; 116 issues ouvertes.

## Alternatives
Aucune alternative nommée dans le README ; AetherEngine n'est que le moteur de lecture.

## Pour toi
À ignorer : lecteur multimédia Apple, sans lien avec tes sujets data ou IA.

