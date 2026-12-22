---
schema: 1
depot: mrjones2014/codesettings.nvim
source_readme_sha: 2af007023a10362a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# mrjones2014/codesettings.nvim

> **Plugin Neovim** qui fusionne les réglages LSP d'un projet dans la configuration native.

## Le problème
Les réglages d'équipe versionnés pour VS Code sont ignorés par Neovim.

## Ce que ça fait vraiment
Lit `.vscode/settings.json`, `codesettings.json` ou `lspsettings.json` à la racine du projet.
Filtre les clés selon le schéma du serveur et les fusionne en profondeur dans `config.settings`.
Gère rechargement à chaud, variables d'environnement et complétion JSON.
La fonction modifie la table passée en entrée.

## Comment c'est branché
```mermaid
flowchart TD
A1["init.lua"] --> A2["config/builder.lua"]
A2 --> B1["extensions/vscode.lua"]
A2 --> B3["extensions/env.lua"]
A2 --> A3["settings.lua"]
C1["after/codesettings-schemas"] --> A3
D2["plugin/codesettings.lua"] --> A1
```

## Essayer
Aucune commande shell ; dans Neovim :
```bash
# :Codesettings show
# :Codesettings files
# :checkhealth codesettings
```

## Coût et pièges
Neovim 0.11 minimum.
Si les extensions env et vscode sont combinées, vscode doit passer en premier.

## Ce que ce n'est pas
Pas un client LSP ni un gestionnaire de serveurs.
Seules certaines variables VS Code sont interprétées.

## Alternatives
Aucune nommée dans le README comme remplaçant direct.

## Pour toi
Surveiller si ton équipe partage des réglages Python VS Code et que tu utilises Neovim, sinon sans objet.

