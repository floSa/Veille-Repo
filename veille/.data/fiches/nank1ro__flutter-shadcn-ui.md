---
schema: 1
depot: nank1ro/flutter-shadcn-ui
source_readme_sha: d943944780447101
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# nank1ro/flutter-shadcn-ui

> **Portage des composants shadcn/ui pour développeurs d'applications Flutter.**

## Le problème
Les composants par défaut de Flutter imposent un style Material ou Cupertino.
Reproduire shadcn/ui demande de tout réécrire.

## Ce que ça fait vraiment
Des widgets personnalisables, enveloppés par `ShadApp` pour le thème.
Une grande partie des composants est faite ; quelques-uns manquent (Data Table, Carousel, Pagination).
Des skills pour agents de code sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  ent["lib/shadcn_ui.dart"] --> src["lib/src/"]
  src --> app["app.dart : ShadApp"]
  ex["example/"] --> ent
  pg["playground/"] --> ent
  gen["generate_skills.dart"] --> sk["SKILL.md"]
  tst["test/src/"] --> src
```

## Essayer
```bash
npx skills add nank1ro/flutter-shadcn-ui
```

## Coût et pièges
Gratuit ; il faut un projet Flutter.
La commande d'ajout du paquet n'est pas écrite dans le README.

## Ce que ce n'est pas
Ce n'est pas la bibliothèque React d'origine.
La couverture n'est pas complète.

## Alternatives
- shadcn_flutter : autre portage, nommé dans la FAQ.

## Pour toi
À ignorer : interface mobile Flutter, hors périmètre data / IA sauf si tu construis une telle application.

