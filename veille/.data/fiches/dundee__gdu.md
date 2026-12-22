---
schema: 1
depot: dundee/gdu
source_readme_sha: c3eefd37ab1a5147
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# dundee/gdu

> **Analyseur d'espace disque** rapide en Go, en terminal ou dans le navigateur.

## Le problème
Un disque plein, et `du` met longtemps à dire quel dossier le remplit.

## Ce que ça fait vraiment
Parcourt les dossiers en parallèle, surtout sur SSD, trie, filtre par âge ou type, et permet de supprimer. Exporte en JSON, peut stocker en SQLite ou Badger, et propose une interface web locale avec carte proportionnelle.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.go"] --> APP["app.go"]
  APP --> TUI["tui.go"]
  APP --> WEB["webui/server.go"]
  TUI --> AN["pkg/analyze"]
  WEB --> AN
  AN --> DB["sqlite ou badger"]
  TUI --> DEL["deleter.go"]
```

## Essayer
```bash
gdu -d
gdu -t 10 /
gdu --no-delete
gdu --web /some/dir
```

## Coût et pièges
Gratuit. La suppression est définitive avec `d` : utiliser `--no-delete` par prudence. L'interface web en lecture n'est pas authentifiée, la garder sur localhost.

## Ce que ce n'est pas
Ce n'est pas un nettoyeur automatique. Le gain sur disque mécanique reste faible.

## Alternatives
- ncdu : classique et largement disponible.
- diskus : plus rapide dans les mesures publiées, mais total seul.
- dua : proche, écrit en Rust.

## Pour toi
À adopter : sur un serveur saturé de jeux de données, de checkpoints et d'images Docker, il trouve vite le coupable.

