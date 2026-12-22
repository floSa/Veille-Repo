---
schema: 1
depot: SortableJS/vue.draggable.next
source_readme_sha: f93945be6e879e88
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# SortableJS/vue.draggable.next

> **Composant Vue 3** de glisser-déposer synchronisé avec le tableau du modèle, pour développeurs front.

## Le problème
Réordonner des listes à la souris ou au doigt demande de garder le DOM et les données cohérents.
C'est fastidieux à écrire soi-même.

## Ce que ça fait vraiment
Enveloppe Sortable.js dans un composant `draggable` lié par `v-model`.
Gère le tactile, les poignées, le déplacement entre listes, l'annulation et `transition-group`.
Émet les événements de Sortable et un événement `change` décrivant l'ajout, le retrait ou le déplacement.
Les props `tag` et `componentData` permettent de réutiliser des composants d'interface existants.

## Comment c'est branché
```mermaid
flowchart TD
  EX["example/main.js"] --> S1["src/vuedraggable.js"]
  S1 --> S2["src/core/componentStructure.js"]
  S1 --> S3["src/core/renderHelper.js"]
  S1 --> S4["src/core/sortableEvents.js"]
  S3 --> S5["src/util/tags.js"]
```

## Essayer
```bash
yarn add vuedraggable@next
npm i -S vuedraggable@next
```

## Coût et pièges
Gratuit. `itemKey` est obligatoire et le slot `item` remplace le slot par défaut de la version Vue 2.
Dernier push en septembre 2023, avec 196 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas la version Vue 2 ou Vue 1, qui vit dans un autre dépôt.
Ne pas combiner les props `list` et `modelValue`.

## Alternatives
- SortableJS/Vue.Draggable : pour un projet Vue 2 ou Vue 1.

## Pour toi
À ignorer pour un profil data / IA : c'est une brique d'interface Vue, utile seulement si tu construis un front avec des listes réordonnables.

