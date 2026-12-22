---
schema: 1
depot: vuejs/vue
source_readme_sha: a9abe8e795aaa122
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

# vuejs/vue

> **Framework d'interface web** Vue 2, en fin de vie depuis fin 2023, pour projets existants.

## Le problème
Construire des interfaces web réactives à la main oblige à synchroniser le DOM et les données, avec beaucoup de code répétitif.

## Ce que ça fait vraiment
Un noyau de rendu à DOM virtuel avec réactivité par suivi des dépendances, compilable à la construction ou à l'exécution.
Il fournit aussi un compilateur de composants monofichier et le rendu côté serveur.
Le projet ne reçoit plus ni fonctions ni correctifs depuis le 31 décembre 2023.

## Comment c'est branché
```mermaid
flowchart TD
  entry["entry-runtime.ts"] --> core["core/index.ts"]
  core --> observer["observer/index.ts"]
  observer --> watcher["watcher.ts"]
  watcher --> vdom["create-element.ts"]
  vdom --> patch["patch.ts"]
  compiler["compiler/parser/index.ts"] --> vdom
```

## Essayer
Aucune commande documentée dans le README : il renvoie vers vuejs.org.

## Coût et pièges
Gratuit sous MIT. Aucun correctif de sécurité ; le README signale une offre de support prolongé (Vue 2 NES) pour les contraintes de conformité.

## Ce que ce n'est pas
Ce n'est pas la version actuelle de Vue. Le README demande de démarrer les nouveaux projets sur vuejs/core et de migrer l'existant.

## Alternatives
- vuejs/core : la version maintenue (Vue 3).

## Pour toi
À écarter pour tout nouveau projet, y compris un tableau de bord interne, parce que le code est abandonné ; ne compte que si tu héritages d'une application Vue 2.

