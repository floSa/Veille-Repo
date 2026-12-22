---
schema: 1
depot: ChrisTitusTech/linutil
source_readme_sha: 63fb32ab2d9b3395
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# ChrisTitusTech/linutil

> **Boîte à outils en terminal** pour installer et régler une machine Linux, toutes distributions.

## Le problème
Préparer un Linux neuf oblige à retrouver les mêmes commandes pour chaque distribution.

## Ce que ça fait vraiment
Une interface Rust lit `tabs.toml` et liste des scripts shell classés par onglet.
On choisit une entrée, le script s'exécute.
Un fichier TOML permet d'enchaîner des commandes sans confirmation.

## Comment c'est branché
```mermaid
flowchart TD
  main["tui/src/main.rs"] --> state["tui/src/state.rs"]
  state --> run["running_command.rs"]
  state --> lib["core/src/lib.rs"]
  lib --> conf["core/src/config.rs"]
  conf --> tabs["core/tabs/tabs.toml"]
  tabs --> scripts["applications-setup"]
```

## Essayer
```bash
curl -fsSL https://christitus.com/linux | sh
cargo install linutil_tui
linutil --config /path/to/example_config.toml
```

## Coût et pièges
Gratuit. La commande principale exécute un script distant qui modifie le système : le lire avant.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire de configuration déclaratif ni reproductible.
Le projet se dit en développement actif, avec des problèmes possibles.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : pour des machines de travail reproductibles, un Dockerfile ou un script maison versionné est plus sûr.

