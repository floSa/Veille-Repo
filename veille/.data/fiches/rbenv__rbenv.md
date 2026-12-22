---
schema: 1
depot: rbenv/rbenv
source_readme_sha: 488b8fe5150647a7
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# rbenv/rbenv

> **Gestionnaire de versions** Ruby par projet, pour développeurs sur systèmes de type Unix.

## Le problème
Plusieurs projets Ruby exigent des versions différentes sur la même machine.
Sans outil, on lance le code avec le mauvais interpréteur.

## Ce que ça fait vraiment
Il place des shims en tête du PATH qui interceptent `ruby`, `gem` ou `bundler`.
La version est lue dans le fichier `.ruby-version` du projet, sinon dans la version globale.
L'installation de Ruby passe par le plugin ruby-build.
Des hooks et plugins en bash permettent d'étendre le comportement.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/rbenv"] --> LX["libexec/rbenv"]
  LX --> LOC["rbenv-local"]
  LOC --> VF["rbenv-version-file"]
  VF --> VN["rbenv-version-name"]
  VN --> EX["rbenv-exec"]
  EX --> WH["rbenv-which"]
  EX --> HK["rbenv.d/exec/gem-rehash.bash"]
```

## Essayer
```bash
brew install rbenv
rbenv init
rbenv install 3.1.2
rbenv local 3.1.2
```

## Coût et pièges
Gratuit. Compiler Ruby demande une chaîne de compilation et ses bibliothèques.
Les paquets Debian et Ubuntu sont signalés comme périmés : préférer git.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire de paquets Ruby ni un isolateur de dépendances.
`rbenv install` n'est pas fourni d'origine.

## Alternatives
Le README renvoie à une page wiki de comparaison sans nommer de dépôt.

## Pour toi
Ignorer sauf projet Ruby : pour un profil data ou IA, il n'apporte rien à un flux Python.

