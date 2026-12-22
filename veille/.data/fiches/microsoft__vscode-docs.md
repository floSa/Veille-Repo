---
schema: 1
depot: microsoft/vscode-docs
source_readme_sha: ff287bc3547d7f40
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# microsoft/vscode-docs

> **Sources Markdown de la documentation de VS Code**, pour lecteurs et contributeurs.

## Le problème
Corriger ou compléter la documentation de l'éditeur demande un accès à ses sources.

## Ce que ça fait vraiment
Contient les pages de documentation, guides d'extensions, parcours et notes de version.
Sommaire par fichiers `toc.json`, redirections à part.
Images stockées avec Git LFS (1,6 Go).
Aperçu local du site ; publication déclenchée à la main après revue.

## Comment c'est branché
```mermaid
flowchart TD
  DOCS["docs/"] --> TOC["docs/toc.json"]
  API["api/"] --> TOC
  LEARN["learn/"] --> TOC
  RN["release-notes/"] --> DOCS
  TOC --> PIPE[".pipelines/"]
```

## Essayer
```bash
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/microsoft/vscode-docs.git
npm install
npm run serve
```

## Coût et pièges
Gratuit. Git LFS obligatoire pour les images ; sans l'option de saut, le clone est lourd. Licence non identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas le code source de VS Code.
La publication d'une correction fusionnée n'a pas de délai garanti.

## Alternatives
- microsoft/vscode-docs-archive : historique d'avant Git LFS.

## Pour toi
Ignorer : la documentation se lit sur le site, le dépôt ne sert qu'à contribuer.

