---
schema: 1
depot: tmm1/rbtrace
source_readme_sha: fd765999121c858e
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# tmm1/rbtrace

> Trace en direct les appels de méthodes d'un processus Ruby en cours, comme strace pour Ruby.

## Le problème
Comprendre ce que fait un processus Ruby déjà lancé (lenteurs, GC, mémoire) sans le redémarrer ni le modifier.

## Ce que ça fait vraiment
On exécute `require 'rbtrace'` dans le processus cible, puis on s'y attache par PID. Modes : firehose, appels lents, méthodes choisies (avec valeurs d'arguments), GC, rapport mémoire, backtraces de tous les threads. Tracers prédéfinis pour ActiveRecord et les E/S. Linux et macOS.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[server.rb avec require rbtrace] --> B[Processus Ruby]
  C[rbtrace -p PID] --> B
  B --> D[Appels de méthodes]
  D --> C
```

## Essayer
```bash
gem install rbtrace
rbtrace --help
rbtrace -p 87854 -m sleep
rbtrace -p 87854 --slow=250
```

## Coût et pièges
Nécessite Ruby (1.8 à 2.2 et au-delà, selon le README) et un processus qui charge la gem. `--firehose` n'est pas fiable sur macOS. Le README dit le surcoût minimal, sans le mesurer.

## Ce que ce n'est pas
Pas un profileur à flamegraph, et inutile hors Ruby. Le README liste encore des chantiers non faits (canal dédié pour irb, déclencheurs conditionnels).

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil de diagnostic Ruby, sans usage dans une pile data, IA ou MLOps en Python.

