---
schema: 1
depot: electrikmilk/cherri
source_readme_sha: 04bd43ddb3edacfc
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# electrikmilk/cherri

> Langage de programmation qui compile vers un raccourci Apple Shortcuts exécutable, pour auteurs de raccourcis.

## Le problème
Les gros projets Shortcuts sont difficiles à écrire et à maintenir dans l'éditeur visuel.

## Ce que ça fait vraiment
On écrit un fichier `.cherri` : lecteur lexical (`token.go`), analyseur (`parser.go`), bibliothèque standard et définitions d'actions, puis `shortcutgen.go` construit le raccourci, `output.go` l'écrit et `signing.go` le signe. Typage, fonctions, inclusion de fichiers, import d'actions depuis un Mac. Extension VS Code et IDE macOS.

## Comment c'est branché
```mermaid
flowchart LR
  A["main.go"] --> B["token.go"]
  B --> C["parser.go"]
  D["actions/*.cherri"] --> G["action.go"]
  C --> G
  G --> H["shortcutgen.go"]
  H --> I["output.go"]
  I --> J["signing.go"]
```

## Essayer
```bash
brew tap electrikmilk/cherri
brew install electrikmilk/cherri/cherri
nix profile install github:electrikmilk/cherri
cherri file.cherri
```

## Coût et pièges
Gratuit, GPL-2.0. Signature via macOS ; à défaut, HubSign (clé d'API RoutineHub) ou un autre serveur de signature. Un seul mainteneur.

## Ce que ce n'est pas
Pas un outil d'automatisation général : il ne vise qu'Apple Shortcuts, dans les limites de cette plateforme.

## Alternatives
Le README cite ScPL, Buttermilk et Jelly comme inspirations ; Buttermilk est le seul autre langage macOS qu'il connaisse.

## Pour toi
À ignorer : automatisation de l'écosystème Apple, sans rapport avec le travail data / IA / MLOps.

