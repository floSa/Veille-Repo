---
schema: 1
depot: pasky/speedread
source_readme_sha: 7c76ecf0bdab6b33
ecrite_le: 2026-12-22
nature: outil
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# pasky/speedread

> **Un filtre de terminal qui affiche un texte mot par mot pour lire vite.**

## Le problème
Les yeux perdent du temps à se déplacer sur la page.

## Ce que ça fait vraiment
Lit l'entrée standard et présente un mot à la fois, aligné sur le point de lecture optimal.
Vitesse réglable en mots par minute, 250 par défaut.
Touches pour ralentir, accélérer et mettre en pause.
Un plugin zsh facilite l'appel.

## Comment c'est branché
```mermaid
flowchart TD
  T["tea.txt"] --> S["stdin"]
  S --> P["speedread script Perl"]
  Z["speedread.plugin.zsh"] --> P
  R["README.md"] -.-> P
```

## Essayer
```bash
cat tea.txt | ./speedread -w 250
```

## Coût et pièges
Gratuit. La recette mutt ne gère pas les caractères non ASCII, ce qui gêne le français.

## Ce que ce n'est pas
Ce n'est pas un lecteur avec retour en arrière : la recherche avant et arrière est dans la liste des choses à faire.

## Alternatives
- OpenSpritz : la même idée dans un contexte web.
- spritz-js : autre variante web.

## Pour toi
À ignorer : gadget de lecture peu actif, sans rôle dans un flux data ou IA.

