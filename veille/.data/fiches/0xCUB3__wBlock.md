---
schema: 1
depot: 0xCUB3/wBlock
source_readme_sha: c1236b8d9a99dc98
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# 0xCUB3/wBlock

> Bloqueur de publicités libre pour Safari, destiné aux utilisateurs de Mac, iPhone, iPad et Vision Pro.

## Le problème
Safari impose des plafonds de règles et un format natif aux bloqueurs.
Sans outil adapté, publicités, traceurs et bannières de cookies restent visibles.

## Ce que ça fait vraiment
Il compile des listes au format AdGuard en règles Safari réparties sur cinq bloqueurs, jusqu'à 750 000 règles.
Une extension séparée exécute scriptlets, userscripts et feuilles de style.
Il met les listes à jour, retire des paramètres de suivi et synchronise les réglages via iCloud.
Le filtrage se règle site par site.

## Comment c'est branché
```mermaid
flowchart TD
  eng["wblock-engine"] --> core["wBlockCoreService"]
  upd["FilterUpdateAgent"] --> core
  core --> app["wBlock SwiftUI"]
  core --> ads["wBlock Ads"]
  core --> priv["wBlock Privacy et Security"]
  ext["extension-src"] --> scr["wBlock Scripts"]
  core --> scr
```

## Essayer
```bash
brew install --cask wblock
```

## Coût et pièges
Gratuit ; sur iPhone, iPad et Vision Pro, seule la version App Store existe.
La navigation privée demande d'autoriser chaque extension à la main.

## Ce que ce n'est pas
Pas un bloqueur multi-navigateurs : il ne vise que Safari.
Il ne faut pas le cumuler avec un autre bloqueur, et le blocage des publicités Twitch peut cesser temporairement.

## Alternatives
Aucune alternative décrite en détail : le README cite uBlock Origin Lite, Wipr et AdGuard sans lien de dépôt.

## Pour toi
À ignorer pour ton travail data et IA : c'est un confort de navigation sous Apple, sans brique réutilisable pour un pipeline.

