---
schema: 1
depot: BurntSushi/ripgrep
source_readme_sha: 945622d974f65e4e
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# BurntSushi/ripgrep

> **Recherche récursive** par expression régulière dans des dossiers, respectant le gitignore.

## Le problème
Chercher avec grep dans un dépôt parcourt aussi les dépendances, binaires et fichiers ignorés.

## Ce que ça fait vraiment
`rg` ignore par défaut les fichiers du gitignore, cachés et binaires, et filtre par type de fichier.
Il lit les fichiers compressés, accepte des préprocesseurs, sort en JSON et propose PCRE2 en option.
Parcours parallèle et moteur regex de Rust.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.rs"] --> parse["parse.rs"]
  main --> walk["walk.rs"]
  walk --> ignore["gitignore.rs"]
  main --> worker["search.rs"]
  worker --> searcher["searcher/mod.rs"]
  searcher --> regex["regex/lib.rs"]
  worker --> printer["printer/lib.rs"]
```

## Essayer
```bash
sudo apt-get install ripgrep
cargo install ripgrep
rg -n -w '[A-Z]+_SUSPEND'
```

## Coût et pièges
Gratuit, MIT ou Unlicense. Le filtrage automatique peut masquer un résultat : `rg -uuu` le désactive. La version Debian peut être ancienne.

## Ce que ce n'est pas
Pas conforme POSIX ni présent partout : en script portable, garder grep. Look-around et références arrière exigent `-P`.

## Alternatives
- dandavison/delta : pas un remplaçant, un afficheur pour la sortie `rg --json`.

## Pour toi
À avoir sur toute machine : chercher dans un dépôt ML sans remonter les environnements et données ignorés fait gagner du temps chaque jour.

