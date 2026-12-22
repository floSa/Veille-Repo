---
schema: 1
depot: b3nj5m1n/xdg-ninja
source_readme_sha: c20f46d1a2fbd1fa
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# b3nj5m1n/xdg-ninja

> **Script shell qui repère les fichiers encombrant le $HOME et explique comment les déplacer.**

## Le problème
Beaucoup de programmes écrivent leurs fichiers à la racine du dossier personnel, sans suivre la norme XDG.

## Ce que ça fait vraiment
Le script xdg-ninja.sh compare le $HOME à des fichiers JSON qui décrivent un programme chacun.
Pour chaque fichier connu, il dit s'il est déplaçable et affiche la procédure en Markdown.
Un outil Haskell, xdgnj, aide à créer et prévisualiser ces fichiers JSON.
On peut ignorer certaines entrées avec un fichier d'exclusion.

## Comment c'est branché
```mermaid
flowchart TD
  SH["xdg-ninja.sh"] --> PR["programs"]
  JS["json-schema/program.json"] --> PR
  SRC["haskell/src"] --> LIB["haskell/lib"]
  LIB --> PR
  FL["flake.nix"] --> SH
  MK["Makefile"] --> SH
```

## Essayer
```bash
git clone https://github.com/b3nj5m1n/xdg-ninja
cd xdg-ninja
./xdg-ninja.sh
```

## Coût et pièges
Demande un shell POSIX, jq et find ; glow est optionnel pour le rendu.
La version Homebrew est ancienne : il faut installer depuis HEAD.

## Ce que ce n'est pas
Il ne déplace rien tout seul : il signale et conseille. Il ne connaît que les programmes décrits dans ses fichiers.

## Alternatives
- antidot : autre source de règles XDG citée par le README.

## Pour toi
À garder sous la main pour nettoyer un poste de développement, car c'est sans risque, sans toutefois toucher à ton métier.

