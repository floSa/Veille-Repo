---
schema: 1
depot: raphamorim/rio
source_readme_sha: 890d4a09ab0ee554
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante]
verdict: surveiller
---

# raphamorim/rio

> **Terminal écrit en Rust avec rendu GPU, conçu pour tourner sur de nombreux systèmes.**

## Le problème
Non détaillé par le README : disposer d'un même terminal d'un système à l'autre.

## Ce que ça fait vraiment
D'après le code, relie un PTY à une émulation VT puis dessine le résultat avec le moteur `sugarloaf`.
Le README montre le découpage en panneaux, un effet CRT et le flou d'arrière-plan.
Une API C (`librio`) et une cible wasm existent dans le dépôt.

## Comment c'est branché
```mermaid
flowchart TD
  RT["frontends/rioterm"] --> BK["rio-backend"]
  BK --> VT["rio-vt"]
  BK --> TTY["teletypewriter"]
  VT --> GRID["rio-grid"]
  RT --> SUG["sugarloaf"]
  RT --> WIN["rio-window"]
```

## Essayer
Aucune commande documentée dans le README ; la documentation est sur rioterm.com.

## Coût et pièges
Gratuit sous MIT. Compiler demande Rust 1.99.1 au minimum.

## Ce que ce n'est pas
Pas un multiplexeur de sessions distantes documenté, ni un shell.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À essayer par curiosité si ton terminal te limite ; le README seul ne suffit pas pour justifier un changement.

