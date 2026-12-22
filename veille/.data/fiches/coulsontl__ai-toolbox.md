---
schema: 1
depot: coulsontl/ai-toolbox
source_readme_sha: 430dc63fce2cc05c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# coulsontl/ai-toolbox

> **Application de bureau** qui centralise la configuration des assistants de code IA sous Windows, macOS et Linux.

## Le problème
Chaque assistant de code a ses fichiers de configuration, fournisseurs, MCP et skills.
Basculer de l'un à l'autre à la main est pénible et source d'erreurs.

## Ce que ça fait vraiment
L'interface gère les fournisseurs et modèles d'OpenCode, Claude Code, Codex, Gemini CLI et bien d'autres.
Elle ajoute un proxy local avec conversion de protocole et bascule de secours, la gestion des serveurs MCP, des skills et des sessions, la synchronisation WSL et SSH, et des sauvegardes.

## Comment c'est branché
```mermaid
flowchart TD
  A["web/App.tsx"] --> B["web/features"]
  B --> D["web/services"]
  D --> F["tauri/src : commandes Rust"]
  G["tauri/resources"] --- F
  I["cli/src"] --> F
```

## Essayer
```bash
brew tap coulsontl/ai-toolbox https://github.com/coulsontl/ai-toolbox
brew install --cask coulsontl/ai-toolbox/ai-toolbox
pnpm install
pnpm tauri dev
```

## Coût et pièges
L'application est gratuite ; les appels aux modèles passent par tes comptes et clés.
Elle écrit dans les fichiers de config et manipule des jetons OAuth : sauvegarder avant. Sur macOS, le README demande de retirer l'attribut de quarantaine.

## Ce que ce n'est pas
Ce n'est pas un assistant de code ni un fournisseur de modèles.
Le module Notes est encore en cours, et l'auto-mise à jour ne marche pas sous Scoop.

## Alternatives
- cc-switch : cité dans les remerciements, plus restreint si seule la bascule de fournisseurs t'intéresse.
- skills-hub : cité dans les remerciements, pour ne gérer que les skills.

## Pour toi
À surveiller si tu jongles entre plusieurs assistants de code, mais l'application touche à tes identifiants et ses mainteneurs sont peu nombreux.

