---
schema: 1
depot: Kavantix/sliver_tools
source_readme_sha: 600584a4cfb15bd8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# Kavantix/sliver_tools

> **Widgets de slivers manquants à Flutter, pour développeurs d'écrans à défilement complexe.**

## Le problème
Grouper, empiler ou épingler des slivers est pénible avec le seul cadre Flutter. Il faut écrire soi-même des objets de rendu.

## Ce que ça fait vraiment
`MultiSliver` regroupe plusieurs slivers en un seul widget, avec en-têtes collants.
`SliverStack` et `SliverClip` empilent et découpent, `SliverPinnedHeader` épingle un en-tête.
D'autres widgets animent la taille, limitent la largeur ou ajoutent une marge sur l'axe transversal.

## Comment c'est branché
```mermaid
flowchart TD
  L["lib/sliver_tools.dart"] --> MS["multi_sliver.dart"]
  L --> SS["sliver_stack.dart"]
  L --> PH["sliver_pinned_header.dart"]
  MS --> RMS["rendering/multi_sliver.dart"]
  SS --> RSS["rendering/sliver_stack.dart"]
  PH --> RPH["rendering/sliver_pinned_header.dart"]
  T["test/multi_sliver_test.dart"] --> MS
```

## Essayer
Aucune commande d'installation documentée dans le README. Exemple d'usage :
```bash
# dans un CustomScrollView : MultiSliver(pushPinnedChildren: true, children: [...])
```

## Coût et pièges
Gratuit, mais suppose un projet Flutter. Le dernier push date de juin 2024.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de composants visuels : seulement des briques de mise en page pour le défilement. La compatibilité avec les versions récentes de Flutter n'est pas documentée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est de la mise en page mobile Flutter sans rapport avec la data ou l'IA.

