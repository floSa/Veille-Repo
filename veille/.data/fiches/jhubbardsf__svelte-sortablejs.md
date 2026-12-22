---
schema: 1
depot: jhubbardsf/svelte-sortablejs
source_readme_sha: 3ae801d39a7d4d8b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# jhubbardsf/svelte-sortablejs

> **Enveloppe Svelte non officielle** autour de SortableJS, pour des listes réordonnables par glisser-déposer.

## Le problème
Brancher SortableJS dans Svelte à la main demande de gérer options et événements soi-même.

## Ce que ça fait vraiment
Fournit un composant `SortableList` qui expose en props les options de SortableJS (groupes, tri, poignée, animation, échange, multi-glisser) et les événements comme `onEnd` ou `onAdd`. Un dossier de routes reprend les exemples officiels en guise de démonstration.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["src/lib/index.ts"] --> SL["SortableList.svelte"]
  HOME["index.svelte"] --> IDX
  LAY["__layout.svelte"] --> HOME
  APP["src/app.html"] --> LAY
  TW["tailwind.config.cjs"] --> APP
```

## Essayer
```bash
npm i -D @jhubbardsf/svelte-sortablejs
```

## Coût et pièges
Gratuit, mais aucune licence n'est déclarée et le dernier push date de février 2023 : compatibilité avec les Svelte récents non documentée.

## Ce que ce n'est pas
Ce n'est pas un paquet officiel de SortableJS ni de Svelte. Plusieurs props du README restent sans type ni valeur par défaut documentés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À éviter : sans licence et sans mise à jour depuis plus de trois ans, le risque est trop élevé pour un composant aussi simple à réécrire.

