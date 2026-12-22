---
schema: 1
depot: rustyio/sync
source_readme_sha: ce69b179ffbe8f00
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# rustyio/sync

> **Recompilation automatique** et rechargement à chaud du code Erlang pendant le développement.

## Le problème
En Erlang, chaque modification demande de relancer `make` puis de recharger le module à la main. Cette friction casse le rythme.

## Ce que ça fait vraiment
Un scanner surveille les dates des sources et fichiers beam, recompile avec les options d'origine, recharge et signale succès, avertissements ou erreurs en console et au bureau. Mode « patch » pour diffuser un module à un cluster, hooks après rechargement pour lancer des tests.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["sync.sample.config"] --> OP["sync_options.erl"]
  SY["sync.erl"] --> SC["sync_scanner.erl"]
  OP --> SC
  SC --> UT["sync_utils.erl"]
  SC --> NO["sync_notify.erl"]
```

## Essayer
```bash
cd $ERL_LIBS
git clone git@github.com:rustyio/sync.git
(cd sync; make)
```
Puis `sync:go().` dans la console Erlang.

## Coût et pièges
Gratuit, nécessite Erlang. Charge CPU annoncée de 1 à 2 % sur la VM. Un seul post-hook à la fois.

## Ce que ce n'est pas
Ce n'est pas un outil de déploiement : l'auteur demande de ne pas l'utiliser en production. Le dernier push date de plus d'un an.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer hors projet Erlang : utile seulement aux développeurs de cet écosystème, rare en data et ML.

