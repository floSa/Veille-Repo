---
schema: 1
depot: Akryum/vue-virtual-scroller
source_readme_sha: 1ad5e95844041a12
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# Akryum/vue-virtual-scroller

> **Composants Vue 3 de défilement virtuel**, pour afficher de très longues listes sans tout monter.

## Le problème
Monter des milliers d'éléments dans le DOM fige l'interface et consomme la mémoire.

## Ce que ça fait vraiment
Seuls les éléments visibles sont montés. `RecycleScroller` recycle les vues.
`DynamicScroller` avec `DynamicScrollerItem` gère des hauteurs variables.
Le calcul est dans des composables et un moteur séparé ; démo, documentation et benchmarks accompagnent le paquet.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.ts"] --> RS["RecycleScroller.vue"]
  IDX --> DSC["DynamicScroller.vue"]
  DSC --> DSI["DynamicScrollerItem.vue"]
  DSC --> RS
  RS --> COMP["useRecycleScroller.ts"]
  COMP --> ENG["engine/cache.ts et scroll.ts"]
```

## Essayer
```bash
pnpm benchmark:preview
pnpm benchmark
```
Aucune commande d'installation n'est documentée dans le README.

## Coût et pièges
Gratuit. La branche Vue 3 est livrée en ESM seul : il faut Vite, Nuxt, Rollup ou webpack 5.
Le catalogue ne relève aucune licence.

## Ce que ce n'est pas
Ce n'est pas un composant de tableau complet.
La version Vue 2 est ailleurs, et le README est trop court pour juger l'API.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : c'est du front Vue, et les interfaces data courantes (Streamlit, Gradio) ne s'en servent pas directement.

