---
schema: 1
depot: floooh/chips
source_readme_sha: 04a2a96ab406b442
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# floooh/chips

> **Émulateurs de puces 8 bits** en en-têtes C sans dépendance, pour développeurs.

## Le problème
Émuler fidèlement une machine 8 bits demande de modéliser chaque puce et son câblage.

## Ce que ça fait vraiment
Chaque puce reçoit et renvoie un masque de broches à chaque cycle.
Les machines complètes câblent ces puces ; des panneaux d'interface servent au débogage.

## Comment c'est branché
```mermaid
flowchart TD
  G["codegen/z80_gen.py"] --> Z["chips/z80.h"]
  Z --> ZX["systems/zx.h"]
  M["chips/m6502.h"] --> C64["systems/c64.h"]
  C64 --> UI["ui/ui_c64.h"]
  UI --> DBG["ui/ui_dbg.h"]
```

## Essayer
Aucune commande documentée ; exemples et tests sont dans le dépôt floooh/chips-test.

## Coût et pièges
Compilateur C99 nécessaire. Le décodage d'adresses prend souvent des raccourcis.

## Ce que ce n'est pas
Ce n'est pas un émulateur prêt à lancer.
La précision n'est pas une simulation électrique.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour le métier, car l'émulation rétro n'a pas d'usage data, même si le code est instructif.

