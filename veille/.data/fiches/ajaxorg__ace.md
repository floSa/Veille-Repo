---
schema: 1
depot: ajaxorg/ace
source_readme_sha: 59154e955c3b125f
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# ajaxorg/ace

> Éditeur de code en JavaScript à intégrer dans une page web, pour développeurs d'outils en ligne.

## Le problème
Il faut un éditeur de code correct dans le navigateur, avec coloration, raccourcis et gros fichiers.

## Ce que ça fait vraiment
Coloration pour plus de 120 langages, 20 thèmes, modes vim et Emacs, curseurs multiples, repli de code, recherche par expressions régulières, documents jusqu'à environ 4 millions de lignes. S'intègre avec une balise script ou requireJS. Linting via workers.

## Comment c'est branché
```mermaid
flowchart TD
  ACE["src/ace.js"] --> ED["src/editor.js"]
  ED --> DOC["document.js et edit_session.js"]
  DOC --> RD["virtual_renderer.js"]
  RD --> TK["tokenizer.js"]
  TK --> MD["src/mode"]
  RD --> WK["worker/worker_client.js"]
```

## Essayer
```bash
node ./static.js
npm install
node ./Makefile.dryice.js
npm run test
```

## Coût et pièges
Gratuit. La licence est détectée « non identifiée » par GitHub alors que le README évoque la licence BSD. Le build utilise l'outil dryice ; les builds prêts à l'emploi sont dans le dépôt ace-builds.

## Ce que ce n'est pas
Pas un IDE : un composant d'édition à embarquer. Pas de serveur de langage inclus (via `ace-linters` séparé).

## Alternatives
Aucune alternative nommée dans le README (il se compare à TextMate, Vim et Eclipse).

## Pour toi
Ignorer : sauf si tu bâtis une application web avec zone de code, cela ne t'apporte rien.

