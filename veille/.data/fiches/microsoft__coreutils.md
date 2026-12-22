---
schema: 1
depot: microsoft/coreutils
source_readme_sha: bae64c5acd71ee3e
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# microsoft/coreutils

> **Utilitaires Unix** natifs pour Windows, réunis par Microsoft dans un seul binaire.

## Le problème
Les scripts et habitudes Linux ne passent pas tels quels sous CMD ou PowerShell.

## Ce que ça fait vraiment
Empaquette uutils/coreutils, findutils et grep en un binaire multi-appel.
Mêmes commandes et options que sous Linux, avec des écarts documentés.
`coreutils-manager` permet de désactiver des commandes.

## Comment c'est branché
```mermaid
flowchart TD
  main["src/main.rs"] --> mgr["src/manager.rs"]
  main --> find["deps/ntfind"]
  main --> sort["deps/ntsort/sort.c"]
  ps["build.ps1"] --> main
  iss["coreutils.iss"] --> pw["src/pwsh-install.ps1"]
```

## Essayer
```bash
winget install Microsoft.Coreutils
```

## Coût et pièges
PowerShell 7.4 minimum. Des noms entrent en conflit avec les commandes intégrées ; les fins de ligne CRLF peuvent surprendre.

## Ce que ce n'est pas
Ce n'est pas WSL : pas de signaux POSIX, pas de `/dev/null`, pas de `chmod` ni `kill`.
Le projet est annoncé en préversion.

## Alternatives
uutils/coreutils : le projet amont, empaqueté ici.

## Pour toi
À surveiller si tes scripts de données doivent tourner sous Windows sans WSL ; sinon WSL reste plus complet.

