---
schema: 1
depot: xiaoluoboding/vue-sonner
source_readme_sha: 139f5d6d8037f883
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# xiaoluoboding/vue-sonner

> **Notifications éphémères pour Vue et Nuxt**, portage de Sonner à l'attention des développeurs front.

## Le problème
Coder des notifications empilables, accessibles et balayables prend du temps.

## Ce que ça fait vraiment
Un composant `Toaster` et une fonction `toast` : succès, erreur, action, promesse, composant personnalisé. Thèmes, positions, styles Tailwind, raccourci clavier. Module Nuxt.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.ts"] --> S["state.ts"]
  I --> T["Toaster.vue"]
  S --> T
  T --> TO["Toast.vue"]
  TO --> H["hooks.ts"]
  M["src/module.ts"] --> P["runtime/plugin.ts"]
```

## Essayer
```bash
pnpm install vue-sonner
```

## Coût et pièges
Gratuit. Importer `vue-sonner/style.css` sous Vue 3. 55 issues ouvertes, dernier push fin 2025.

## Ce que ce n'est pas
Pas une bibliothèque de composants complète. Inutile hors Vue.

## Alternatives
- sonner : l'original, pour React.

## Pour toi
Ignorer sauf interface en Vue : les démos data passent rarement par là.

