---
schema: 1
depot: eugenioenko/ttt
source_readme_sha: e0de84ee48061703
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# eugenioenko/ttt

> Éditeur de code en terminal (TUI) en binaire Go unique, pour qui vit dans le terminal.

## Le problème
Éditer du code sur un serveur ou en SSH sans interface graphique oblige à choisir entre vim/nano et un IDE lourd.

## Ce que ça fait vraiment
Un TUI en Go : coloration syntaxique, multi-curseurs, explorateur, recherche, palette de commandes, intégration Git, terminal intégré, LSP, débogueur DAP, plugins Lua ou TypeScript. Git et ripgrep sont optionnels. Aucune configuration requise au départ.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["ttt (binaire Go)"] --> B["LSP"]
  A --> C["DAP"]
  A --> D["Git"]
  A --> E["ripgrep"]
  A --> F["Plugins Lua/TS"]
```

## Essayer
```bash
curl -sSfL https://raw.githubusercontent.com/eugenioenko/ttt/main/install.sh | sh
ttt path/to/file
```

## Coût et pièges
Gratuit. Le `go install @latest` renvoie la v1.14.0 : le README demande d'épingler un hash. La mise à jour intégrée peut rétrograder une build installée ainsi.

## Ce que ce n'est pas
Pas un remplaçant éprouvé de VS Code : les autres éditeurs sont cités comme cibles, sans comparaison chiffrée. Pas un outil data ou IA.

## Alternatives
VS Code, Zed et Sublime sont cités par le README comme éditeurs auxquels il se mesure.

## Pour toi
À surveiller : pratique pour éditer sur machines distantes sans IDE, mais rien de propre à la data ou au MLOps et un seul mainteneur.

