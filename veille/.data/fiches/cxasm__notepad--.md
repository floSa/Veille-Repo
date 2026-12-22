---
schema: 1
depot: cxasm/notepad--
source_readme_sha: a39145e0a36f5f52
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# cxasm/notepad--

> **Éditeur de texte Qt léger et multiplateforme**, visant notamment les systèmes Linux chinois et macOS.

## Le problème
Les éditeurs de type Notepad++ ne tournent pas nativement sous Linux et macOS.

## Ce que ça fait vraiment
Éditeur Qt dont le cœur repose sur `src/qscint` (Scintilla), avec comparaison de fichiers et gestion des encodages.
Thèmes et feuilles qss définissent l'apparence.
CMake et les scripts produisent les paquets deb et Windows.

## Comment c'est branché
```mermaid
flowchart TD
  CMP["src/CmpareMode.cpp"] --> QS["src/qscint"]
  ENC["src/Encode.cpp"] --> QS
  PLG["src/plugin"] --> CMP
  CMK["CMakeLists.txt"] --> QS
  NSI["installer.nsi"] --> CMK
  QSS["src/qss"] --> CMP
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux téléchargements sur Gitee.

## Coût et pièges
Gratuit. Le dépôt GitHub est une copie du dépôt Gitee et peut être en retard.
Documentation en chinois.

## Ce que ce n'est pas
Ce n'est pas un IDE.
Le README mêle au produit une polémique avec un logiciel concurrent, qui n'apprend rien sur l'outil.

## Alternatives
Le README cite vscode, notepad3 et sublime sans dépôt associé.

## Pour toi
À ignorer : VS Code couvre déjà l'édition et la comparaison dans un environnement data.

