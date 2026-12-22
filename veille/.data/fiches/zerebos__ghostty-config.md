---
schema: 1
depot: zerebos/ghostty-config
source_readme_sha: 4680a0346a7c17ec
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# zerebos/ghostty-config

> **Éditeur web de configuration** du terminal Ghostty, avec aperçu en direct, pour ses utilisateurs.

## Le problème
Éditer à la main le fichier de configuration d'un terminal oblige à connaître chaque option et sa syntaxe.

## Ce que ça fait vraiment
Pilote les réglages par un schéma typé dérivé de la spécification Ghostty.
N'exporte que les valeurs différentes des défauts.
Propose thèmes, constructeur de raccourcis, import, export et partage par URL.
Simule un terminal dans le navigateur.

## Comment c'est branché
```mermaid
flowchart TD
  REG["registry.ts"] --> UI["Item.svelte"]
  REG --> COD["codecs.ts"]
  UI --> STORE["config.svelte.ts"]
  STORE --> COD
  STORE --> PREV["InteractiveTerminalDom.svelte"]
  PREV --> EXEC["terminal/exec.ts"]
```

## Essayer
```bash
git clone https://github.com/zerebos/ghostty-config.git
cd ghostty-config
bun install
bun run dev
```

## Coût et pièges
Gratuit, version hébergée disponible. Le développement local demande Bun.
L'outil est annoncé en développement actif.

## Ce que ce n'est pas
Pas un terminal réel : l'aperçu est une simulation.
Il n'écrit pas directement dans le fichier de configuration.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile seulement si tu utilises Ghostty ; le schéma typé générant une interface est une idée réutilisable.

